# Migrate Python providers

Install the native package alongside the Python SDK. The current RoomKit development
branch warns when an application imports a migrated provider through its old public
name. The old names will be removed in a future release. Check the
[storage prerequisites](#storage-coordination-and-telemetry) before upgrading.

```bash
python -m pip install --upgrade roomkit "roomkit-providers>=0.33.0"
```

Upgrading the base SDK alone can leave an older provider package installed.
If a classifier uses `client=` or a webhook uses a custom transport, upgrade
both packages together. The SDK reports the installed version when these
operations require a newer binding.

Keep channels, events, interfaces and mocks in `roomkit`. In application code, move
the provider and its configuration together. Recreate clients after changing
credentials or endpoints. The base SDK still imports without installing providers.

Keep [`ACPChannel`](acp-channel.md) and `ACPTransport` in `roomkit`.
Install `roomkit[acp]` for the protocol client. The agent command or
connection comes from your application.

## Concrete configurations and messaging

On the SDK development branch, import the concrete settings from the same
package as the provider. You need `roomkit-providers>=0.32.0` even if you
only validate chat, image or delivery settings on a legacy import path.
Channel interfaces and mocks can still be imported with the base SDK alone.

Before

```python
from roomkit.providers.openai import OpenAIConfig
from roomkit.providers.telegram import TelegramBotProvider, TelegramConfig
from roomkit.providers.teams import BotFrameworkTeamsProvider, TeamsConfig
from roomkit.providers.buzz import BuzzAgent, BuzzAgentStopCause
from roomkit.providers.sms import extract_sms_meta
```

After

```python
from roomkit_providers.llm.openai import OpenAIConfig
from roomkit_providers.telegram.botapi import TelegramBot, TelegramConfig
from roomkit_providers.teams.botframework import BotFrameworkTeams, TeamsConfig
from roomkit_providers.buzz.agent import BuzzAgent, BuzzAgentStopCause
from roomkit_providers.sms import extract_sms_meta
```

- Replace `TelegramBotProvider(config)` with `TelegramBot(config)` and
  `BotFrameworkTeamsProvider(config)` with `BotFrameworkTeams(config)`.
  Import Telegram and Teams webhook readers from those same modules.
- With `roomkit-providers>=0.33.0`, replace
  `from roomkit.providers.teams import ConversationReferenceStore` with
  `from roomkit_providers.teams import ConversationReferenceStore`.
  Move `InMemoryConversationReferenceStore` and `TeamsMember` the same way.
  The old SDK names warn before removal. Keep importing `TeamsProvider` and
  `MockTeamsProvider` from `roomkit.providers.teams`, even without the extra.
- Pass unattached relays to [BuzzAgent](buzz.md). Its `run()` method attaches
  them, waits for shutdown and closes the kit.
- Native SMS metadata timestamps use UTC. If you need the original offset
  or the original payload object, import the reader from
  `roomkit_providers.sms.compat` during the transition.
- Private chat parsers are gone. For client tests, use a supported
  `transport=httpx2.MockTransport(handler)` to replay wire responses.

## Model discovery and downloads

Install `roomkit-providers>=0.31.0` for offline catalogs and local model
files. The compatibility imports and command warn and will be removed in a
future release. Replace the module name in scripts and container builds.
Keep your existing `ROOMKIT_MODELS_DIR` and cached downloads.

| Previous use | Replacement |
|---|---|
| `from roomkit.local_models import find_local_model` | `from roomkit_providers.local_models import find_local_model` |
| `from roomkit import LocalModel` | `from roomkit_providers.local_models import LocalModel` |
| `python -m roomkit.local_models download ten-vad` | `python -m roomkit_providers.local_models download ten-vad` |
| `roomkit.providers.openai.models.MODELS` | `OpenAI.available_models()` |
| `roomkit.providers.openai.image_models.MODELS` | `OpenAIImage.available_models()` |

```python
from roomkit_providers.image.openai import OpenAIImage
from roomkit_providers.llm.openai import OpenAI

chat_ids = [model.id for model in OpenAI.available_models()]
image_ids = [model.id for model in OpenAIImage.available_models()]
```

These class methods work offline without a client or key. For live account
access, use `await provider.list_models()` on a configured chat client.
If you selected `muse-spark-1.3-contributor` or `muse-spark-1.2-contributor`,
choose a supported [Meta model](meta.md) explicitly.
Four Mistral 5 models now report additional capabilities.
See [Local models](local-models.md) for cache paths and downloads.

## Terminal consoles

Install the terminal extra alongside the SDK.

```bash
python -m pip install --upgrade roomkit "roomkit-providers[console]>=0.29.0"
```

| Previous import | Current import |
| --- | --- |
| `from roomkit import RoomKitConsole` | `from roomkit_providers.console import RoomKitConsole` |
| `from roomkit.console import RoomKitConsole` | `from roomkit_providers.console import RoomKitConsole` |
| `from roomkit.console import terminal_input, terminal_select, Choice` | `from roomkit_providers.console import terminal_input, terminal_select, Choice` |

Keep `CLIChannel` in `roomkit` and `DiscussionConsole` and `AgentCard` in
`roomkit.console`. The SDK handles routing, permissions and discussion
commands. The provider draws the prompt and dashboard. When sharing one
channel between rooms, `await cli.run(kit, "second")` now targets `second`
in both plain and interactive modes.

Plain CLI needs no extra. The updated `roomkit[console]` extra installs
the renderer. Upgrade both packages together so inline choices and the
[interactive prompt](cli-channel.md) share one terminal. Open the voice
dashboard inside the event loop and call `await dashboard.stop()` in a
`finally` block before closing RoomKit.

## Conferences, event streams and realtime voice

From version 0.28.0, change the imports below. The same constructor arguments
work. The SDK retains the old paths with a `FutureWarning` until a future
release removes them.

| Former module | New module | Names |
| --- | --- | --- |
| `roomkit`, `roomkit.conference` or `roomkit.conference.livekit` | `roomkit_providers.conference` | `LiveKitConferenceBackend`, `LiveKitConfig` |
| `roomkit.conference.livekit` | `roomkit_providers.conference` | `VoicePublicationError` |
| `roomkit.voice.realtime` or `roomkit.voice.realtime.ws_transport` | `roomkit_providers.voice` | `WebSocketRealtimeTransport` |
| `roomkit.sources` | `roomkit_providers.sources` | `SSESource`, `WebSocketSource` |
| `roomkit.sources.sse` | `roomkit_providers.sources.sse` | `SSESource`, `SSEEventParser`, `default_json_parser` |
| `roomkit.sources.websocket` | `roomkit_providers.sources.websocket` | `WebSocketSource`, `MessageParser`, `default_json_parser` |

SSE previously worked with the base SDK alone. Install `roomkit-providers>=0.28.0`
for SSE, add `[websocket]` for WebSocket streams or `[livekit]` for conferences.
The SDK's `websocket` and `livekit` extras also install those dependencies.

```bash
python -m pip install --upgrade "roomkit-providers[livekit,websocket]>=0.28.0"
```

Keep `ConferenceChannel`, `MockConferenceBackend`, `VoiceSession` and the source
interfaces in the SDK. Existing LiveKit settings still use `LIVEKIT_URL`,
`LIVEKIT_API_KEY` and `LIVEKIT_API_SECRET` unless supplied explicitly.
Keep the API secret on the server.

## Browser video

For continuous video from the browser, replace the import from
`roomkit.video.backends` or `roomkit.video.backends.websocket` with
`from roomkit_providers.video import WebSocketVideoBackend, mount_websocket_video`.
Install `roomkit-providers[websocket-video]>=0.27.0` for the FastAPI route.
The SDK's `get_websocket_video_backend()` still loads the class on demand.
The browser sends video frames using the existing five-byte header.
For an animation server receiving PCM, use the separate avatar adapter below.

## Video avatars

Starting with `roomkit-providers` 0.27.0, move the avatar implementations
to the video package. The development SDK keeps the former class imports
with a `FutureWarning` until their removal.

| Former import | Import from `roomkit_providers.video` | Extra |
| --- | --- | --- |
| `roomkit.video.avatar` or `roomkit.video.avatar.musetalk` | `MuseTalkAvatarProvider` | `musetalk` |
| `roomkit.video`, `roomkit.video.avatar` or `roomkit.video.avatar.websocket` | `WebSocketAvatarProvider` | `websocket-avatar` |

```python
from roomkit.video.avatar import AvatarProvider, MockAvatarProvider
from roomkit_providers.video import MuseTalkAvatarProvider, WebSocketAvatarProvider
```

The constructors are unchanged. A mock still works with the base SDK.
For [local animation](avatar.md#musetalkavatarprovider), prepare the
MuseTalk checkout and models separately. OpenCV 5 uses a center crop.
For [remote animation](avatar.md#websocketavatarprovider), check reverse
proxy routes. A base URL ending in `/demo` now serves both `/demo/start`
and `/demo/ws/stream`.

## Video filters, overlays and subtitles

The filters and rendering engines moved to `roomkit_providers.video` in
0.26.0. The development SDK keeps the old class and function imports with
a `FutureWarning` until their removal. Update the imports together with
the optional extras.

| Former import | Names now in `roomkit_providers.video` | Extra |
| --- | --- | --- |
| `roomkit` or `roomkit.video.pipeline.filter` | `FaceTouchFilter`, `FaceTouchConfig`, `FaceTouchSensitivity`, `FaceZone` | `mediapipe` |
| `roomkit.video.pipeline.filter` | `YOLODetectorFilter` | `yolo` |
| `roomkit.video.pipeline` | `CensorVideoFilter` | Base package |
| `roomkit.video.pipeline.filter` | `WatermarkFilter` | `local-video` |
| `roomkit.video.pipeline.transform` | `VideoEffectTransform` | `local-video` |
| `roomkit.video.pipeline.overlay` | `ImageOverlayRenderer`, `TextOverlayRenderer`, `subtitle_overlay` | `local-video` for OpenCV |
| `roomkit.video.pipeline.overlay` | `RichOverlayRenderer` | `video-overlay` for Pillow |

The same replacements apply to provider imports from
`roomkit.video.pipeline` and the corresponding implementation modules.
Keep the pipeline configuration, filter context, events, abstract types and
mocks in RoomKit. For example, change the old import
`from roomkit.video.pipeline import VideoPipelineConfig, WatermarkFilter`
to the following two imports.

```python
from roomkit.video.pipeline import VideoPipelineConfig
from roomkit_providers.video import WatermarkFilter

pipeline = VideoPipelineConfig(filters=[WatermarkFilter(text="Demo")])
```

Install `roomkit-providers[local-video]>=0.26.0` for this pipeline.
[Subtitle management](video-overlays.md) stays in the SDK. Supply a
custom `OverlayFilter` to `SubtitleManager` to use your own renderer.
The default text renderer comes from the provider package. Set the
`room_id` option on an SDK that supports it to limit which room supplies
transcripts. Use one filter per room.

The Python YOLO adapter expects Ultralytics weights or a compatible
export. The ONNX file used in the Rust object detection example returns
`pred_boxes` and `logits` separately and requires a different decoder.

YOLO keeps frame metadata when drawing boxes. MediaPipe samples each
camera independently. Text style colors are RGB. Remove any workaround
that reversed the red and blue channels for text.

## Continuous video capture

Move the class imports to `roomkit_providers.video`. The constructors and
the calls to `start_capture(session)` and `stop_capture(session)` stay the same.

| Former import from `roomkit.video.backends` | Installation |
| --- | --- |
| `LocalVideoBackend` (also from `.local`) | `roomkit-providers[local-video]>=0.25.0` |
| `ScreenCaptureBackend` (also from `.screen`) | `roomkit-providers[screen-capture]>=0.25.0` |

```python
from roomkit_providers.video import LocalVideoBackend, ScreenCaptureBackend

camera = LocalVideoBackend(device=0, fps=15)
screen = ScreenCaptureBackend(monitor=1, fps=2, scale=0.5)
```

The old class imports emit a `FutureWarning`. SDK extras `roomkit[local-video]`
and `roomkit[screen-capture]` install the corresponding package extras.
Pause and resume keep frame numbers and timestamps on the session timeline.
A read failure ends the session and notifies disconnect listeners once.
On SDKs with `roomkit.video.VideoCallbackTasks`, shutdown waits for pending
notifications unless they depend on shutdown itself. On earlier SDKs a
callback may finish after the backend closes.

Use the [screen capture backend](screen-capture.md) for a stream.
For a single image, choose [which model receives the pixels](screen-vision-tools.md#choosing-a-capture-tool).

## On-demand screen and webcam tools

Install the [Python vision adapters](screen-vision-tools.md#installation)
with `pip install "roomkit-tools[roomkit]>=0.9.0"` and add the capture
backend for your device. You can switch imports while still using RoomKit
0.126.0. That version bundles its own implementations and requires a
separate installation of `roomkit-tools` for the new imports.

After the migration, the SDK's `local-video`, `screen-capture` and
`screen-input` extras install `roomkit-tools` automatically. Imports from
`roomkit.video`, `roomkit.video.vision` and its `screen_input`, `screen_tool`
and `webcam_tool` modules emit a `FutureWarning` and will be removed in a
future release.

| Previous import | New import |
| --- | --- |
| `from roomkit.video.vision import DescribeScreenTool, ScreenInputTools` | `from roomkit_tools.roomkit.vision import DescribeScreenTool, ScreenInputTools` |
| `from roomkit.video.vision import DescribeWebcamTool, ListWebcamsTool` | `from roomkit_tools.roomkit.vision import DescribeWebcamTool, ListWebcamsTool` |

Move `WebcamInfo`, `capture_screen_frame`, `capture_webcam_frame`,
`list_webcams` and `save_frame` to the same import path. Keep
`VisionProvider` and `MockVisionProvider` in `roomkit.video.vision`.

The description tools send a frame to the configured vision provider
and return text to chat. The existing `CameraCapture` and `ScreenCapture`
tools include an image in the chat result. The description adapters
and visual input are available in Python first.

## Video codecs and recording

Install `roomkit-providers[video]>=0.24.0` for PyAV and
`roomkit-providers[local-video]>=0.24.0` for the OpenCV recorder.
The SDK extras `roomkit[video]` and `roomkit[local-video]` also install
the corresponding providers. Old class imports emit a `FutureWarning`
and will be removed in a future release.

| Former package | Current package | Classes |
| --- | --- | --- |
| `roomkit.video.pipeline.decoder` | `roomkit_providers.video` | `PyAVVideoDecoder` |
| `roomkit.video.pipeline.encoder` | `roomkit_providers.video` | `PyAVVideoEncoder` |
| `roomkit.video.pipeline.resizer` | `roomkit_providers.video` | `PyAVVideoResizer` |
| `roomkit.video.recorder` | `roomkit_providers.video` | `PyAVVideoRecorder`, `OpenCVVideoRecorder` |
| `roomkit.recorder` | `roomkit_providers.video` | `PyAVMediaRecorder` |

The same replacements apply to imports ending in `.pyav` or `.opencv`.
Keep the SDK's configuration, interfaces and mocks. For example, to
[record a room](room-media-recorder.md) with synchronized audio and video:

```python
from roomkit.recorder import MediaRecordingConfig, RoomRecorderBinding
from roomkit_providers.video import PyAVMediaRecorder
```

For a [single camera](pyav-video-recorder.md), use the path returned
by the recorder. OpenCV now includes a recording ID in each file name
so two recordings started in the same second can coexist. PyAV rejects
multi-file playlists. For room recordings, keep the encryption settings
you already use.

## Prism, PersonaPlex and Anam

Move both the configuration and the provider to the new import path.
The previous SDK paths issue a `FutureWarning` and will be removed.

| Previous import module | New import module | Classes |
| --- | --- | --- |
| `roomkit.voice.realtime` or `roomkit.voice.realtime.rime` | `roomkit_providers.realtime.rime` | `RimeRealtimeConfig`, `RimeRealtimeProvider` |
| `roomkit.providers.personaplex` | `roomkit_providers.realtime.personaplex` | `PersonaPlexConfig`, `PersonaPlexRealtimeProvider` |
| `roomkit.providers.anam` | `roomkit_providers.anam` | `AnamConfig`, `AnamRealtimeProvider`, `AnamAvatarProvider` |

For [Prism](rime.md), pass `api_key=` by name and keep server turn detection enabled.
Catch `roomkit.providers.ai.ProviderError` for rejected connection options,
live changes and tool results. Closing during setup fails the pending connection.
After disconnect, microphone writes on the old session are ignored, including
when another session reuses its ID.

For [PersonaPlex](realtime-voice-providers.md#personaplex), replace
`PersonaPlexRealtimeProvider(server_url=url, seed=seed)` with
`PersonaPlexRealtimeProvider(PersonaPlexConfig(server_url=url, seed=seed))`.
The native connection verifies TLS. Replace `ssl_verify=False` with a trusted
certificate or use `ws://` on loopback. Remove `sphn` once all calls use the new path.

For [Anam](anam-avatar.md), install `roomkit-providers[anam]>=0.23.0`.
Use `AnamRealtimeProvider` for a conversation or `AnamAvatarProvider` to feed
external TTS audio. Both use the official Anam Python SDK. The adapter
forwards speech and transcript callbacks, including full final messages.

## Realtime speech

Install `roomkit-providers>=0.22.0` and pass a configuration object to
the native speech client. Keep `RealtimeVoiceChannel`, room hooks and
tool handlers in RoomKit. Keep the transport separate from the model
so you can use the same client with a browser, a microphone or a phone.

### Before

```python
from roomkit.providers.gemini import GeminiLiveProvider
from roomkit.providers.openai import HostedReasoning, OpenAILiveProvider, OpenAIRealtimeProvider

gemini = GeminiLiveProvider(api_key=google_key)
realtime = OpenAIRealtimeProvider(api_key=openai_key)
live = OpenAILiveProvider(api_key=openai_key, delegation=HostedReasoning(model=backend))
```

### After

```python
from roomkit_providers.realtime.gemini import GeminiLiveConfig, GeminiLiveProvider
from roomkit_providers.realtime.openai import OpenAIRealtimeConfig, OpenAIRealtimeProvider
from roomkit_providers.realtime.openai_live import HostedReasoning, OpenAILiveConfig, OpenAILiveProvider

gemini = GeminiLiveProvider(GeminiLiveConfig(api_key=google_key, model="gemini-3.8-live"))
realtime = OpenAIRealtimeProvider(OpenAIRealtimeConfig(api_key=openai_key))
live = OpenAILiveProvider(
    OpenAILiveConfig(api_key=openai_key, delegation=HostedReasoning(model=backend))
)
```

- **Gemini Live** defaults to `gemini-live-1` in the provider package. Set
  the model explicitly to retain the SDK's `gemini-3.8-live` behavior.
  Use 24 kHz output. Standard Live supports local VAD with `server_vad=False`. Duplex requires server VAD. The [FastRTC example](https://github.com/roomkit-live/roomkit-examples/blob/main/python/realtime/realtime_voice_fastrtc.py)
  sends 16 kHz microphone audio.
- **OpenAI Realtime** takes 24 kHz PCM16 or 8 kHz G.711. Configure the
  channel's input and output rates accordingly. Pass `codec` in session
  metadata under `provider_config` to choose `pcma` instead of `pcmu`.
- **GPT-Live** defaults to application delegation. Import
  `IntegratorReasoning` and `LiveDelegationPolicy` from
  `roomkit_providers.realtime.openai_live`. Direct WebRTC requires
  RoomKit 0.126.0 or newer and an authorized `WebRTCOffer`.
- **Grok Realtime** keeps Eve as the default voice. Pass an
  `XAIRealtimeConfig` instance to the provider. Repeated input snapshots
  produce a single final transcript for each utterance.
- **Qwen Audio Live** requires 16 kHz input, 24 kHz output and server VAD.
  Pass `api_key=` by name. Enable `frontend_tools` only if the application
  handles tool calls. Hosted reasoning stays on QwenCloud.

| Previous import | Direct import since 0.21 |
| --- | --- |
| `from roomkit.providers.xai import XAIRealtimeConfig, XAIRealtimeProvider` | `from roomkit_providers.realtime.xai import XAIRealtimeConfig, XAIRealtimeProvider` |
| `from roomkit.voice.realtime import QwenLiveConfig, QwenLiveProvider` | `from roomkit_providers.realtime.qwen import QwenLiveConfig, QwenLiveProvider` |

```python
from roomkit_providers.realtime.xai import XAIRealtimeConfig, XAIRealtimeProvider
from roomkit_providers.realtime.qwen import QwenLiveConfig, QwenLiveProvider

grok = XAIRealtimeProvider(XAIRealtimeConfig(api_key=xai_key))
qwen = QwenLiveProvider(QwenLiveConfig(api_key=qwen_key, frontend_tools=True))
```

The old imports warn and load compatibility clients from `roomkit-providers`.
Keep the corresponding SDK extra during migration if you rely on Google SDK
configuration objects or on the original Python transports. Use the public
modules above for new code. Keep delegation settings and providers from
the same API together.

### Hosted agents since 0.22

Move both imports in the same change. The old paths emit `FutureWarning`
and load the original clients. Keep `roomkit[realtime-deepgram]` or
`roomkit[realtime-elevenlabs]` only while using those clients.

| Previous module | Native module |
| --- | --- |
| `roomkit.providers.deepgram` | `roomkit_providers.realtime.deepgram` |
| `roomkit.providers.elevenlabs` | `roomkit_providers.realtime.elevenlabs` |

```python
from roomkit_providers.realtime.deepgram import DeepgramAgentConfig, DeepgramAgentProvider
from roomkit_providers.realtime.elevenlabs import ElevenLabsRealtimeConfig, ElevenLabsRealtimeProvider

deepgram = DeepgramAgentProvider(DeepgramAgentConfig(api_key=deepgram_key))
elevenlabs = ElevenLabsRealtimeProvider(
    ElevenLabsRealtimeConfig(api_key=elevenlabs_key, agent_id=agent_id)
)
```

Keep your channel, transport and tool handlers. Use a secure WebSocket
endpoint for remote calls. Plain WebSocket is available on loopback for tests.
Deepgram supports live changes to the prompt, tools and voice. ElevenLabs
requires 16 kHz mono PCM16 in both directions. Set both channel rates and
declare the same client tools on the agent. Select `requires_auth=True`
to use a signed URL. Call `available_voices()` offline or await
`list_voices()` to query the ElevenLabs account.

## Browser calls

Install `python -m pip install --upgrade "roomkit-providers[fastrtc]>=0.19.0"`.
RoomKit's existing imports emit `FutureWarning` and will be removed in a
future release. Keep your channel, session factory, authentication callback
and ICE configuration. The transport runs in Python without Gradio.

### Before

```python
from roomkit.voice.backends import FastRTCVoiceBackend, mount_fastrtc_voice
from roomkit.video.backends import FastRTCVideoBackend, mount_fastrtc_av
from roomkit.voice.realtime import FastRTCRealtimeTransport, mount_fastrtc_realtime
from roomkit.webrtc import AsyncStreamHandler, Stream, current_context
```

### After

```python
from roomkit_providers.voice import (
    FastRTCVoiceBackend, mount_fastrtc_voice,
    FastRTCVideoBackend, mount_fastrtc_av,
    FastRTCRealtimeTransport, mount_fastrtc_realtime,
)
from roomkit_providers.webrtc import AsyncStreamHandler, Stream, current_context
```

Continue to import `auth_context` from `roomkit.voice`. The
[FastRTC guide](fastrtc-backend.md) shows how to mount the routes.

## Voice transports and video calls

Install the extras you use. For example, a SIP phone with a video track needs
`python -m pip install --upgrade "roomkit-providers[sip]>=0.17.0"`.
The Python transport adapters keep their constructors and callback signatures.
The older imports emit `FutureWarning` on the development branch.

### Before

```python
from roomkit.video.backends import SIPVideoBackend
from roomkit.voice.backends import PT_PCMU, SIPVoiceBackend
from roomkit.voice.realtime import SIPRealtimeTransport
```

### After

```python
from roomkit_providers.voice import PT_PCMU, SIPRealtimeTransport, SIPVideoBackend, SIPVoiceBackend
```

| Previously imported from | Names now in `roomkit_providers.voice` | Extra |
| --- | --- | --- |
| `roomkit.voice.backends` | `SIPVoiceBackend`, `PT_PCMU`, `PT_PCMA`, `PT_G722` | `sip` |
| `roomkit.voice.backends` | `RTPVoiceBackend` | `rtp` |
| `roomkit.video.backends` | `SIPVideoBackend`, `RTPVideoBackend` | `sip` or `rtp` |
| `roomkit.voice.realtime` | `SIPRealtimeTransport` | `sip` |
| `roomkit.voice.backends` | `WebTransportBackend` | `webtransport` |
| `roomkit.voice.backends.webtransport` | `WebTransportConnectRequest` | `webtransport` |
| `roomkit.voice.backends` | `TwilioWebSocketBackend` | None |
| `roomkit.voice.backends` | `BuzzHuddleBackend`, `BuzzHuddleWatcher` | `buzz` |
| `roomkit.sources` | `KIND_HUDDLE_STARTED`, `huddle_announcement_parser` | None |

Keep `VoiceBackend`, `VoiceSession`, channels and mocks in RoomKit. For a
combined call, create one video backend. It handles the audio on the same
connection. See [SIP](sip-backend.md) and [RTP](rtp-backend.md).

## Local microphone and speakers

Install the optional driver on the device host. Linux also needs the system
PortAudio runtime.

```bash
python -m pip install --upgrade "roomkit-providers[local-audio]>=0.16.0"
```

### Before

```python
from roomkit.voice.backends import LocalAudioBackend
from roomkit.voice.capture import LocalMicSource
```

### Now

```python
from roomkit_providers.local_audio import LocalAudioBackend, LocalMicSource

mic = LocalMicSource(sample_rate=16000, backlog_seconds=10)
backend = LocalAudioBackend(source=mic, output_sample_rate=24000)
```

Only the imports and installation change. Keep `aec=`, device selection,
latency and mute settings. If the application owns a [shared microphone](shared-mic-capture.md),
call `mic.start()` once and `mic.stop()` after the last session. Pass a
capture mark in `metadata={"capture_since": mark}` to replay speech captured
while the wake listener decided to open a session.

`roomkit.voice.LocalMicSource` also moves to the new package. The SDK still
exports the capture and backend interfaces, mocks and wake listener.
The old device imports emit a `FutureWarning` before removal.

## Audio pipeline

For ai|coustics, install `roomkit-providers[aicoustics]>=0.17.0`. The
provider now uses SDK 4. Remove an older model pin to use the default
`quail-vf-2.3-l-16khz` or choose a compatible SDK 4 model.

The SDK keeps `AudioPipelineConfig`, the stage interfaces, energy VAD,
simple gain control and the mocks. Move each external stage and its
configuration together. The old public imports issue a `FutureWarning`
on the development branch and will be removed in a future release.

Before, an application could import TEN-VAD directly from the SDK.

```python
from roomkit.voice.pipeline import SherpaOnnxVADConfig, SherpaOnnxVADProvider
```

Now install the pipeline extra. The model names and options are unchanged.
This example also enables the optional native gain controller. Omit
`agc=` to keep the previous input level.

```bash
python -m pip install "roomkit-providers[sherpa-pipeline]>=0.15.0"
python -m roomkit_providers.local_models download ten-vad
```

```python
from roomkit.voice.pipeline import AudioPipelineConfig
from roomkit_providers.pipeline.agc import WebRTCAGCProvider
from roomkit_providers.pipeline.vad import SherpaOnnxVADConfig, SherpaOnnxVADProvider

pipeline = AudioPipelineConfig(
    agc=WebRTCAGCProvider(),
    vad=SherpaOnnxVADProvider(SherpaOnnxVADConfig.from_local_model("ten-vad")),
)
```

| Stage | Import from | Optional dependency |
| --- | --- | --- |
| `WebRTCAGCProvider` | `roomkit_providers.pipeline.agc` | Included in the wheel |
| `WebRTCAECProvider` | `roomkit_providers.pipeline.aec` | `webrtc-aec` |
| `SpeexAECProvider` | `roomkit_providers.pipeline.aec` | System `libspeexdsp` |
| `WebRTCNoiseSuppressorProvider` | `roomkit_providers.pipeline.denoiser` | `webrtc-aec` |
| `RNNoiseDenoiserProvider` | `roomkit_providers.pipeline.denoiser` | System `librnnoise` or `rnnoise` |
| `AICousticsDenoiserProvider` | `roomkit_providers.pipeline.denoiser` | `aicoustics` |
| `SherpaOnnxDenoiserProvider` | `roomkit_providers.pipeline.denoiser` | `sherpa-pipeline` |
| `SherpaOnnxVADProvider` | `roomkit_providers.pipeline.vad` | `sherpa-pipeline` |
| `SherpaOnnxDiarizationProvider` | `roomkit_providers.pipeline.diarization` | `sherpa-pipeline` |
| `SherpaOnnxWakeWordDetector` | `roomkit_providers.pipeline.wake` | `sherpa-pipeline` |
| `SmartTurnDetector` | `roomkit_providers.pipeline.turn` | `smart-turn` |

The `sherpa-onnx` extra for STT and TTS installs the native runtime alone.
The `sherpa-pipeline` extra also includes the Python API for VAD, denoising,
speaker identification and wake phrases.

### Speaker identification and wake phrases

With providers 0.15.0, change the imports for both the configuration and
the implementation. Keep the existing model files and enrollment calls.

| Previous import from | New import from | Names |
| --- | --- | --- |
| `roomkit.voice.pipeline.diarization` | `roomkit_providers.pipeline.diarization` | `SherpaOnnxDiarizationConfig`, `SherpaOnnxDiarizationProvider` |
| `roomkit.voice` or `roomkit.voice.wake` | `roomkit_providers.pipeline.wake` | `SherpaOnnxWakeWordConfig`, `SherpaOnnxWakeWordDetector` |

Keep importing `WakeWordListener` from `roomkit.voice` and use `LocalMicSource` from `roomkit_providers.local_audio`.
The SDK still manages microphone capture and replay. See the
[wake phrase example](shared-mic-capture.md#waiting-for-a-wake-phrase)
and [speaker enrollment](audio-pipeline-stages.md#stage-speaker-diarization).

## Local speech synthesis

Install the corresponding extra with `roomkit-providers>=0.13.0`. Import
providers and settings directly. The old imports warn on use.

| Previous import from `roomkit.voice.tts` | New import | Runtime extra |
| --- | --- | --- |
| `PocketTTSConfig`, `PocketTTSProvider` | `roomkit_providers.tts.pocket` | `pocket-tts` |
| `SherpaOnnxTTSConfig`, `SherpaOnnxTTSProvider` | `roomkit_providers.tts.sherpa_onnx` | `sherpa-onnx` |
| `NeuTTSConfig`, `NeuTTSProvider` | `roomkit_providers.tts.neutts` | `neutts` |
| `Qwen3TTSConfig`, `Qwen3TTSProvider` | `roomkit_providers.tts.qwen3` | `qwen-tts` |
| `Qwen3VoiceCloneConfig` | `VoiceCloneConfig` from `roomkit_providers.tts.qwen3` | `qwen-tts` |
| `VuiTTSConfig`, `VuiTTSProvider`, `VuiVoice`, `VUI_TAGS` | `roomkit_providers.tts.vui` | `vui` |

For [Pocket](pocket-tts.md) switch to a prepared Sherpa CPU export.
Set `directory=` to the folder holding `pocket.json` and `voice=` to
a name in its voice table. Remove `language`, `quantize`, `device` and
`voices`. [Sherpa](sherpa-onnx.md) retains model paths and named speakers.

[Prepare NeuTTS Mini](neutts.md) before replacing Nano or Air. Remove the
old backbone, codec, device and pre-buffer settings. Use a local Mini
voice directory in place of `NeuTTSVoiceConfig`. Qwen3 and Vui retain
their optional Python engines and voice settings. Vui needs Python 3.12.

Install the `neutts` and `qwen-tts` extras in separate environments.
NeuTTS Mini requires `huggingface-hub>=1`. The version of Transformers
pinned by Qwen3-TTS requires `huggingface-hub<1`. When switching between
examples, select just one of these extras per `uv run` command.

## Remote speech synthesis

Install `roomkit-providers>=0.13.0`. The configuration and provider names
stay the same. Replace imports from `roomkit.voice.tts` with the matching
module and pass settings by name.

| Service | Python module |
| --- | --- |
| Azure Speech | `roomkit_providers.tts.azure_speech` |
| ElevenLabs | `roomkit_providers.tts.elevenlabs` |
| Fish Audio | `roomkit_providers.tts.fish_audio` |
| Fluxions | `roomkit_providers.tts.fluxions` |
| Gemini | `roomkit_providers.tts.gemini` |
| Gemini voice management and consent statements | `roomkit_providers.tts.gemini_library` |
| Gradium | `roomkit_providers.tts.gradium` |
| Grok | `roomkit_providers.tts.grok` |
| Rime | `roomkit_providers.tts.rime` |
| Voxtral | `roomkit_providers.tts.voxtral` |

For Gemini voice replication supply separate sample and consent recordings
as 24 kHz, 16-bit mono WAVs. A rejected consent raises
`roomkit.voice.VoiceConsentError`. Handle it separately from transient
service failures, even when the service reports HTTP 500.

```python
import os

from roomkit.providers.ai import ProviderError
from roomkit_providers.tts.voxtral import VoxtralTTSConfig, VoxtralTTSProvider

tts = VoxtralTTSProvider(VoxtralTTSConfig(api_key=os.environ["MISTRAL_API_KEY"]))

async def play(text, output):
    try:
        async for chunk in tts.synthesize_stream(text):
            await output(chunk)
    except ProviderError as exc:
        print(exc.provider, exc.status_code, exc.retryable)
        raise
```

The status is `None` if there was no HTTP response. A 429 or a server error
can be retried. Check how much audio has already played before retrying.

Legacy imports warn. Replace `RimeTTSError`, `AzureSpeechTTSError`, `VoxtralTTSError` and
Fluxions HTTP client exceptions with `ProviderError`. Use `provider` to
distinguish services. Vendor-specific exception fields such as Voxtral
`code` and `error_type` are no longer part of the synthesis contract.

## Phonon speech synthesis

Install `roomkit-providers>=0.12.0`. The SDK's `phonon` extra installs the
native runtime. Both old imports warn and will be removed.

```python
# Before
from roomkit.voice.tts import PhononTTSConfig, PhononTTSProvider

# Now
from roomkit_providers.tts.phonon import PhononTTSConfig, PhononTTSProvider

tts = PhononTTSProvider(PhononTTSConfig(model="phonon-40m-fr", language="fr"))
```

- Use named arguments and `model_dump()` instead of `dataclasses.asdict()`.
- [Prepare the model and any catalog voices](phonon.md#prepare-the-french-model)
  before starting. `warmup()` and `list_voices()` read local files. Pass a
  directory for a custom checkpoint and `catalog=` for a local voice index.
- Remove `ptts.set_num_threads()` and `PHONON_THREADS`. The wheel owns the
  runtime. Catch `roomkit.providers.ai.ProviderError` on load failures.

## Gemini speech recognition

Install `roomkit-providers>=0.12.0`. The old STT imports now issue a
`FutureWarning`. The native clients do not require `google-genai`.
Keep the SDK's Gemini extra if your application also uses Gemini synthesis.

Before the migration, both clients came from the SDK.

```python
from roomkit.voice.stt import GeminiSTTConfig, GeminiSTTProvider
from roomkit.voice.stt import GeminiTranscribeConfig, GeminiTranscribeProvider
```

After upgrading, pass the key and all settings by name.

```python
import os
from roomkit_providers.stt import STTError
from roomkit_providers.stt.gemini import (
    GeminiSTTConfig, GeminiSTTProvider,
    GeminiTranscribeConfig, GeminiTranscribeProvider,
)

key = os.environ["GEMINI_API_KEY"]
live = GeminiTranscribeProvider(GeminiTranscribeConfig(api_key=key))
batch = GeminiSTTProvider(GeminiSTTConfig(api_key=key))
```

- For captions, stream mono PCM16 to `live.transcribe_stream(chunks)`.
  The default is `gemini-3.5-transcribe-live`. To try the newer model set
  `model="gemini-transcribe-live-1"`.
- For files, call `await batch.transcribe_recording(path)`. Local paths
  must come from the application. `AudioContent.url` accepts inline data or
  an existing Gemini Files URI. Above the 15 MiB inline limit the client
  streams a temporary upload and requests deletion after the call.
- The recording default is `gemini-3.8-flash`. Set `model="gemini-transcribe-1"`
  for word timing. Import `GeminiTranscript`, `GeminiTranscriptSegment` and
  `GeminiTranscriptWord` from the same provider module.
- Catch `STTError` for service failures. Inspect `status_code` and `retryable`.
  Close both clients with `await client.close()` when finished.

## Microsoft Azure MAI STT

Install `roomkit-providers>=0.12.0`. The legacy imports through
`roomkit.voice.stt`, `roomkit.voice.stt.azure_mai` and
`roomkit.voice.stt.azure_mai_protocol` emit a `FutureWarning` and will
be removed in a future release. Azure Speech synthesis stays in the SDK.

**Before**

```python
from roomkit.voice.stt import AzureMAISTTConfig, AzureMAISTTProvider, AzureMAISTTError

stt = AzureMAISTTProvider(AzureMAISTTConfig(endpoint, key, language="fr"))
```

**Now**

```python
from roomkit_providers.stt import STTError
from roomkit_providers.stt.azure_mai import AzureMAISTTConfig, AzureMAISTTProvider

stt = AzureMAISTTProvider(
    AzureMAISTTConfig(endpoint=endpoint, api_key=key, language="fr")
)
```

Pass options by name and catch `STTError` for service failures.
Use `AzureMAISTTConfig.supported_languages()` for language hints.
Keep your local VAD. If the microphone fails after sending audio, the
stream can yield a final transcript before raising the original input
exception. Store each final as it arrives and let the iterator finish.

## Rime STT

Install `roomkit-providers>=0.12.0`. Both `roomkit.voice.stt` and
`roomkit.voice.stt.rime` issue a `FutureWarning` for the old Rime STT names.
These aliases will be removed. The TTS and Prism imports stay in the SDK.

Before

```python
from roomkit.voice.stt import RimeSTTConfig, RimeSTTProvider, RimeSTTError

stt = RimeSTTProvider(RimeSTTConfig(key, language="en"))
```

After

```python
from roomkit_providers.stt import STTError
from roomkit_providers.stt.rime import RimeSTTConfig, RimeSTTProvider

stt = RimeSTTProvider(RimeSTTConfig(api_key=key, language="en"))
```

Pass settings by keyword. Catch `STTError` for service failures and replace
`exc.kind` with `exc.error_type`. The optional `exc.request_id` remains available.
English is still the default. Use `language="auto"` for detection, or select
one of [13 languages](rime.md#transcription). Keep local VAD enabled. If
microphone input fails, the original exception propagates immediately and
the incomplete turn is discarded.

## Voxtral STT

Install `roomkit-providers>=0.12.0`. Imports from `roomkit.voice.stt` and
its Voxtral modules issue a `FutureWarning` and will be removed.

Before

```python
from roomkit.voice.stt import VoxtralSTTConfig, VoxtralSTTProvider, VoxtralSTTError

stt = VoxtralSTTProvider(VoxtralSTTConfig(key, language="fr"))
```

After

```python
from roomkit_providers.stt import STTError
from roomkit_providers.stt.voxtral import VoxtralSTTConfig, VoxtralSTTProvider

stt = VoxtralSTTProvider(VoxtralSTTConfig(api_key=key, language="fr"))
```

- Use keyword arguments for the configuration and for `VoxtralTurnDetection`.
  Catch `STTError` for service failures. Microphone errors propagate after
  delivery of any final transcript.
- Files and live input default to Mini 3.1. To stay on 3.0, pass
  `model="voxtral-mini-transcribe-3-0"` and
  `realtime_model="voxtral-mini-transcribe-realtime-3-0"`.
- [Speaker references](voxtral.md#speaker-labels) now go to Mistral for
  files as well as live audio. Leave them out to use anonymous labels.
- Speech synthesis stays under `roomkit.voice.tts`.

## Qwen3-ASR

Upgrade the Python SDK and install `roomkit-providers[sherpa-onnx]>=0.12.0`.
The SDK catalog must list `qwen3-asr-0.6b-int8`. The `roomkit[qwen-asr]`
extra now installs the Sherpa runtime. Download the ONNX export with
`python -m roomkit_providers.local_models download qwen3-asr-0.6b-int8`. The old
Transformers checkpoint cannot be loaded by Sherpa.

### Before

```python
from roomkit.voice.stt import Qwen3ASRConfig, Qwen3ASRProvider

stt = Qwen3ASRProvider(Qwen3ASRConfig(model_id="Qwen/Qwen3-ASR-0.6B", language="fr"))
```

### Now

```python
from roomkit_providers.stt.sherpa_onnx import SherpaOnnxSTTConfig, SherpaOnnxSTTProvider

config = SherpaOnnxSTTConfig.from_local_model("qwen3-asr-0.6b-int8", language="fr")
stt = SherpaOnnxSTTProvider(config)
```

The old imports warn and refer to the generic Sherpa classes. Select the
model explicitly with `from_local_model`. A bare Sherpa config defaults to a
transducer. For manual paths use `mode="qwen3_asr"`, `conv_frontend`,
`encoder`, `decoder`, the `tokenizer` directory and `language=""` for detection.

Remove `backend`, `device_map`, `dtype` and vLLM streaming settings. Use
`provider="cpu"` or `provider="cuda"` and set `num_threads` for CPU inference.
The local recognizer transcribes completed utterances. It uses Sherpa's
limit of 128 new tokens per decode. Remove `max_new_tokens` and split long
recordings into shorter passages to avoid truncation.

The `voice.stt.voice_qwen3_asr` example uses TEN-VAD and `stt_mode="batch"`.
Keep `ASR_LANGUAGE` if needed and replace the old model and backend variables
with `ONNX_PROVIDER` and `ASR_NUM_THREADS`. The chat endpoint and Phonon voice
are configured separately.

## Sherpa-ONNX speech recognition

Install the native provider and its optional CPU runtime.

```bash
python -m pip install --upgrade "roomkit-providers[sherpa-onnx]>=0.11.0"
python -m roomkit_providers.local_models download zipformer-en-2023-06-26
```

### Before

```python
from roomkit.voice.stt import SherpaOnnxSTTConfig, SherpaOnnxSTTProvider

stt = SherpaOnnxSTTProvider(SherpaOnnxSTTConfig.from_local_model("zipformer-en-2023-06-26"))
```

### Now

```python
from roomkit_providers.stt.sherpa_onnx import SherpaOnnxSTTConfig, SherpaOnnxSTTProvider

config = SherpaOnnxSTTConfig.from_local_model("zipformer-en-2023-06-26", num_threads=2)
stt = SherpaOnnxSTTProvider(config)
```

The two original imports, `roomkit.voice.stt` and
`roomkit.voice.stt.sherpa_onnx`, warn and will be removed. Import the
config and provider together. Pass options by keyword. Use
`config.model_dump()` in place of `dataclasses.asdict(config)`.
For an existing config, replace `dataclasses.replace(config, language="fr")`
with `config.model_copy(update={"language": "fr"})` for trusted values.
Pass overrides to `from_local_model` to validate them at construction.
Manual model files and the existing local model cache still work.

The Rust provider runs in the Python process. It loads the graphs on
`await stt.warmup()` or first use. Pass mono PCM16. Use
`transcribe_stream` for online transducers and `transcribe` for complete
passages, including Parakeet TDT, Whisper, Moonshine v2 and Qwen3-ASR.
Close the recognizer with `await stt.close()`.

Use the same 2.0.4 runtime for other Sherpa stages in the process. For a
GPU installation, follow the [CUDA instructions](sherpa-onnx.md#gpu-acceleration-cuda)
in a separate environment.

### Local speech output with Sherpa STT

Sherpa 2 [removed the built-in eSpeak frontend](https://github.com/k2-fsa/sherpa-onnx/pull/4055).
The older Amy and Siwis Piper exports can return empty audio. If you
still need them, keep a separate TTS environment with `sherpa-onnx==1.13.8`
and the matching core. Keep the 2.0.4 recognizer in its own environment.

The local vLLM, Smart Turn, SIP and Parakeet examples use the independent
Gradium Phonon provider for English synthesis. Cache the checkpoint once.

```bash
uvx --from huggingface-hub hf download gradium/phonon-31m-en config.json tokenizer.json model.q8.gguf default-voice.safetensors
```

```python
from roomkit_providers.tts.phonon import PhononTTSConfig, PhononTTSProvider

tts = PhononTTSProvider(PhononTTSConfig(model="phonon-31m-en", language="en"))
```

Use 24 kHz for local playback. For French, cache the corresponding
`gradium/phonon-40m-fr` files and set `TTS_MODEL=phonon-40m-fr`.
If your local voice catalog includes Coralie, add `TTS_VOICE=Coralie`.
Choose a French recognition model and prompt in the application as well.

For an alternative English voice with
Sherpa, download `kokoro-int8-multi-lang-v1_0` using the RoomKit catalog
and set `TTS_MODEL=kokoro-int8-multi-lang-v1_0`. The included English
lexicon supports the example prompts.

## ElevenLabs and Gradium speech synthesis

Both adapters run in Rust. Keep the class names, use keyword arguments and
pass secrets with `api_key=`. Handle remote failures with
`roomkit.providers.ai.ProviderError`. Read `status_code` when a response
includes one and check `retryable` before retrying.

```python
# Before
from roomkit.voice.tts import ElevenLabsConfig, ElevenLabsTTSProvider
from roomkit.voice.tts import GradiumTTSConfig, GradiumTTSProvider

# After
from roomkit_providers.tts.elevenlabs import ElevenLabsConfig, ElevenLabsTTSProvider
from roomkit_providers.tts.gradium import GradiumTTSConfig, GradiumTTSProvider
```

Keep `use_context=True` for ElevenLabs request stitching. Call
`release_context(context_id)` when managing a conversation outside a channel.
For Gradium, [scripted dialogues](gradium-dialogue.md) keep the full cast,
timed words and separate audio streams. Use PCM for live playback.

## Gradium speech recognition

Install `roomkit-providers>=0.10.0` for recognition. Use 0.13.0 or later
if the same application also uses Gradium synthesis. The speech recognizer
runs inside the Python process and streams audio to Gradium's cloud service.

Replace the former import and positional key.

```python
# Before
import os

from roomkit.voice.stt import GradiumSTTConfig, GradiumSTTProvider

stt = GradiumSTTProvider(GradiumSTTConfig(os.environ["GRADIUM_API_KEY"]))
```

```python
# After
import os

from roomkit_providers.stt.gradium import GradiumSTTConfig, GradiumSTTProvider

stt = GradiumSTTProvider(GradiumSTTConfig(api_key=os.environ["GRADIUM_API_KEY"]))
```

Both `roomkit.voice.stt` and `roomkit.voice.stt.gradium` warn and return
the new classes. Changing only the import leaves positional arguments
incompatible. Use keyword arguments for every setting.

| Setting | Previous Python client | Native client |
| --- | --- | --- |
| Input | Resampled to 24 kHz | Mono PCM16 at the input rate |
| Audio before connection | 300 ms | First nonempty block |
| Silence added before speech | 560 ms by default | None |
| Inactivity threshold and consecutive predictions | 0.9 and 10 | 0.5 and 3 |
| `timeout_s` | 3 seconds | 10 seconds |

To keep the older buffering and detection thresholds, set
`connect_buffer_ms=300`, `vad_threshold=0.9` and `vad_steps=10`. Set
`timeout_s=3` for a shorter response deadline. These settings do not
add silence. The client can keep a single connection across turns.
Wait for `result.is_final` to commit each transcript and call
`await stt.close()` when finished.

Decode recordings to mono PCM16 before sending them. Invalid input raises
`ValueError`. For service errors, catch `roomkit_providers.stt.STTError`
and check `status_code` and `retryable`. See the
[Gradium settings](stt-tts-providers.md#gradium-cloud-api) for sample rates,
language overrides and turn confirmation.

## Deepgram speech recognition

Install `roomkit-providers>=0.9.0` for Nova and Flux. RoomKit's
`deepgram` extra installs the native client on the development branch.
The Rust client runs in the Python process and sends audio to Deepgram.
For speech-to-speech calls, see [hosted agents](#hosted-agents-since-022).

### Previous Deepgram imports

```python
import os

from roomkit.voice.stt import DeepgramConfig, DeepgramSTTProvider

config = DeepgramConfig(os.environ["DEEPGRAM_API_KEY"], model="nova-3", endpointing=100)
stt = DeepgramSTTProvider(config)
```

### Native Deepgram imports

```python
import os

from roomkit_providers.stt.deepgram import DeepgramSTTConfig, DeepgramSTTProvider

config = DeepgramSTTConfig(
    api_key=os.environ["DEEPGRAM_API_KEY"],
    model="nova-3",
    endpointing=100,
)
stt = DeepgramSTTProvider(config)
```

The SDK names in `roomkit.voice.stt` and `roomkit.voice.stt.deepgram`
emit a `FutureWarning` and resolve to the native classes. Change both
imports and pass every setting by name. The configuration masks the key
and rejects unknown options. Earlier wheels can silently drop Nova options.

- Nova defaults to `nova-2`, English and 300 ms of silence. Use
  `endpointing=False` to disable silence endpointing. For speaker segments,
  set `diarize_model="latest"` and keep the live stream in continuous mode.
  Use `diarize=True` alone for word labels.
- For recordings, pass PCM16 or an HTTP or HTTPS `AudioContent` URL.
  Deepgram fetches that URL directly. Flux uses a live mono stream only.
- Catch `roomkit_providers.stt.STTError` for service failures and check
  `status_code` and `retryable`. Close the provider with `await stt.close()`
  in a `finally` block. Keep `VoiceChannel`, the audio pipeline and mocks in
  `roomkit`.

See [Deepgram speech recognition](stt-tts-providers.md#deepgram-cloud-api)
for model, language and turn settings.

## Meta speech recognition

RoomKit Providers 0.8.0 runs the Rust client inside Python. It sends audio to
Meta for transcription. Keep `VoiceChannel`, audio frames, VAD and mocks in
`roomkit`. The SDK's `meta-stt` extra installs the native package.

### Previous SDK imports

```python
import os

from roomkit.voice.stt import MetaSTTConfig, MetaSTTError, MetaSTTProvider

config = MetaSTTConfig(os.environ["META_API_KEY"], timeout_s=12.5)
stt = MetaSTTProvider(config)
```

### Native imports

```python
import os

from roomkit_providers.stt import STTError
from roomkit_providers.stt.meta import MetaSttConfig, MetaSttProvider

config = MetaSttConfig(api_key=os.environ["META_API_KEY"], timeout_s=13)
stt = MetaSttProvider(config)
```

The old imports from `roomkit.voice.stt`, `roomkit.voice.stt.meta` and
`roomkit.voice.stt.meta_protocol` emit a `FutureWarning` and resolve to the
native classes. Update the constructor even if you keep an old import for now.

- Pass `api_key=` by name. The configuration stores the key as a masked secret.
- Choose positive whole seconds for `timeout_s` and `handshake_timeout_s`.
  The example rounds 12.5 up to 13 so the request keeps its original time allowance.
- Use `MetaSttConfig.supported_languages()` for the accepted language names.
- Replace `except MetaSTTError` with `except STTError`. Check
  `exc.provider == "MetaSTT"` for Meta-specific handling. Use `status_code`,
  `code`, `error_type` and `retryable` instead of matching the service message.
  For example, a 503 is retryable and a 401 requires a credential check.
- Use `ENDPOINTING` or `DIARIZATION` for continuous audio and `PUSH_TO_TALK`
  when the pipeline's VAD decides where each utterance ends. A final result
  can report `is_speech_end`. A microphone error can follow the last final
  transcript. Close the provider with `await stt.close()` in a `finally` block.
- For a finished clip, use `await stt.transcribe(audio)` with PCM or a WAV
  data URI. The client rejects remote audio URLs.

See [Meta streaming and batch recognition](stt-tts-providers.md#meta-muse-voice-transcribe-cloud-api-streaming-batch)
for the mode settings and audio limits.

## Storage, coordination and telemetry

With RoomKit Providers 0.7.0 the class names stay the same. Move these
imports and keep the interfaces, in-memory implementations, test doubles
and `SpanKind` in `roomkit`.

| Classes | Old module | New module |
| --- | --- | --- |
| `SQLiteStore`, `SQLiteSchemaError` | `roomkit` or `roomkit.store` | `roomkit_providers.store` |
| `PostgresStore`, `PostgresSchemaError`, `PostgresAdvisoryLockManager` | `roomkit.store` | `roomkit_providers.store` |
| `PostgresKnowledgeSource` | `roomkit.knowledge` | `roomkit_providers.knowledge` |
| `RedisTurnBackend` | `roomkit` or `roomkit.turns` | `roomkit_providers.turns` |
| `RedisDeliveryBackend` | `roomkit.delivery` | `roomkit_providers.delivery` |
| `RedisStatusBackend` | `roomkit.orchestration` | `roomkit_providers.orchestration` |
| `RedisRealtimeBackend` | `roomkit.realtime` | `roomkit_providers.realtime` |
| `OpenTelemetryProvider`, `PyroscopeProfiler` | `roomkit.telemetry` | `roomkit_providers.telemetry` |

**SQL prerequisites.** Both stores require `roomkit.store.written`. The
lock manager also needs `roomkit.track_host_room_lock`. RoomKit 0.126.0
predates these exports. To install the same SDK and native providers
tested in the examples, use a fresh environment and run

```bash
python -m pip install 'roomkit @ git+https://github.com/roomkit-live/roomkit.git@75378ee5041d8604ea6a3791f9d5b5c3c49efa58' 'roomkit-providers==0.10.0'
```

To check these prerequisites on an existing installation, run

```bash
python -c "from roomkit.store import written; from roomkit import track_host_room_lock"
```

**SQLite breaking change.** The Python driver has been removed. The previous
imports now load the native classes, so they also require
`roomkit-providers>=0.7.0`. [Check your file before upgrading](#upgrade-an-existing-sqlite-database).

**Connection ownership.** Pass a URL to Redis or PostgreSQL. PostgreSQL
also accepts the standard `PG*` environment settings. The providers open
and close their own connections. Keep the previous import while sharing a
Python `asyncpg` pool or `redis.asyncio` client. The new classes reject
a non-null `pool=` or `client=` so they cannot silently open a second pool.

The compatibility code for shared connections now ships in
`roomkit-providers>=0.30.0`. Install `roomkit[postgres]` or `roomkit[redis]`
alongside it. Continue using the old import until the application can give the
native provider its own connections. For example, with an existing asyncpg pool
or Redis client, keep the following code during the transition.

```python
from roomkit.store import PostgresStore
from roomkit.delivery import RedisDeliveryBackend

store = PostgresStore(pool=pool)
delivery = RedisDeliveryBackend(client=client)
```

Close the backends before closing the pool and client in the application.
For `RedisTurnBackend` also pass `url=` for the heartbeat and inbox.
When the application no longer needs to share, switch both the imports and
the constructor arguments. PostgreSQL uses the same table layout on both paths.

```python
from roomkit_providers.store import PostgresStore
from roomkit_providers.delivery import RedisDeliveryBackend

store = PostgresStore(dsn=postgres_dsn)
delivery = RedisDeliveryBackend(url=redis_url)
```

**Telemetry.** Install the extras you use with
`pip install 'roomkit-providers[opentelemetry,pyroscope]>=0.7.0'`.
The old SDK names resolve to the new classes. Keep existing tracer and
meter providers in the application. See [telemetry](telemetry.md) for a
profiling example with per-session tags.

## Upgrade an existing SQLite database

If you see `SQLiteSchemaError` with `older than supported version`, the
Python driver mentioned in the error is the one bundled with
`roomkit==0.126.0`. Changing the import on the new SDK still loads the
native driver. Use the isolated command below.

Stop all processes using the database and keep a backup. In the directory
containing your file, replace `roomkit.db` with its actual path. Check
the schema without creating or modifying the file.

```sh
python - roomkit.db <<'PYTHON'
import sqlite3
import sys
from contextlib import closing
from pathlib import Path

uri = Path(sys.argv[1]).resolve().as_uri() + "?mode=ro"
with closing(sqlite3.connect(uri, uri=True)) as db:
    print(db.execute("PRAGMA user_version").fetchone()[0])
PYTHON
```

| Schema | Action |
| --- | --- |
| 1–11 | Run the isolated upgrade below before switching drivers. |
| 12–13 | The native driver upgrades the file on first use. |
| 14 | Open the file directly with the native driver. |
| Above 14 | Use a newer driver that supports that schema. |

A new database needs no migration. For an existing file reporting 0,
verify that you selected a RoomKit database. Never set the version by
hand. That would skip changes to the tables and their contents.

For schemas 1 through 11, run the following command with Python 3.12+
and uv. It uses the last SDK with the bundled Python driver, reads the
original in read-only mode and refuses to overwrite an existing target.
The first store read triggers the migration on the copy.

```sh
uv run --no-project --isolated --with roomkit==0.126.0 python -I - roomkit.db upgraded.db <<'PY'
import asyncio
import sqlite3
import sys
from contextlib import closing
from pathlib import Path
from roomkit import SQLiteStore

source, target = map(Path, sys.argv[1:])
with closing(sqlite3.connect(source.resolve().as_uri() + "?mode=ro", uri=True)) as old:
    version = old.execute("PRAGMA user_version").fetchone()[0]
    if not 1 <= version <= 11:
        raise SystemExit(f"Expected a RoomKit schema from 1 to 11, found {version}")
    target.touch(exist_ok=False)
    with closing(sqlite3.connect(target)) as copy:
        old.backup(copy)

async def migrate():
    store = SQLiteStore(target)
    try:
        await store.get_room("migration-check")
    finally:
        await store.close()

asyncio.run(migrate())
with closing(sqlite3.connect(target)) as db:
    if db.execute("PRAGMA user_version").fetchone() != (14,):
        raise SystemExit("Unexpected schema version")
    if db.execute("PRAGMA integrity_check").fetchall() != [("ok",)]:
        raise SystemExit("SQLite integrity check failed")
print(f"Verified {target} at schema 14")
PY
```

Close any connections opened with Python's `sqlite3` before opening
the same file in the native driver. The two engines keep independent lock
state in the process. Mixing them on an open file can cause I/O errors.

After the integrity check passes, open `upgraded.db` with
`roomkit_providers.store.SQLiteStore` and verify a known room and its
history. Point the application at this copy only after those checks.
If the upgrade fails, retain the original and investigate the error before
retrying with a new target name. An error that asks you to open an old file
with the Python implementation refers to RoomKit 0.126.0.

## Chat

Before

```python
import os
from roomkit import AIChannel
from roomkit.providers.openai import OpenAIAIProvider, OpenAIConfig

config = OpenAIConfig(api_key=os.environ["OPENAI_API_KEY"], model="gpt-6.2-sol")
channel = AIChannel("assistant", provider=OpenAIAIProvider(config))
```

After

```python
import os
from roomkit import AIChannel
from roomkit_providers.llm.openai import OpenAI, OpenAIConfig

config = OpenAIConfig(api_key=os.environ["OPENAI_API_KEY"], model="gpt-6.2-sol")
channel = AIChannel("assistant", provider=OpenAI(config))
```

Set the API key and any supported gateway URL explicitly. A vendor SDK's environment
variables may have no effect on the native client. Check the
[chat client table](../api/providers-ai.md#native-chat-clients) for each vendor.
For vLLM, replace the factory call with `VLLM(config)`.

## Delivery and inbound webhooks

Before

```python
from roomkit.providers.twilio import TwilioConfig, TwilioWhatsAppProvider
from roomkit.providers.http import HTTPProviderConfig, WebhookHTTPProvider, parse_http_webhook
```

After

```python
from roomkit_providers.whatsapp.twilio import TwilioConfig, TwilioWhatsApp
from roomkit_providers.http.webhook import HTTPProviderConfig, WebhookHTTP, parse_http_webhook
```

- Pass `TwilioWhatsApp(config)` to `WhatsAppChannel`. The SMS and WhatsApp
  clients share `TwilioConfig`. Verify the webhook signature with the public URL
  Twilio called, then use `parse_twilio_whatsapp_webhook` for WhatsApp.
- For [HTTP webhooks](../api/providers-http.md), pass a trusted
  `httpx2.AsyncBaseTransport` to `WebhookHTTP(config, transport=transport)` if
  your application controls connections. The native package is required even with
  a custom transport. Redirects are disabled. Keep the transport dedicated to this
  client. Closing the provider closes it.
- For [WhatsApp Personal](../api/providers-whatsapp.md#moving-from-neonize),
  pair the device in a new private directory and pass a `WhatsAppDevice` instead
  of `db=`. Existing Neonize databases remain untouched. Move raw client callbacks
  to the source's typed operations. A Twilio account does not need this pairing.
- For [Buzz](../api/providers-buzz.md), use the relay and its paired provider.
  Replace access to `BuzzRelaySource.client` with public relay operations.
  Voice huddles still use BuzzKit.

## Classifiers and media

Pass RoomKit question and answer types to the classifier. Use an explicit
`model="gemini-decision-1"` to retain the SDK's Gemini default when replacing
it with the new client, which defaults to `gemini-decision-2`.

```python
from roomkit_providers.classifiers.openai import OpenAIClassifier

def classify_with(existing_client):
    return OpenAIClassifier(client=existing_client)
```

OpenAI, Gemini, Jev and System One support caller-owned Python SDK clients.
Install the corresponding vendor SDK for this mode. The adapter runs on the
application's event loop and leaves the client open. Ordinary calls without
`client=` use the native implementation.

For [image generation](../api/providers-image.md) and frame analysis, pass
JSON-compatible options. Handle service failures with the provider error types
documented for that API. Keep the RoomKit frame and result types.

## Import reference

Each row lists an old public import and the replacement. Names in each column
correspond in order. Import directly from the module on the right. Migrate any
deep implementation imports through the same public names.

| Previous import | Direct import |
| --- | --- |
| `from roomkit import CerebrasAIProvider, CerebrasConfig` | `from roomkit_providers.llm.cerebras import Cerebras, CerebrasConfig` |
| `from roomkit import GeminiClassifier` | `from roomkit_providers.classifiers.gemini import GeminiClassifier` |
| `from roomkit import JevClassifier` | `from roomkit_providers.classifiers.jev import JevClassifier` |
| `from roomkit import LlamaCppClassifier` | `from roomkit_providers.classifiers.llamacpp import LlamaCppClassifier` |
| `from roomkit import OpenAIClassifier` | `from roomkit_providers.classifiers.openai import OpenAIClassifier` |
| `from roomkit import SystemOneClassifier` | `from roomkit_providers.classifiers.system_one import SystemOneClassifier` |
| `from roomkit.classifiers import GeminiClassifier` | `from roomkit_providers.classifiers.gemini import GeminiClassifier` |
| `from roomkit.classifiers import JevClassifier` | `from roomkit_providers.classifiers.jev import JevClassifier` |
| `from roomkit.classifiers import LlamaCppClassifier` | `from roomkit_providers.classifiers.llamacpp import LlamaCppClassifier` |
| `from roomkit.classifiers import OpenAIClassifier` | `from roomkit_providers.classifiers.openai import OpenAIClassifier` |
| `from roomkit.classifiers import SystemOneClassifier` | `from roomkit_providers.classifiers.system_one import SystemOneClassifier` |
| `from roomkit.providers.anthropic import AnthropicAIProvider, AnthropicConfig` | `from roomkit_providers.llm.anthropic import Anthropic, AnthropicConfig` |
| `from roomkit.providers.azure import AzureAIConfig, AzureAIProvider` | `from roomkit_providers.llm.azure import AzureAIConfig, AzureAI` |
| `from roomkit.providers.azure import AzureImageConfig, AzureImageProvider` | `from roomkit_providers.image.azure import AzureImageConfig, AzureImage` |
| `from roomkit.providers.buzz import BuzzAgent, BuzzAgentStopCause` | `from roomkit_providers.buzz.agent import BuzzAgent, BuzzAgentStopCause` |
| `from roomkit.providers.buzz import BuzzConfig, BuzzProvider` | `from roomkit_providers.buzz.relay import BuzzConfig, Buzz` |
| `from roomkit.providers.cerebras import CerebrasAIProvider, CerebrasConfig` | `from roomkit_providers.llm.cerebras import Cerebras, CerebrasConfig` |
| `from roomkit.providers.deepseek import DeepSeekAIProvider, DeepSeekConfig` | `from roomkit_providers.llm.deepseek import DeepSeek, DeepSeekConfig` |
| `from roomkit.providers.discord import DiscordBotProvider, DiscordConfig` | `from roomkit_providers.discord.bot import DiscordBot, DiscordConfig` |
| `from roomkit.providers.elasticemail import ElasticEmailConfig, ElasticEmailProvider` | `from roomkit_providers.email.elasticemail import ElasticEmailConfig, ElasticEmail` |
| `from roomkit.providers.gemini import GeminiAIProvider, GeminiConfig` | `from roomkit_providers.llm.gemini import Gemini, GeminiConfig` |
| `from roomkit.providers.gemini import GeminiImageConfig, GeminiImageProvider` | `from roomkit_providers.image.gemini import GeminiImageConfig, GeminiImage` |
| `from roomkit.providers.gemini import GeminiVertexConfig, GeminiVertexProvider` | `from roomkit_providers.llm.vertex import GeminiVertexConfig, GeminiVertex` |
| `from roomkit.providers.http import HTTPProviderConfig, WebhookHTTPProvider` | `from roomkit_providers.http.webhook import HTTPProviderConfig, WebhookHTTP` |
| `from roomkit.providers.http import parse_http_webhook` | `from roomkit_providers.http.webhook import parse_http_webhook` |
| `from roomkit.providers.kimi import KimiAIProvider, KimiConfig` | `from roomkit_providers.llm.kimi import Kimi, KimiConfig` |
| `from roomkit.providers.litellm import LiteLLMAIProvider, LiteLLMConfig` | `from roomkit_providers.llm.litellm import LiteLLM, LiteLLMConfig` |
| `from roomkit.providers.llamacpp import LlamaCppAIProvider, LlamaCppConfig` | `from roomkit_providers.llm.llamacpp import LlamaCpp, LlamaCppConfig` |
| `from roomkit.providers.messenger import FacebookMessengerProvider, MessengerConfig` | `from roomkit_providers.messenger.facebook import FacebookMessenger, MessengerConfig` |
| `from roomkit.providers.messenger import parse_messenger_webhook` | `from roomkit_providers.messenger.facebook import parse_messenger_webhook` |
| `from roomkit.providers.meta import MetaAIProvider, MetaConfig` | `from roomkit_providers.llm.meta import Meta, MetaConfig` |
| `from roomkit.providers.meta import MetaImageConfig, MetaImageProvider` | `from roomkit_providers.image.meta import MetaImageConfig, MetaImage` |
| `from roomkit.providers.minimax import MiniMaxAIProvider, MiniMaxConfig` | `from roomkit_providers.llm.minimax import MiniMax, MiniMaxConfig` |
| `from roomkit.providers.mistral import MistralAIProvider, MistralConfig` | `from roomkit_providers.llm.mistral import Mistral, MistralConfig` |
| `from roomkit.providers.ollama import OllamaAIProvider, OllamaConfig` | `from roomkit_providers.llm.ollama import Ollama, OllamaConfig` |
| `from roomkit.providers.openai import OpenAIAIProvider, OpenAIConfig` | `from roomkit_providers.llm.openai import OpenAI, OpenAIConfig` |
| `from roomkit.providers.openai import OpenAIImageConfig, OpenAIImageProvider` | `from roomkit_providers.image.openai import OpenAIImageConfig, OpenAIImage` |
| `from roomkit.providers.openrouter import OpenRouterAIProvider, OpenRouterConfig` | `from roomkit_providers.llm.openrouter import OpenRouter, OpenRouterConfig` |
| `from roomkit.providers.openrouter import OpenRouterImageConfig, OpenRouterImageProvider` | `from roomkit_providers.image.openrouter import OpenRouterImageConfig, OpenRouterImage` |
| `from roomkit.providers.polargrid import PolarGridAIProvider, PolarGridConfig` | `from roomkit_providers.llm.polargrid import PolarGrid, PolarGridConfig` |
| `from roomkit.providers.qwen import QwenAIProvider, QwenConfig` | `from roomkit_providers.llm.qwen import Qwen, QwenConfig` |
| `from roomkit.providers.sendgrid import SendGridConfig, SendGridProvider` | `from roomkit_providers.email.sendgrid import SendGridConfig, SendGrid` |
| `from roomkit.providers.sinch import SinchConfig, SinchSMSProvider` | `from roomkit_providers.sms.sinch import SinchConfig, SinchSMS` |
| `from roomkit.providers.sinch import parse_sinch_webhook` | `from roomkit_providers.sms.sinch import parse_sinch_webhook` |
| `from roomkit.providers.sms import extract_sms_meta` | `from roomkit_providers.sms import extract_sms_meta` |
| `from roomkit.providers.teams import BotFrameworkTeamsProvider, TeamsConfig` | `from roomkit_providers.teams.botframework import BotFrameworkTeams, TeamsConfig` |
| `from roomkit.providers.teams import is_bot_added, parse_teams_activity` | `from roomkit_providers.teams.botframework import is_bot_added, parse_teams_activity` |
| `from roomkit.providers.teams import parse_teams_reactions, parse_teams_webhook` | `from roomkit_providers.teams.botframework import parse_teams_reactions, parse_teams_webhook` |
| `from roomkit.providers.telegram import TelegramBotAPI, TelegramBotProvider` | `from roomkit_providers.telegram.botapi import TelegramBotAPI, TelegramBot` |
| `from roomkit.providers.telegram import TelegramConfig, entity_text` | `from roomkit_providers.telegram.botapi import TelegramConfig, entity_text` |
| `from roomkit.providers.telegram import mentions_bot, parse_telegram_callback` | `from roomkit_providers.telegram.botapi import mentions_bot, parse_telegram_callback` |
| `from roomkit.providers.telegram import parse_telegram_message, parse_telegram_update` | `from roomkit_providers.telegram.botapi import parse_telegram_message, parse_telegram_update` |
| `from roomkit.providers.telegram import parse_telegram_webhook` | `from roomkit_providers.telegram.botapi import parse_telegram_webhook` |
| `from roomkit.providers.telegram import TelegramCallback, TelegramMessageParts` | `from roomkit_providers.telegram import TelegramCallback, TelegramMessageParts` |
| `from roomkit.providers.telegram import TelegramUpdate` | `from roomkit_providers.telegram import TelegramUpdate` |
| `from roomkit.providers.telnyx import TelnyxConfig, TelnyxSMSProvider` | `from roomkit_providers.sms.telnyx import TelnyxConfig, TelnyxSMS` |
| `from roomkit.providers.telnyx import parse_telnyx_webhook` | `from roomkit_providers.sms.telnyx import parse_telnyx_webhook` |
| `from roomkit.providers.telnyx import TelnyxRCSConfig, TelnyxRCSProvider` | `from roomkit_providers.rcs.telnyx import TelnyxRCSConfig, TelnyxRCS` |
| `from roomkit.providers.telnyx import parse_telnyx_rcs_webhook` | `from roomkit_providers.rcs.telnyx import parse_telnyx_rcs_webhook` |
| `from roomkit.providers.twilio import TwilioConfig, TwilioSMSProvider` | `from roomkit_providers.sms.twilio import TwilioConfig, TwilioSMS` |
| `from roomkit.providers.twilio import parse_twilio_webhook` | `from roomkit_providers.sms.twilio import parse_twilio_webhook` |
| `from roomkit.providers.twilio import TwilioRCSConfig, TwilioRCSProvider` | `from roomkit_providers.rcs.twilio import TwilioRCSConfig, TwilioRCS` |
| `from roomkit.providers.twilio import parse_twilio_rcs_webhook` | `from roomkit_providers.rcs.twilio import parse_twilio_rcs_webhook` |
| `from roomkit.providers.twilio import TwilioWhatsAppProvider, parse_twilio_whatsapp_webhook` | `from roomkit_providers.whatsapp.twilio import TwilioWhatsApp, parse_twilio_whatsapp_webhook` |
| `from roomkit.providers.vllm import VLLMConfig, create_vllm_provider` | `from roomkit_providers.llm.vllm import VLLMConfig, VLLM` |
| `from roomkit.providers.voicemeup import VoiceMeUpConfig, VoiceMeUpSMSProvider` | `from roomkit_providers.sms.voicemeup import VoiceMeUpConfig, VoiceMeUpSMS` |
| `from roomkit.providers.whatsapp import WhatsAppPersonalProvider` | `from roomkit_providers.whatsapp.personal import WhatsAppPersonalProvider` |
| `from roomkit.providers.xai import XAIAIProvider, XAIConfig` | `from roomkit_providers.llm.xai import XAI, XAIConfig` |
| `from roomkit.providers.xai import XAIImageConfig, XAIImageProvider` | `from roomkit_providers.image.xai import XAIImageConfig, XAIImage` |
| `from roomkit.sources import BuzzRelaySource, parse_buzz_event` | `from roomkit_providers.buzz.relay import BuzzRelay, parse_buzz_event` |
| `from roomkit.sources import DiscordGatewaySource, parse_discord_message` | `from roomkit_providers.discord.bot import DiscordGateway, parse_discord_message` |
| `from roomkit.sources import WhatsAppPersonalSourceProvider` | `from roomkit_providers.whatsapp.personal import WhatsAppPersonalSourceProvider` |
| `from roomkit.video import GeminiVisionConfig, GeminiVisionProvider` | `from roomkit_providers.vision.gemini import GeminiVisionConfig, GeminiVision` |
| `from roomkit.video import OpenAIVisionConfig, OpenAIVisionProvider` | `from roomkit_providers.vision.openai import OpenAIVisionConfig, OpenAIVision` |
| `from roomkit.video.vision import GeminiVisionConfig, GeminiVisionProvider` | `from roomkit_providers.vision.gemini import GeminiVisionConfig, GeminiVision` |
| `from roomkit.video.vision import OpenAIVisionConfig, OpenAIVisionProvider` | `from roomkit_providers.vision.openai import OpenAIVisionConfig, OpenAIVision` |
| `from roomkit.voice.stt import DeepgramConfig, DeepgramSTTProvider` | `from roomkit_providers.stt.deepgram import DeepgramSTTConfig, DeepgramSTTProvider` |
| `from roomkit.voice.stt import MetaSTTConfig, MetaSTTProvider` | `from roomkit_providers.stt.meta import MetaSttConfig, MetaSttProvider` |
| `from roomkit.voice.stt import MetaSTTError` | `from roomkit_providers.stt import STTError` |

## Check an application

Run the test suite with the migration warnings treated as errors to find imports
on executed paths. Check startup, an inbound event, a reply, cancellations and
shutdown with the real application settings or a local test transport.

```bash
python -m pytest -W "error::FutureWarning"
```

A warning identifies the old name and the replacement import. Abstractions such
as `AIProvider`, `STTProvider`, `WhatsAppProvider` and `Classifier` remain in RoomKit. Keep
`MockHTTPProvider`, `MockSTTProvider`, `MockWhatsAppProvider` and other test doubles there too.
