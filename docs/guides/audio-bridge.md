# Audio Bridging

Run Python examples from [`roomkit-examples/python/`](https://github.com/roomkit-live/roomkit-examples/tree/main/python).

Audio bridging enables direct session-to-session audio forwarding for
human-to-human voice calls.  Audio flows between participants without
the STT/TTS roundtrip, preserving natural voice quality and minimizing
latency.

Bridging mixes audio *inside* RoomKit, which puts the framework in the media
path and caps how far it scales. For multi-party meetings at SFU scale —
where RoomKit steps out of the media path entirely — see
[Conference (SFU Orchestration)](conference.md) (RFC §12.10.10).

## Quick Start

Enable bridging by passing `bridge=True` to `VoiceChannel`:

```python
from roomkit import RoomKit, VoiceChannel
from roomkit_providers.voice import SIPVoiceBackend

backend = SIPVoiceBackend(
    local_sip_addr=("0.0.0.0", 5060),
    local_rtp_ip="0.0.0.0",
)

voice = VoiceChannel("voice", backend=backend, bridge=True)

kit = RoomKit()
kit.register_channel(voice)
```

When two participants join the same room and are bound to the voice
channel, audio from each is forwarded to the other automatically.

## How It Works

```
Session A mic → Backend → Inbound Pipeline → AudioBridge.forward()
                                                  │
                                                  ├─→ Outbound Pipeline → Session B speaker
                                                  └─→ VAD/STT (optional, parallel)
```

1. **Inbound audio** from each session passes through the full inbound
   pipeline (resampler, AEC, AGC, denoiser, VAD).
2. **AudioBridge** receives the processed frame and forwards it to all
   other sessions in the same room.
3. **Outbound pipeline** processes each forwarded frame per target
   (recorder tap, AEC reference feeding, resampler) before it reaches
   the transport.
4. **STT path** (if configured) runs in parallel -- bridging and
   transcription are independent.

## Configuration

### AudioBridgeConfig

```python
from roomkit.voice import AudioBridgeConfig

config = AudioBridgeConfig(
    max_participants=10,         # Max sessions per room (default: 10)
    mixing_strategy="forward",   # "forward" (2-party) or "mix" (N-party)
)

voice = VoiceChannel("voice", backend=backend, bridge=config)
```

| Parameter | Default | Description |
|---|---|---|
| `enabled` | `True` | Whether bridging is active. Set `False` to pause forwarding. |
| `max_participants` | `10` | Maximum bridged sessions per room. Raises `RuntimeError` if exceeded. |
| `mixing_strategy` | `"forward"` | `"forward"` sends frames directly. `"mix"` does N-party additive mixing. |
| `mixer` | Auto | Mixer provider for PCM mixing. Auto-detects NumPy (fast) or falls back to pure Python. |

## N-Party Mixing

For conference calls with 3+ participants, use `mixing_strategy="mix"`:

```python
config = AudioBridgeConfig(mixing_strategy="mix")
voice = VoiceChannel("voice", backend=backend, bridge=config)
```

Each participant hears a mix of all **other** participants' audio
(excluding their own).  The mixing algorithm:

- **2 sources**: summed sample-by-sample with int16 clipping
- **3+ sources**: averaged (divided by N) with int16 clamping

All arithmetic uses int32 accumulation to avoid overflow during
intermediate steps.

The bridge mixes in 20 ms windows. At the end of each window, every
participant receives one mix of up to a window of what each other
participant sent, oldest first:

- a participant who sent nothing is silence in it; their last frame is
  not heard again;
- a mix that is silence alone is not sent.

Each mix leaves from a task on the event loop, up to 20 ms after the
frames it carries, or 40 ms once a late frame left a window of slack. A
larger backlog, such as a stalled event loop leaves, is cut back to that
after half a second, in one skip. A room's mixing clock starts with its
first frame and stops after 5 s with no frame forwarded.

### MixerProvider

The mixer is pluggable via the `MixerProvider` ABC:

```python
from roomkit.voice import AudioBridgeConfig
from roomkit.voice.pipeline.mixer import NumpyMixerProvider, PythonMixerProvider

# Explicit NumPy mixer (~20x faster than pure Python)
config = AudioBridgeConfig(
    mixing_strategy="mix",
    mixer=NumpyMixerProvider(),
)

# Pure Python fallback (no dependencies)
config = AudioBridgeConfig(
    mixing_strategy="mix",
    mixer=PythonMixerProvider(),
)

# Auto-detect (default): NumPy if installed, else Python
config = AudioBridgeConfig(mixing_strategy="mix")
```

## Cross-Rate Resampling

When participants have different native sample rates (e.g., SIP at 8kHz
and WebRTC at 48kHz), the bridge automatically resamples audio to match
each target's rate:

```
SIP (8kHz) ──► Bridge ──► resample to 48kHz ──► WebRTC participant
WebRTC (48kHz) ──► Bridge ──► resample to 8kHz ──► SIP participant
```

Each frame takes the listener's rate first: in mix mode, before it is
mixed, so every speaker's audio lines up in the window. Each bridge has
its own resampler, the one the pipeline picks by default: the windowed
sinc when NumPy is installed, linear interpolation without it (see the
[Resampler guide](resampler.md)). The sinc keeps each (source, listener)
pair as a stream of its own, which carries its last samples into its next
frame, so what a listener hears from each speaker stays continuous. A
session's streams are released when it leaves the bridge.

A frame processor (`set_frame_processor()`; a `VoiceChannel` sets one to
run its outbound pipeline) receives the frame already at the listener's
rate. The pipeline's resampler converts it again only when the transport
format the pipeline declares differs from that rate.

## Several Transports in One Room

A bridged room often mixes transports: phone callers on SIP beside browser
participants on WebRTC. One `VoiceChannel` serves them all. Build it on one
backend and add the others with `add_backend()`:

```python
from roomkit_providers.voice import FastRTCVoiceBackend
from roomkit_providers.voice import SIPVoiceBackend

fastrtc_backend = FastRTCVoiceBackend()
sip_backend = SIPVoiceBackend(local_sip_addr=("0.0.0.0", 5060))

voice = VoiceChannel("voice", backend=fastrtc_backend, stt=stt, bridge=True)
voice.add_backend(sip_backend)
kit.register_channel(voice)

@sip_backend.on_call
async def on_call(session):
    await kit.join("bridge-room", "voice", session=session)
```

The added backend's audio goes through the same pipeline, bridge and STT,
and its session-ready and hang-up signals drive the session lifecycle as for
the backend given at construction. Everything addressed to one session —
bridged audio, TTS from `say()` or an AI answer, assistant transcriptions,
the playback cancel of an interruption, the hang-up of `kit.leave()` — goes
out on that session's own transport. A session is matched to its transport by
`kit.join(..., backend=...)`, or else by the added backend reporting that it
holds the session (`get_session`), which the SIP, RTP and FastRTC backends
do.

The pipeline is built once, for the backend given at construction, so the
channel needs one; `add_backend()` on a channel without a backend raises
`RuntimeError`. Closing the channel closes the added backends too.

`roomkit-examples/python/telephony/voice_multibackend_bridge.py` puts SIP phones and browsers in one
room, with a live analysis of the transcript and a summary at the end.

## Bridge + STT (Transcription)

Bridge mode and STT run in parallel.  This is useful for compliance
recording, live transcription display, or AI monitoring:

```python
voice = VoiceChannel(
    "voice",
    backend=backend,
    bridge=True,
    stt=deepgram_provider,
)
```

Audio frames pass through both the bridge (forwarding to other
participants) and the VAD/STT pipeline (transcription) simultaneously.

## Bridge + TTS (AI Moderator)

When both bridge and TTS are active, the AI can speak into a bridged
call via `say()`.  TTS audio and bridge audio coexist -- neither blocks
the other:

```python
voice = VoiceChannel(
    "voice",
    backend=backend,
    bridge=True,
    stt=deepgram_provider,
    tts=elevenlabs_provider,
)

# AI can speak into the bridged call
await voice.say(session, "This call may be recorded for quality purposes.")
```

!!! note "Echo suppression during TTS"
    Without an AEC (in the pipeline or the backend), TTS playback is followed by a 2-second
    echo decay window during which speech detection is suppressed.
    Schedule AI interjections before or well after participant speech
    segments. With an AEC, the playback ends as soon as its audio has
    drained and the AEC cancels the echo tail instead.

## Bridge + Interruption

When a participant speaks while TTS is playing (barge-in), the
interruption handler cancels TTS but does **not** stop bridge
forwarding.  This ensures:

- AI speech is interrupted (TTS cancelled)
- Human-to-human bridge audio continues uninterrupted
- The participant's speech is still forwarded to other bridged sessions

## Frame Filtering

Use `set_bridge_filter()` to inspect or modify audio frames before they
are forwarded.  The filter runs synchronously as each frame is forwarded:
inside the pipeline's frame callback, or after the `BEFORE_BRIDGE_AUDIO` hooks
when one is registered. It must complete quickly (< 1ms):

```python
# Mute a specific participant
def mute_filter(session, frame):
    if session.id == muted_session_id:
        return None  # drop frame (mute)
    return frame

voice.set_bridge_filter(mute_filter)

# Remove the filter
voice.set_bridge_filter(None)
```

The filter receives `(source_session, AudioFrame)` and returns:

- The frame (unchanged or modified) to forward it
- `None` to drop the frame (mute the source for that frame)

## Hooks

### BEFORE_BRIDGE_AUDIO

The `BEFORE_BRIDGE_AUDIO` hook fires for each audio frame before it is
forwarded to other sessions. It supports `HookResult.block()` to drop
individual frames, and `HookResult.modify()` to forward a different one:

```python
@kit.hook(HookTrigger.BEFORE_BRIDGE_AUDIO, execution=HookExecution.SYNC)
async def monitor_bridge(event, ctx):
    # event.session — source session
    # event.frame — the AudioFrame about to be forwarded
    # event.room_id — the room where bridging is active

    if should_mute(event.session):
        return HookResult.block(reason="participant_muted")
    return HookResult.allow()
```

!!! tip "Performance: fast path"
    When no `BEFORE_BRIDGE_AUDIO` hooks are registered, the bridge
    forwards frames directly from the pipeline's frame callback, with no
    task in between. That callback runs on the event loop, with or without
    `inbound_dsp_threads`: the pool takes the DSP stages, not the bridge.
    When hooks are registered, frames are routed through the event loop
    for hook evaluation.

To reshape a frame rather than drop it, return a new `BridgeAudioEvent`
carrying the replacement — that frame is the one forwarded:

```python
from roomkit.voice import BridgeAudioEvent

@kit.hook(HookTrigger.BEFORE_BRIDGE_AUDIO, execution=HookExecution.SYNC)
async def duck_when_flagged(event, ctx):
    if not flagged(event.session):
        return HookResult.allow()
    silence = AudioFrame(data=b"\x00" * len(event.frame.data),
                         sample_rate=event.frame.sample_rate)
    return HookResult.modify(
        event=BridgeAudioEvent(
            session=event.session, frame=silence, room_id=event.room_id
        )
    )
```

For synchronous, ultra-low-latency frame filtering (< 1ms), use
`set_bridge_filter()` instead. It runs synchronously as the frame is forwarded
and builds no room context, so it is the right place for a transform applied to *every*
frame; the hook is for the occasional frame a policy has to reshape.

### Other Voice Hooks

These hooks fire normally during bridge mode:

- `ON_SPEECH_START` / `ON_SPEECH_END` -- VAD still runs on bridged audio
- `ON_TRANSCRIPTION` -- if STT is configured
- `ON_RECORDING_STARTED` / `ON_RECORDING_STOPPED` -- recorder captures both sides
- `ON_SESSION_STARTED` -- session lifecycle unchanged

## Session Lifecycle

Sessions are registered with the bridge when bound to the voice channel
and unregistered when unbound:

```python
# Join: binds session and adds to bridge
# Previously voice.bind_session() / voice.unbind_session()
await kit.join("room-1", "voice", session=session)

# Leave: unbinds session and removes from bridge
await kit.leave(session)
```

## Thread Safety

All bridge operations are thread-safe.  `AudioBridge.forward()` is
called from the pipeline's frame callback, or from a task on the event
loop when a `BEFORE_BRIDGE_AUDIO` hook is registered.  Internal state is
protected by a `threading.Lock`.

## Examples

### Mock Conference + AI Summary

`roomkit-examples/python/conferencing/voice_bridge_summary.py` — 3-party mock conference with
live transcription.  When all participants leave, an AI summarizes the
conversation.

```bash
uv run --locked python -m conferencing.voice_bridge_summary
```

### SIP Bridge + Deepgram + Anthropic

`roomkit-examples/python/telephony/voice_sip_bridge_summary.py` — Real SIP calls bridged with
Deepgram STT (multilingual auto-detect) and Claude for meeting summaries
in the same language as the speakers.

```bash
DEEPGRAM_API_KEY=... ANTHROPIC_API_KEY=... \
    uv run --locked --extra sip --extra deepgram --extra providers python -m telephony.voice_sip_bridge_summary
```

### Bridge + AI Moderator

`roomkit-examples/python/telephony/voice_bridge_with_ai.py` — Two participants bridged while an
AI moderator interjects via TTS.  Demonstrates bridge + STT + TTS
coexistence.

```bash
uv run --locked python -m telephony.voice_bridge_with_ai
```
