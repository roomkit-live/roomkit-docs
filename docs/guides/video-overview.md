# Video Support Overview

RoomKit's video subsystem brings real-time video capture, AI-powered vision, recording, and avatar rendering into the same room-based architecture used for voice and text. Video flows through the same channels, hooks, and rooms as every other modality.

---

## Architecture at a Glance

```
VideoBackend (capture/transport)
    │
    ▼
VideoChannel (session lifecycle, hooks)
    │
    ▼
VideoPipeline (optional processing)
    │
    ├─ [Decoder] → [Resizer] → [Transforms] → [Filters]
    │
    ├─ VideoBridge (forward frames to other sessions)
    │
    ├─ VisionProvider (frame → text description)
    │       │
    │       ▼
    │   ON_VISION_RESULT hook / inject into AI context
    │
    └─ Recorder (frames → MP4)
```

A **VideoBackend** captures or receives frames. A **VideoChannel** wires the backend into a room — managing sessions, firing hooks, and optionally running a **VideoPipeline** for decoding, resizing, filtering, and vision analysis. Results flow into the conversation via hooks or direct AI context injection.

---

## Video Backends

Backends are pure transports — they capture or receive frames and deliver them via callbacks.

| Backend | Source | Install | Guide |
|---------|--------|---------|-------|
| `LocalVideoBackend` | Webcam (OpenCV) | `roomkit-providers[local-video]>=0.25.0` | [Video & Vision](video-vision.md) |
| `ScreenCaptureBackend` | Screen / monitor / region | `roomkit-providers[screen-capture]>=0.25.0` | [Screen Capture](screen-capture.md) |
| `RTPVideoBackend` | Direct RTP endpoints | `roomkit-providers[rtp]` | [Video Backends](video-backends.md) |
| `SIPVideoBackend` | Full SIP signaling (INVITE/BYE/SDP) | `roomkit-providers[sip]` | [Video Backends](video-backends.md) |
| `FastRTCVideoBackend` | WebRTC via FastRTC | `roomkit-providers[fastrtc]` | — |
| `roomkit_providers.video.WebSocketVideoBackend` | Browser WebSocket | `websocket-video` | [Browser example](https://github.com/roomkit-live/roomkit-examples/blob/main/python/media/video/websocket_video.py) |
| `MockVideoBackend` | Simulated frames | Built-in | — |

RTP and SIP backends extend their voice counterparts — a single backend handles both audio and video for a call, with audio-only fallback when the remote party doesn't offer video.

Screen capture supports multi-monitor selection, region cropping, resolution downscaling (saves vision API tokens), and diff-based frame skipping for static screens.

---

## Vision Providers

Vision providers analyze video frames and return text descriptions, OCR results, and face detections.

| Provider | API | Install |
|----------|-----|---------|
| `GeminiVision` | Google Gemini | `roomkit-providers>=0.6.0` |
| `OpenAIVision` | OpenAI / Ollama / vLLM | `roomkit-providers>=0.6.0` |
| `MockVisionProvider` | Testing | Built-in |

Vision results are delivered through the `ON_VISION_RESULT` hook, and every AI channel of the room reads the latest one in its turn's notes, as a `<vision>` block (RFC §12.8.7), with no wiring:

```python
# Continuous: wire vision results into a realtime voice session
setup_realtime_vision(kit, room_id="room", voice_channel_id="voice")
```

For on-demand analysis (agent tools instead of continuous sampling), see [Screen & Vision Tools](screen-vision-tools.md).

---

## Agent Vision Tools

AI agents can capture and analyze frames on demand — no continuous streaming required:

| Tool | What it does |
|------|-------------|
| `DescribeScreenTool` | Capture screenshot → vision AI description |
| `DescribeWebcamTool` | Capture webcam frame → vision AI description |
| `ListWebcamsTool` | Enumerate available cameras |
| `ScreenInputTools` | Vision-assisted click, type, scroll, press keys |

Install the [Python vision tools](screen-vision-tools.md#installation).
The description and discovery tools each have one definition. Add the
input definitions and their shared handler only when the host allows
mouse and keyboard control.

```python
from roomkit import RealtimeVoiceChannel
from roomkit_tools.roomkit.vision import DescribeScreenTool, ScreenInputTools

screen_tool = DescribeScreenTool(vision=gemini_vision, monitor=1)
input_tools = ScreenInputTools(vision=gemini_vision, monitor=1)

voice = RealtimeVoiceChannel(
    "voice",
    provider=realtime_provider,
    transport=backend,
    tools=[screen_tool, *input_tools.definitions],
    tool_handler=input_tools.handler,
)
```

See [Screen & Vision Tools](screen-vision-tools.md) for the full guide.

---

## Video Pipeline

Optional processing chain applied to inbound frames:

```
[Decoder] → [Resizer] → [Transforms] → [Filters] → taps / vision / recorder
```

| Stage | Purpose | Implementations |
|-------|---------|----------------|
| **Decoder** | Compressed → raw frames | `PyAVVideoDecoder` |
| **Resizer** | Resolution scaling | `PyAVVideoResizer` |
| **Transform** | Visual effects | Grayscale, blur, and more |
| **Filter** | Annotation / detection | `WatermarkFilter`, `YOLODetectorFilter`, `CensorVideoFilter` |
| **Encoder** | Raw → compressed (outbound) | `PyAVVideoEncoder` (H.264) |

```python
from roomkit.video.pipeline import VideoPipelineConfig
from roomkit_providers.video import WatermarkFilter

video = VideoChannel(
    "video", backend=backend,
    pipeline=VideoPipelineConfig(
        filters=[WatermarkFilter("RoomKit | {timestamp}", position="bottom-right")],
    ),
)
```

---

## Recording

Three recording layers, from per-session to room-wide:

| Layer | Scope | Output | Guide |
|-------|-------|--------|-------|
| Audio pipeline recorder | Per voice session | WAV | [WAV Recorder](wav-file-recorder.md) |
| Video pipeline recorder | Per video session | MP4 | [PyAV Video Recorder](pyav-video-recorder.md) |
| **Room media recorder** | **All channels in a room** | **Single A/V MP4** | [Room Media Recorder](room-media-recorder.md) |

The room-level recorder muxes audio and video from multiple channels into a single file with A/V sync maintained via a shared monotonic clock:

```python
from roomkit.recorder import (
    MediaRecordingConfig,
    RoomRecorderBinding,
)
from roomkit_providers.video import PyAVMediaRecorder

voice = VoiceChannel("voice", ...)
video = VideoChannel("video", ...)

room = await kit.create_room(
    room_id="my-room",
    recorders=[RoomRecorderBinding(
        recorder=PyAVMediaRecorder(),
        config=MediaRecordingConfig(
            storage="/mnt/encrypted/recordings",
            video_codec="auto",
            storage_encrypted_at_rest=True,  # or encryption=<RecordingEncryption>
        ),
    )],
)
```

`codec="auto"` uses NVIDIA NVENC when available, falls back to libx264.

---

## Avatars

Photorealistic talking-head avatars with lip-synced video output.

| Provider | Type | Guide |
|----------|------|-------|
| `AnamRealtimeProvider` | Cloud (WebRTC) | [Anam AI Avatar](anam-avatar.md) |
| `roomkit_providers.video.MuseTalkAvatarProvider` | Local GPU | [MuseTalk](avatar.md#musetalkavatarprovider) |
| `roomkit_providers.video.WebSocketAvatarProvider` | Custom WebSocket | [Animation server](avatar.md#websocketavatarprovider) |

`RealtimeAVBridge` wires any voice/video backend to an avatar provider, handling audio resampling, H.264 encoding, video pipeline, and session lifecycle:

```python
from roomkit_providers.anam import AnamConfig, AnamRealtimeProvider
from roomkit.voice.realtime import RealtimeAVBridge

bridge = RealtimeAVBridge(
    AnamRealtimeProvider(AnamConfig(api_key="...", avatar_id="...")),
    sip_backend,
)
```

For room-based integration with hooks, use `RealtimeAudioVideoChannel` instead.

---

## Hook Triggers

| Hook | Type | When |
|------|------|------|
| `ON_VIDEO_SESSION_STARTED` | Async | Video session connected |
| `ON_VIDEO_SESSION_ENDED` | Async | Video session disconnected |
| `ON_VIDEO_TRACK_ADDED` | Async | New video track in session |
| `ON_VIDEO_TRACK_REMOVED` | Async | Video track removed |
| `ON_VISION_RESULT` | Async | Vision analysis completed |
| `ON_SCREEN_SHARE_STARTED` | Async | Screen share began |
| `ON_SCREEN_SHARE_STOPPED` | Async | Screen share ended |
| `BEFORE_BRIDGE_VIDEO` | Sync | Video frame about to be forwarded via bridge |

---

## Quick Start by Use Case

| I want to... | Backend | + | Guide |
|--------------|---------|---|-------|
| **Analyze webcam frames with AI** | `LocalVideoBackend` | `GeminiVision` | [Video & Vision](video-vision.md) |
| **Build a screen assistant** | `ScreenCaptureBackend` | `ScreenInputTools` | [Screen & Vision Tools](screen-vision-tools.md) |
| **Add video to SIP calls** | `SIPVideoBackend` | — | [Video Backends](video-backends.md) |
| **Record video sessions** | Any backend | `PyAVVideoRecorder` | [PyAV Video Recorder](pyav-video-recorder.md) |
| **Record full A/V rooms** | Voice + Video | `PyAVMediaRecorder` | [Room Media Recorder](room-media-recorder.md) |
| **Show an AI avatar** | `SIPVideoBackend` | `AnamRealtimeProvider` | [Anam AI Avatar](anam-avatar.md) |
| **Bridge two video calls** | `SIPVideoBackend` | `VideoBridge` | [Video Bridging](video-bridge.md) |
| **Stream via WebRTC** | `FastRTCVideoBackend` | — | — |

---

## Examples

| Example | What it demonstrates |
|---------|---------------------|
| `webcam_vision.py` | Webcam + Gemini vision analysis |
| `webcam_assistant.py` | Chat agent with on-demand webcam tool |
| `webcam_recording.py` | OpenCV video recording |
| `webcam_censor.py` | YOLO + censor filter pipeline |
| `screen_describe.py` | Screen capture + vision description |
| `screen_assistant_ai.py` | Voice + screen AI assistant |
| `sip_video_bridge.py` | Bridge two SIP A/V calls (audio + video forwarding) |
| `sip_video_call.py` | Full SIP audio+video call |
| `rtp_video_call.py` | Direct RTP video |
| `sip_anam_avatar.py` | SIP → Anam avatar bridge |
| `pyav_video_recorder.py` | H.264/NVENC recording |
| `room_media_recorder.py` | Room-level A/V muxing |
| `webrtc_video.py` | WebRTC video backend |
| `websocket_video.py` | WebSocket video transport |
