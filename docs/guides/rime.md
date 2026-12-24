# Rime: STT, TTS and Prism

Run Python examples from [`roomkit-examples/python/`](https://github.com/roomkit-live/roomkit-examples/tree/main/python).

Run `python -m pip install 'roomkit[rime]' 'roomkit-providers>=0.13.0'` and supply `RIME_API_KEY` from the environment.
The three providers implement RoomKit's existing voice contracts independently:

| Provider | Use | Audio and language |
|----------|-----|--------------------|
| `RimeSTTProvider` | One utterance, with revised partials | 16 kHz mono PCM16, 13 languages with optional detection |
| `RimeTTSProvider` | Coda or Mist v3 synthesis, including streamed text input | Mono PCM16 at 8/16/24/48 kHz; language depends on model and voice |
| `RimeRealtimeProvider` | Prism speech-to-speech conversations | 16 kHz input, 24 kHz output; English |

## Transcription

```python
import os

from roomkit_providers.stt.rime import RimeSTTConfig, RimeSTTProvider

stt = RimeSTTProvider(RimeSTTConfig(
    api_key=os.environ["RIME_API_KEY"],
    language="auto",               # omit to default to English
    mode="written",                # verbatim preserves spoken wording and fillers
    context_terms=["RoomKit"],
))

try:
    result = await stt.transcribe(audio)  # PCM frame, PCM chunk or inline WAV
    async for result in stt.transcribe_stream(audio_chunks, language="fr-CA"):
        # Replace the previous hypothesis with the latest text.
        update_transcript(result.text, final=result.is_final)
finally:
    await stt.close()
```

The [Rime recognition catalog](https://docs.rime.ai/docs/stt/recognition) includes
`ar`, `cmn`, `de`, `en`, `es`, `fr`, `hi`, `id`, `it`, `ja`, `ko`, `nl` and `pt`.
Use `RimeSTTConfig.supported_languages()` to inspect the codes at runtime.
A per-call override applies only to that utterance. For example, `fr-CA` selects
French. The `auto` setting leaves the language out of the
[WebSocket request](https://docs.rime.ai/api-reference/stt/websockets).
Use `written` for all languages. Indonesian does not support `verbatim`.
The `tagged` mode supports German, English, Spanish, French, Italian and Dutch.
With automatic detection the service can reject the selected mode if it
does not support the detected language.

Other PCM rates and stereo input are converted to 16 kHz mono. Remote audio
URLs must be fetched separately. Input ends when the iterator finishes or
yields an `is_final` chunk. Only the service's `done` event becomes a final
transcript; a lost connection raises instead of promoting the last partial.
The final language is the one the service reports. Service failures raise
`roomkit_providers.stt.STTError` with `error_type`, `retryable` and an optional
`request_id`. A microphone failure discards the unfinished turn and propagates
the original exception.

Rime does not detect utterance boundaries. With `VoiceChannel`, configure a
pipeline VAD, or use `batch_mode=True` and call `flush_stt()` explicitly.
Do not use continuous STT mode. There is no diarization or confidence score.
Each utterance owns a connection, limited to 120 seconds including processing
and 16 MiB of PCM. `final_timeout_s` (default 10 seconds) bounds the wait after
the end marker. Context terms joined with `", "` must fit in 1024 UTF-8 bytes.

## Synthesis

```python
from roomkit_providers.tts.rime import RimeTTSConfig, RimeTTSProvider

tts = RimeTTSProvider(RimeTTSConfig(
    api_key=os.environ["RIME_API_KEY"],
    model="coda",                  # or mistv3
    voice_id="astra",
    language="en",
    sample_rate=24000,
    time_scale_factor=1.0,          # lower is faster, higher is slower
))

audio = await tts.synthesize("Hello!")  # WAV data URL, duration and transcript
async for chunk in tts.synthesize_stream("Hello!"):
    await play_pcm(chunk)
async for chunk in tts.synthesize_stream_input(llm_text_stream):
    await play_pcm(chunk)
```

Text fragments retain their spaces and punctuation. Audio arrives while text
is still being supplied. Each synthesis has an independent socket and context;
closing its iterator cancels only that synthesis. `timeout_s` bounds the whole
synthesis, including time waiting for text.

Choose a voice matching the model and language. `available_voices()` supplies
a starter English voice; `await tts.list_voices(language="fr")` queries the
public catalog for the configured model. For example, Coda supports
`voice_id="aurelie", language="fr"`. Dialogue context and cloning are unsupported.
Use these providers in a `VoiceChannel` with your existing backend, VAD and AI
channel. `roomkit-examples/python/voice/tts/voice_rime.py` synthesizes a sentence and transcribes it
with the same Rime key, without a microphone or separate LLM.

## Prism speech-to-speech

```python
from roomkit import RealtimeVoiceChannel
from roomkit.voice.realtime import RimeRealtimeConfig, RimeRealtimeProvider

provider = RimeRealtimeProvider(RimeRealtimeConfig(
    api_key=os.environ["RIME_API_KEY"],
    voice_id="astra",              # astra, aurora, brando, wawona
    eagerness="auto",
    end_of_turn_timeout_ms=5000,
))
channel = RealtimeVoiceChannel(
    "voice", provider=provider, transport=transport,
    input_sample_rate=16000, output_sample_rate=24000,
    system_prompt="Keep your spoken replies brief.",
)
```

Leave the channel's pipeline VAD unset: it then uses Prism's turn detection.
The adapter paces input in 20 ms frames and fills
capture gaps with silence. Keep microphone capture active during playback for
barge-in; use headphones or acoustic echo cancellation. Buffering is limited
to five seconds: supply live audio, not a recording uploaded faster than real
time. For a microphone/speaker conversation:

```bash
uv sync --extra rime --extra local-audio --extra webrtc-aec --extra console
RIME_API_KEY=... CONSOLE=1 uv run --locked --extra rime --extra local-audio --extra webrtc-aec --extra console python -m realtime.realtime_voice_local_rime
```

`CONSOLE=1` enables the same voice dashboard as the other local examples.
It is disabled when the variable is unset or `0`, and closed on shutdown.

The example enables WebRTC AEC by default through the existing local backend,
which resamples the 24 kHz playback reference to the 16 kHz capture rate.
`AEC=webrtc|speex|0` chooses or disables cancellation; `AEC_DELAY_MS` sets an
optional measured delay. Without AEC, playback mutes the microphone.
`MUTE_MIC=0|1` overrides this choice; use `AEC=0 MUTE_MIC=0` with headphones.

The provider maps transcripts, audio, speech/response boundaries, errors,
usage and function calls onto the realtime callbacks. Late user transcripts
remain independent of the assistant's reply. Tool results are submitted once;
continuation waits for every result's acknowledgement and the parent reply's
completion. Cancelling a response does not undo tools already issued.

Text injection preserves intent: user text becomes a typed user turn, system
text becomes an application instruction, and assistant text becomes an
instruction to speak the quoted line. Silent injection appends history.
`sent` means the service acknowledged the command; a missing acknowledgement
returns `unknown` to avoid inviting a replay of a possibly accepted turn.

`reconfigure()` updates instructions, tools, voice and `interrupt_response` on
the same connection. `provider_config` also accepts `eagerness`,
`end_of_turn_timeout_ms` and `truncation`; eagerness and end-of-turn timeout are
fixed at setup. Temperature and client endpointing are explicitly rejected.

A dropped connection is reported and closed without automatic reconnection
that would silently reset the conversation. Context preservation is not
advertised because Prism can evict old turns. RoomKit's `full_duplex` stays
false: Prism exposes response boundaries and native function calls.

## Verification and lifecycle

```bash
uv run pytest tests/voice/stt/test_rime.py tests/voice/tts/test_rime.py tests/voice/realtime/test_rime.py
```

These contract tests use local WebSocket servers. `tests/voice/test_rime_live.py`
is skipped unless `RIME_API_KEY` is set; enabling it makes billable service calls.
Close providers with `await close()` when using them directly. Channels manage
their lifetime in a RoomKit app.

Protocol references: [STT](https://docs.rime.ai/api-reference/stt/websockets),
[Coda](https://docs.rime.ai/api-reference/coda/websocket-v1),
[Mist v3](https://docs.rime.ai/api-reference/mistv3/websocket-v1),
[Prism](https://docs.rime.ai/api-reference/prism/websocket).
