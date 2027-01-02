# Qwen Audio Live

Run Python examples from [`roomkit-examples/python/`](https://github.com/roomkit-live/roomkit-examples/tree/main/python).

Use a `RealtimeVoiceChannel` to talk to Qwen while it is speaking, call a RoomKit tool from the voice model, or hand a question to a Qwen-hosted reasoning model. From `roomkit-providers` 0.34, a session runs `qwen-audio-4-live`. Earlier versions run `qwen-audio-3.1-live`, which you can still [select](#models).

```bash
python -m pip install roomkit "roomkit-providers>=0.34.0"
```

Pass the key by name as `api_key=`. The service runs remotely. The client opens
its WebSocket in the application process and requires no Python WebSocket driver.
For recognition or synthesis alone, see [Qwen Audio speech](stt-tts-providers.md#qwen-audio-cloud-api-streaming-batch).

## Try it with a microphone

The example keeps the microphone open during playback and uses WebRTC echo cancellation with speakers. With headphones, set `AEC=0` to disable it. Set `DASHSCOPE_API_KEY` to a QwenCloud key for Singapore. For a Beijing key, also set `QWEN_REGION=cn-beijing`. Run the example with the local audio and WebRTC extras.

```bash
uv run --extra providers --extra local-audio --extra webrtc-aec python -m realtime.realtime_voice_local_qwen
```

If QwenCloud refuses to open a session, the example exits with status 1 and shows the error code and request ID when available. A GPU memory error during speech synthesis setup comes from QwenCloud. Include the request ID when reporting it.

A `Speaker underrun` means the local player ran out of audio. The demo uses a 240 ms playback buffer for short delays between Qwen packets. If the WebSocket delivers audio slower than playback for several seconds, gaps are still audible.

Ask Qwen to count slowly, then interrupt with another question. Ask “How many black umbrellas are in stock?” to exercise the demo function. The terminal logs one invocation and the voice reports 37. Ask for a multiplication to try the hosted reasoning model. Press Ctrl+C to end the session. `QWEN_VOICE` selects the voice (default `yunshu` in this example) and `QWEN_BACKEND_MODEL` selects the hosted model (default `qwen4-max`). [Microphone example](https://github.com/roomkit-live/roomkit-examples/blob/main/python/realtime/realtime_voice_local_qwen.py)

## Connect your channel

```python
import os

from roomkit import RealtimeVoiceChannel
from roomkit_providers.local_audio import LocalAudioBackend
from roomkit_providers.realtime.qwen import QwenLiveConfig, QwenLiveProvider

provider = QwenLiveProvider(QwenLiveConfig(
    api_key=os.environ["DASHSCOPE_API_KEY"],
    backend_model="qwen4-max",
    frontend_tools=True,
))
channel = RealtimeVoiceChannel(
    "voice",
    provider=provider,
    transport=LocalAudioBackend(
        input_sample_rate=16000,
        output_sample_rate=24000,
        rt_prebuffer_ms=240,
        mute_mic_during_playback=False,  # Headphones
    ),
    voice="zhixia",
)
```

`QwenLiveProvider.available_voices()` lists the 12 built-in voices without a
connection. Version 4 speaks with `zhixia` when you choose none. It also takes
the ID of a [cloned voice](stt-tts-providers.md#qwen-audio-voice-cloning).

Audio is mono PCM16 at 16 kHz on input and 24 kHz on output. The model handles overlapping speech. It streams both speakers’ transcripts, and RoomKit groups fragments into turns. For session usage, register `provider.on_usage(...)` to receive cumulative `live_seconds`, split into `active_seconds` and `paused_seconds`, and any hosted backend token usage.

| Operation | Configuration and behavior |
|---|---|
| Call an application function | Set `frontend_tools=True` and pass `tools` and `tool_handler` to the channel. Calls go through RoomKit’s tool policy. Qwen can report a completed call twice; the provider answers each call once. |
| Hosted reasoning | Set `backend_model` on the config. Qwen runs that model and speaks the answer. Use frontend tools for functions executed by your application. With version 4, `backend_model=None` leaves every answer to the voice model. |
| When to delegate | A system prompt replaces the service's own, so the provider adds the service's delegation policy after yours. Write your own in `delegation_policy`, or pass an empty text to add nothing. Version 4 only. |
| Text injection | `inject_text(session, text, role="user")` opens a native typed turn and Qwen answers it. Silent context, instructions and assistant lines return `not_sent`. |

## Put a silent session on standby

A session is billed for as long as it is open. With version 4, set
`idle_timeout_s` to put it on standby after 5 to 60 seconds without
conversation, at half the rate. Keep sending the microphone: the caller's voice
wakes the session. `wake_threshold` says how sure of hearing speech the service
must be, from 0 (sensitive) to 1.

```python
config = QwenLiveConfig(
    api_key=os.environ["DASHSCOPE_API_KEY"],
    idle_timeout_s=30,
)
```

Typed text does not wake a session. It waits until the caller speaks.

## Continue an earlier conversation

Version 4 takes the messages of an earlier conversation when a session starts.
It answers none of them, and the voice model knows what was said.

```python
session = await channel.start_session(
    "room",
    "julie",
    connection=None,
    metadata={"provider_config": {"history": [
        {"role": "user", "content": "My name is Julie."},
        {"role": "assistant", "content": "Hello Julie."},
    ]}},
)
```

The provider sends the latest 128 messages of the caller and the assistant, up
to 1 MiB. Put instructions in the system prompt: other roles are left out.

## Models

| `QwenLiveConfig.model` | Hosted reasoning | Standby and history |
|---|---|---|
| `qwen-audio-4-live` (default from 0.34) | `qwen4-max`, another model, or `None` | Yes |
| `qwen-audio-3.1-live` | Required | No |

The provider refuses a 3.1 configuration without a hosted model or with a
standby. Upgrading `roomkit-providers` to 0.34 changes the model of an
application that set none. Set `model="qwen-audio-3.1-live"` to keep the
earlier one.

## Try it without audio hardware

The probe streams synthetic participant audio at real-time pace and can save the audio returned to the participant. The speech cases require FFmpeg with its `flite` filter. The hosted calculation uses a typed question to avoid input transcription errors. The probe checks the answer in the output transcript and measures audio delivered to the participant. Play the captured WAV to verify the spoken words.

```bash
uv run --extra providers python -m realtime.realtime_qwen_live_probe duplex --wav qwen-duplex.wav
uv run --extra providers python -m realtime.realtime_qwen_live_probe frontend
uv run --extra providers python -m realtime.realtime_qwen_live_probe hosted
```

Qwen Live delegates reasoning to the Qwen-hosted model. Supplying a local `reasoning_backend` to the RoomKit channel triggers a configuration warning. The channel keeps no transcript for that backend. In experiments with a client-side reasoning backend, Qwen acknowledged the returned result but did not speak it. [Headless probe](https://github.com/roomkit-live/roomkit-examples/blob/main/python/realtime/realtime_qwen_live_probe.py) · [QwenCloud WebSocket protocol](https://docs.qwencloud.com/api-reference/qwen-audio-live/websocket-access)
