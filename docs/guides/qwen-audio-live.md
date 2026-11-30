# Qwen Audio Live

Use a `RealtimeVoiceChannel` to talk to Qwen while it is speaking, call a RoomKit tool from the voice model, or hand a question to a Qwen-hosted reasoning model. The WebSocket service is `qwen-audio-3.1-live`. RoomKit requests the `qwen-audio-4.0-realtime-preview` frontend with duplex turn detection.

## Try it with a microphone

Use headphones to keep the microphone open during playback. Set `DASHSCOPE_API_KEY` to a QwenCloud key for Singapore. For a Beijing key, also set `QWEN_REGION=cn-beijing`. From a RoomKit checkout that includes the provider, run:

```bash
uv run --extra websocket --extra local-audio python examples/realtime_voice_local_qwen.py
```

Ask Qwen to count slowly, then interrupt with another question. Ask “How many black umbrellas are in stock?” to exercise the demo function. The terminal logs one invocation and the voice reports 37. Ask for a multiplication to try the hosted reasoning model. Press Ctrl+C to end the session. `QWEN_VOICE` selects the voice (default `yunshu` in this example) and `QWEN_BACKEND_MODEL` selects the hosted model (default `qwen4-max`). [Microphone example](https://github.com/roomkit-live/roomkit/blob/main/examples/realtime_voice_local_qwen.py)

## Connect your channel

```python
import os

from roomkit import RealtimeVoiceChannel
from roomkit.voice.backends import LocalAudioBackend
from roomkit.voice.realtime import QwenLiveConfig, QwenLiveProvider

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
        mute_mic_during_playback=False,  # Headphones
    ),
    voice="yunshu",
)
```

Audio is mono PCM16 at 16 kHz on input and 24 kHz on output. The model handles overlapping speech. It streams both speakers’ transcripts, and RoomKit groups fragments into turns. For session usage, register `provider.on_usage(...)` to receive cumulative `live_seconds` and any hosted backend token usage.

| Operation | Configuration and behavior |
|---|---|
| Call an application function | Set `frontend_tools=True` and pass `tools` and `tool_handler` to the channel. Calls go through RoomKit’s tool policy. Qwen can report a completed call twice; the provider answers each call once. |
| Hosted reasoning | Set `backend_model` on the config. Qwen runs that model and speaks the answer. Use frontend tools for functions executed by your application. |
| Text injection | `inject_text(session, text, role="user")` opens a native typed turn and Qwen answers it. Silent context, instructions and assistant lines return `not_sent`. |

## Try it without audio hardware

The probe streams synthetic participant audio at real-time pace and can save the audio returned to the participant. The speech cases require FFmpeg with its `flite` filter. The hosted calculation uses a typed question to avoid input transcription errors. The probe checks the answer in the output transcript and measures audio delivered to the participant. Play the captured WAV to verify the spoken words.

```bash
uv run --extra websocket python examples/realtime_qwen_live_probe.py duplex --wav qwen-duplex.wav
uv run --extra websocket python examples/realtime_qwen_live_probe.py frontend
uv run --extra websocket python examples/realtime_qwen_live_probe.py hosted
```

RoomKit currently delegates reasoning to the Qwen-hosted model. In experiments with a client-side reasoning backend, Qwen acknowledged the returned result but did not speak it. [Headless probe](https://github.com/roomkit-live/roomkit/blob/main/examples/realtime_qwen_live_probe.py) · [QwenCloud WebSocket protocol](https://docs.qwencloud.com/api-reference/qwen-audio-live/websocket-access)
