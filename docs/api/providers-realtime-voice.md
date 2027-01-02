# Realtime Voice

Speech-to-speech AI conversations using providers like Google Gemini Live, OpenAI Realtime, and xAI Grok Realtime. Audio flows directly between the client and the AI provider; transcriptions are emitted into the Room so other channels (supervisor dashboards, logging) see the conversation.

## RealtimeVoiceChannel

::: roomkit.RealtimeVoiceChannel

## ToolHandler

```python
ToolHandler = Callable[
    [str, dict[str, Any]],
    Awaitable[str],
]
```

Async callback for executing tool/function calls from the AI provider. Receives `(tool_name, arguments)` and returns a JSON string.

## Provider ABC

::: roomkit.voice.realtime.RealtimeVoiceProvider

## Transport ABC

All realtime transports extend [`VoiceBackend`](providers-voice.md#roomkit.voice.VoiceBackend).

## Session & State

See [`VoiceSession`](providers-voice.md#roomkit.voice.VoiceSession) and [`VoiceSessionState`](providers-voice.md#roomkit.voice.VoiceSessionState).

## Events

::: roomkit.voice.realtime.RealtimeTranscriptionEvent

::: roomkit.voice.realtime.RealtimeSpeechEvent

::: roomkit.voice.realtime.RealtimeToolCallEvent

::: roomkit.voice.realtime.RealtimeErrorEvent

::: roomkit.voice.realtime.RealtimeDelegationEvent

## Callback Types

| Callback | Signature |
|----------|-----------|
| `RealtimeAudioCallback` | `(RealtimeSession, bytes) -> Any` |
| `RealtimeTranscriptionCallback` | `(RealtimeSession, str, str, bool) -> Any` |
| `RealtimeSpeechStartCallback` | `(RealtimeSession) -> Any` |
| `RealtimeSpeechEndCallback` | `(RealtimeSession) -> Any` |
| `RealtimeToolCallCallback` | `(RealtimeSession, str, str, dict) -> Any` |
| `RealtimeResponseStartCallback` | `(RealtimeSession) -> Any` |
| `RealtimeResponseEndCallback` | `(RealtimeSession) -> Any` |
| `RealtimeErrorCallback` | `(RealtimeSession, str, str) -> Any` |
| `RealtimeDelegationCallback` | `(RealtimeSession, str, str) -> Any` — `(session, delegation_id, target)` |

## Concrete Providers

### Gemini Live

```python
from roomkit_providers.realtime.gemini import GeminiLiveConfig, GeminiLiveProvider

provider = GeminiLiveProvider(
    GeminiLiveConfig(
        api_key="...",
        model="gemini-3.8-live",
    )
)
```

Install with `python -m pip install "roomkit-providers>=0.21.0"`.

Use 24 kHz output. Standard Live supports local or server VAD. Duplex requires server VAD. The native
client accepts `thinking_level`, `start_of_speech_sensitivity`,
`end_of_speech_sensitivity`, `silence_duration_ms` and `prefix_padding_ms`.
See [realtime speech migration](../guides/migrating-providers.md#realtime-speech)
for settings that still need the legacy client.

### OpenAI Realtime

```python
from roomkit_providers.realtime.openai import OpenAIRealtimeConfig, OpenAIRealtimeProvider

provider = OpenAIRealtimeProvider(
    OpenAIRealtimeConfig(
        api_key="...",
        model="gpt-realtime-2.1",
    )
)
```

Supports `provider_config` metadata keys: `codec`, `stt_model`, `language`,
`transcription_prompt`, `noise_reduction`, `turn_detection_type`, `eagerness`,
`threshold`, `silence_duration_ms`, `prefix_padding_ms`, `idle_timeout_ms`,
`interrupt_response`, `create_response`, `speed`, `reasoning_effort`.

Install with `python -m pip install "roomkit-providers>=0.21.0"`.

### OpenAI GPT-Live (full-duplex)

```python
from roomkit_providers.realtime.openai_live import HostedReasoning, OpenAILiveConfig, OpenAILiveProvider

provider = OpenAILiveProvider(
    OpenAILiveConfig(
        api_key="...",
        model="gpt-live-1.2",  # defaults to gpt-live-1.1
        delegation=HostedReasoning(model="gpt-5.6-terra", instructions="..."),
    )
)
```

For a browser-owned GPT-Live 1.2 camera session, call
`await provider.negotiate_webrtc(WebRTCOffer(sdp, video=True))` with
`WebRTCOffer` from `roomkit.voice.realtime`. See the
[direct WebRTC guide](../guides/realtime-voice-providers.md#direct-camera-sessions-with-gpt-live-12)
for the media path, access controls and lifecycle.

A different API from OpenAI Realtime: full-duplex, no tools on the live model,
reasoning delegated to a backend (RFC §12.4.1). `full_duplex` is `True`, so the
channel runs no barge-in path; response and speech boundaries are synthesized
from transcript deltas with `turn_gap_ms` of quiet. Session metadata accepts
`codec`, `history` and `speech_eagerness` under `provider_config`. See the [guide](../guides/realtime-voice-providers.md#openai-gpt-live-full-duplex).

Install with `python -m pip install "roomkit-providers>=0.21.0"`.

#### Legacy SDK references

::: roomkit.providers.openai.OpenAILiveProvider

::: roomkit.providers.openai.HostedReasoning

::: roomkit.providers.openai.IntegratorReasoning

::: roomkit.providers.openai.LiveDelegationPolicy

### xAI Grok Realtime

```python
from roomkit_providers.realtime.xai import XAIRealtimeConfig, XAIRealtimeProvider

provider = XAIRealtimeProvider(
    XAIRealtimeConfig(
        api_key="...",
        model="grok-2-audio",
        voice="eve",
        transcription_model="grok-2-audio",
    )
)
```

Install `roomkit-providers>=0.21.0`.

Supports `provider_config` metadata keys: `turn_detection_type`, `threshold`, `silence_duration_ms`, `prefix_padding_ms`, `transcription_model`, `input_audio_format`, `output_audio_format`, `modalities`.

Native tools: `web_search`, `x_search` (passed as `{"type": "web_search"}`).

Available voices: eve, ara, rex, sal, leo.

### Deepgram Voice Agent

Install `roomkit-providers>=0.22.0`.

```python
from roomkit_providers.realtime.deepgram import DeepgramAgentConfig, DeepgramAgentProvider

provider = DeepgramAgentProvider(
    DeepgramAgentConfig(
        api_key="...",
        listen_model="nova-3",           # STT stage
        think_model="gpt-4o-mini",       # LLM stage
        speak_model="aura-2-thalia-en",  # TTS stage
    )
)
```

Install with: `pip install roomkit[realtime-deepgram]`

Supports `provider_config` metadata keys: `listen_model`, `listen_version`, `listen_language`, `keyterms`, `smart_format`, `think_provider`, `think_model`, `think_endpoint`, `context_length`, `speak_model`, `speak_language`, `greeting`, `tags`, `input_encoding`, `output_encoding`, `output_container`, `output_bitrate`, `settings`.

Deepgram detects turns. The client returns final user transcripts, assistant fragments and a final assistant transcript. Use `reconfigure()` to patch the live session through `UpdateThink` or `UpdateSpeak`. See the [Realtime Voice Providers guide](../guides/realtime-voice-providers.md#deepgram-voice-agent).

::: roomkit_providers.realtime.deepgram.DeepgramAgentProvider

::: roomkit_providers.realtime.deepgram.DeepgramAgentConfig

### ElevenLabs Agents

Install `roomkit-providers>=0.22.0`. Use mono PCM16 with
`input_sample_rate=16000` and `output_sample_rate=16000` on the channel.
See the [configuration guide](../guides/realtime-voice-providers.md#elevenlabs-conversational-ai)
for signed connections, client tools and response boundaries.

```python
from roomkit_providers.realtime.elevenlabs import ElevenLabsRealtimeConfig, ElevenLabsRealtimeProvider

provider = ElevenLabsRealtimeProvider(
    ElevenLabsRealtimeConfig(api_key=api_key, agent_id=agent_id)
)
```

::: roomkit_providers.realtime.elevenlabs.ElevenLabsRealtimeProvider

::: roomkit_providers.realtime.elevenlabs.ElevenLabsRealtimeConfig

### Qwen Audio Live

Install `roomkit-providers>=0.21.0`. See the [Qwen Audio Live guide](../guides/qwen-audio-live.md) for the microphone example, audio rates, frontend tools and hosted reasoning.

```python
from roomkit_providers.realtime.qwen import QwenLiveConfig, QwenLiveProvider

provider = QwenLiveProvider(QwenLiveConfig(api_key=key, frontend_tools=True))
```

Use 16 kHz mono PCM16 input, 24 kHz output and server VAD. Qwen handles
hosted reasoning. Set `frontend_tools=True` to accept application tool calls.
From 0.34, the model is `qwen-audio-4-live` unless you set another one.

### Rime Prism

Install `roomkit-providers>=0.23.0`. English speech-to-speech with
16 kHz input, 24 kHz output, native turn detection and function tools.
See the [Rime guide](../guides/rime.md) for configuration and supported capabilities.

::: roomkit_providers.realtime.rime.RimeRealtimeProvider

::: roomkit_providers.realtime.rime.RimeRealtimeConfig

### PersonaPlex

Pass a `PersonaPlexConfig` with the server URL when creating the provider.
See the [realtime guide](../guides/realtime-voice-providers.md#personaplex).

::: roomkit_providers.realtime.personaplex.PersonaPlexConfig

::: roomkit_providers.realtime.personaplex.PersonaPlexRealtimeProvider

### Anam

Install `roomkit-providers[anam]>=0.23.0`. See the [avatar guide](../guides/anam-avatar.md).

::: roomkit_providers.anam.AnamConfig

::: roomkit_providers.anam.AnamRealtimeProvider

::: roomkit_providers.anam.AnamAvatarProvider

## Reasoning Delegation

A realtime provider that advertises `supports_integrator_delegation` can hand
the caller's request to an application backend (RFC §12.4.1). See the [Reasoning Delegation guide](../guides/reasoning-delegation.md).

::: roomkit.voice.realtime.ReasoningBackend

::: roomkit.voice.realtime.ReasoningRequest

::: roomkit.voice.realtime.ToolCallResult

::: roomkit.voice.realtime.ReasoningOutput

::: roomkit.voice.realtime.TranscriptLine

::: roomkit.voice.realtime.AgentReasoningBackend

::: roomkit.voice.realtime.AIProviderReasoningBackend

::: roomkit.voice.realtime.ReasoningCutShortError

## Transports

### WebSocket Transport

```python
from roomkit_providers.voice import WebSocketRealtimeTransport

transport = WebSocketRealtimeTransport()
```

Handles bidirectional audio over WebSocket. Client sends `{"type": "audio", "data": "<base64 PCM>"}`, server sends audio, transcriptions, and speaking indicators as JSON messages.

Install with `pip install 'roomkit-providers[websocket]>=0.28.0'`.

### FastRTC Transport (WebRTC)

```python
from roomkit_providers.voice import FastRTCRealtimeTransport, mount_fastrtc_realtime

transport = FastRTCRealtimeTransport(
    input_sample_rate=16000,   # Mic input sample rate
    output_sample_rate=24000,  # Provider output sample rate
)

# Mount WebRTC endpoints on FastAPI app
mount_fastrtc_realtime(app, transport, path="/rtc-realtime")
```

WebRTC-based transport using [FastRTC](https://github.com/gradio-app/fastrtc) in **passthrough mode** (no VAD). Audio flows bidirectionally between the browser and the speech-to-speech AI provider, which handles its own server-side VAD.

With `FastRTCVoiceBackend`, the RoomKit audio pipeline handles speech detection. With `FastRTCRealtimeTransport`, the speech-to-speech provider detects turns.

Install with: `pip install "roomkit-providers[fastrtc]>=0.19.0"`

**Connection flow:**

1. `mount_fastrtc_realtime(app, transport)` creates a FastRTC `Stream` with a passthrough handler
2. Browser connects via WebRTC → FastRTC calls `handler.copy()` → `start_up()`
3. `start_up()` reads `webrtc_id` from FastRTC context, registers with transport
4. Transport fires `on_client_connected` callback (if set) — use to auto-create sessions
5. App calls `channel.start_session(room_id, participant_id, connection=webrtc_id)`
6. `start_session()` → `transport.accept(session, webrtc_id)` maps session to handler
7. `receive()`/`emit()` now flow audio with session context

**Audio format conversion:**

FastRTC works with `(sample_rate, numpy.ndarray[int16])` tuples. The transport ABC uses raw `bytes` (PCM16 LE). Conversion is automatic:

- Inbound: `audio_array.tobytes()` → fire callbacks with bytes
- Outbound: `np.frombuffer(audio_bytes, dtype=np.int16)` → return as `(rate, array)`

**DataChannel messages:**

JSON messages (transcriptions, speaking indicators) are sent via the WebRTC DataChannel using `send_message()`.

| Transport | Protocol | VAD | Dependency |
|-----------|----------|-----|------------|
| `WebSocketRealtimeTransport` | WebSocket | Provider-side | `roomkit-providers[websocket]>=0.28.0` |
| `FastRTCRealtimeTransport` | WebRTC | Provider-side | `roomkit-providers[fastrtc]` |

Import both names from `roomkit_providers.voice`.

## Mock Classes

::: roomkit.voice.realtime.MockRealtimeProvider

::: roomkit.voice.realtime.MockRealtimeTransport

## Usage Example

```python
from roomkit import RoomKit, RealtimeVoiceChannel
from roomkit_providers.realtime.gemini import GeminiLiveConfig, GeminiLiveProvider
from roomkit_providers.voice import WebSocketRealtimeTransport

# Configure provider and transport
provider = GeminiLiveProvider(GeminiLiveConfig(api_key="...", model="gemini-3.8-live"))
transport = WebSocketRealtimeTransport()

# Create and register the channel
channel = RealtimeVoiceChannel(
    "realtime-voice",
    provider=provider,
    transport=transport,
    system_prompt="You are a helpful voice assistant.",
    voice="Aoede",
)

kit = RoomKit()
kit.register_channel(channel)

# Create room and attach
room = await kit.create_room(room_id="voice-room")
await kit.attach_channel("voice-room", "realtime-voice")

# When a WebSocket connection arrives:
session = await channel.start_session(
    "voice-room", "participant-1", websocket
)

# Transcriptions are emitted as RoomEvents —
# other channels in the room see the conversation.

# Text from other channels enters the AI session as its author's
# quoted words, never as an instruction: a supervisor typing
# "Offer 20% discount" via WebSocket reaches the model as
#   supervisor-ws: “Offer 20% discount”
# To direct the model, the application delivers an instruction:
await kit.deliver(
    "voice-room", "Offer 20% discount", channel_id="realtime-voice", instruction=True
)
```

### With Tool Calling

```python
import json

from roomkit import Tool

async def lookup_order(order_id: str) -> str:
    return json.dumps({"status": "shipped", "eta": "Tomorrow"})

order_tool = Tool(
    name="lookup_order",
    description="Look up an order by ID",
    parameters={
        "type": "object",
        "properties": {"order_id": {"type": "string"}},
        "required": ["order_id"],
    },
    handler=lookup_order,
)

channel = RealtimeVoiceChannel(
    "realtime-voice",
    provider=provider,
    transport=transport,
    system_prompt="You are a helpful assistant with access to tools.",
    tools=[order_tool],
)
```

### With MCP (Advanced)

For MCP integration, `MCPToolProvider` lists the server's tools on entry and routes calls to it through `tool_handler`:

```python
from roomkit.tools import MCPToolProvider

async with MCPToolProvider.from_url("http://localhost:9998/mcp") as mcp:
    channel = RealtimeVoiceChannel(
        "realtime-voice",
        provider=provider,
        transport=transport,
        system_prompt="You are a helpful assistant with access to tools.",
        tools=mcp.get_tools_as_dicts(),
        tool_handler=mcp.as_tool_handler(),
    )
    ...  # run the room; leaving the block closes the connection
```

The provider reads every page of the listing and never lists again on a call; see the [MCP Tool Provider guide](../guides/mcp-tool-provider.md).

### With Delegation

Wire the `delegate_task` tool into a voice agent:

```python
from roomkit.tasks import DelegateHandler, setup_realtime_delegation, build_delegate_tool

handler = DelegateHandler(kit, notify="realtime-voice")
tool = build_delegate_tool([("exec-agent", "Runs background tasks")])
setup_realtime_delegation(channel, handler, tool=tool)
```

See [`setup_realtime_delegation()`](delegation.md) for details.

### With Vision Injection

Wire screen/camera vision into the voice session:

```python
from roomkit.video import setup_realtime_vision

setup_realtime_vision(kit, room_id="room-1", voice_channel_id="realtime-voice")
```

Vision descriptions are injected via `inject_text(silent=True)` — the agent sees the context on its next turn without interrupting the conversation. Unchanged descriptions are automatically deduplicated.

See [`setup_realtime_vision()`](../guides/video-vision.md#realtime-voice-integration) for details.

### With FastRTC (WebRTC)

```python
from fastapi import FastAPI
from roomkit import RoomKit, RealtimeVoiceChannel
from roomkit_providers.realtime.gemini import GeminiLiveConfig, GeminiLiveProvider
from roomkit_providers.voice import FastRTCRealtimeTransport, mount_fastrtc_realtime

app = FastAPI()

provider = GeminiLiveProvider(GeminiLiveConfig(api_key="...", model="gemini-3.8-live"))
transport = FastRTCRealtimeTransport(
    input_sample_rate=16000,
    output_sample_rate=24000,
)

channel = RealtimeVoiceChannel(
    "realtime-voice",
    provider=provider,
    transport=transport,
    system_prompt="You are a helpful voice assistant.",
    voice="Aoede",
)

kit = RoomKit()
kit.register_channel(channel)

# Mount WebRTC endpoints
mount_fastrtc_realtime(app, transport, path="/rtc-realtime")

# Auto-create sessions when WebRTC clients connect
async def on_connected(webrtc_id: str):
    room = await kit.create_room()
    await kit.attach_channel(room.id, "realtime-voice")
    await channel.start_session(room.id, "user-1", connection=webrtc_id)

transport.on_client_connected(on_connected)
```
