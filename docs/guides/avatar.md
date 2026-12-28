# Avatar (Lip-Synced Talking Head)

Run Python examples from [`roomkit-examples/python/`](https://github.com/roomkit-live/roomkit-examples/tree/main/python).

RoomKit's avatar system generates real-time lip-synced video from TTS audio. When the AI speaks, a portrait photo is animated with matching lip movements and streamed as H.264 video to the caller. When the AI is silent, idle frames (blinking, neutral expression) keep the avatar visible.

## Architecture

```
AI text → TTS → audio chunks ──┬── VoiceBackend (send audio to caller)
                                └── AvatarProvider (audio → video frames)
                                         │
                                    VideoEncoder (RGB → H.264 NALs)
                                         │
                                    VideoBackend (send video RTP)

Idle (no TTS) → AvatarProvider.get_idle_frame() → VideoEncoder → RTP
```

The avatar runs as an **outbound audio tap** on `AudioVideoChannel` — it observes TTS audio without modifying it. Video encoding runs in a thread pool to avoid blocking audio delivery.

## Installation

The avatar contract and mock ship with `roomkit`. Use the video package
for H.264 encoding, SIP and real animation. Install only the extras you use.

```bash
python -m pip install "roomkit-providers[video,sip]>=0.27.0"
python -m pip install "roomkit-providers[websocket-avatar]>=0.27.0"
# For local inference, also prepare the models and GPU environment below.
python -m pip install "roomkit-providers[musetalk]>=0.27.0"
```

## Quick Start

```python
from __future__ import annotations

import asyncio
from roomkit import AIChannel, AudioVideoChannel, ChannelCategory, RoomKit
from roomkit.video.avatar import MockAvatarProvider
from roomkit_providers.voice import SIPVideoBackend
from roomkit_providers.video import PyAVVideoEncoder

async def main():
    kit = RoomKit()

    # Avatar: mock provider (static portrait or solid colors)
    avatar = MockAvatarProvider(fps=30)
    await avatar.start(open("photo.png", "rb").read(), width=512, height=512)

    # H.264 encoder for video RTP
    encoder = PyAVVideoEncoder(width=512, height=512, fps=30)

    # Combined A/V channel with SIP backend
    backend = SIPVideoBackend(
        local_sip_addr=("0.0.0.0", 5060),
        supported_video_codecs=["H264"],
    )
    av = AudioVideoChannel(
        "voice",
        stt=my_stt,       # your STT provider
        tts=my_tts,        # your TTS provider
        backend=backend,
        avatar=avatar,
        avatar_encoder=encoder,
    )
    kit.register_channel(av)

    # AI channel
    ai = AIChannel("ai", provider=my_ai_provider)
    kit.register_channel(ai)

    # Handle incoming calls
    async def on_call(session):
        await kit.create_room(room_id=session.id)
        await kit.attach_channel(session.id, "voice")
        await kit.attach_channel(session.id, "ai", category=ChannelCategory.INTELLIGENCE)
        # Previously bind_voice_session(), now unified as join() with push model
        await kit.join(session.id, "voice", session=session)

    backend.on_call(on_call)
    await backend.start()
```

## Avatar Providers

### MockAvatarProvider

Displays the reference image as a static frame. No GPU needed — useful for testing the video pipeline.

```python
from roomkit.video.avatar import MockAvatarProvider

avatar = MockAvatarProvider(
    fps=30,
    color=(0, 200, 0),        # frame color during speech
    idle_color=(80, 80, 80),   # frame color when idle (None to disable)
)
await avatar.start(image_bytes, width=512, height=512)
```

### MuseTalkAvatarProvider

Real lip-sync using the [MuseTalk](https://github.com/TMElyralab/MuseTalk) model. Use an NVIDIA GPU with CUDA-enabled PyTorch.

```python
from roomkit_providers.video import MuseTalkAvatarProvider

avatar = MuseTalkAvatarProvider(
    musetalk_dir="/path/to/MuseTalk",   # local git clone
    fps=30,
    batch_size=8,       # larger batches require more VRAM
    device="cuda",
    bbox_shift=0,       # face bounding box adjustment
)
await avatar.start(image_bytes, width=512, height=512)
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `musetalk_dir` | (required) | Path to MuseTalk git clone |
| `fps` | `30` | Output video frame rate |
| `batch_size` | `8` | Inference batch size |
| `device` | `"cuda"` | PyTorch device |
| `bbox_shift` | `0` | Face crop region shift |
| `whisper_dir` | `"models/whisper"` | Whisper directory relative to the checkout |

#### MuseTalk setup

Use a trusted [MuseTalk v1.5 checkout](https://github.com/TMElyralab/MuseTalk)
and prepare the models before calling `start`. The adapter reads the
checkout's `models/musetalkV15`, `models/sd-vae`, `models/whisper` and
`models/face-parse-bisent/79999_iter.pth`. The last checkpoint includes
the ResNet weights. Use one checkout per process.

The local test used `HF_HUB_OFFLINE=1` and `TORCH_FORCE_WEIGHTS_ONLY_LOAD=1`
after the weights were downloaded. If the VAE directory has only a
PyTorch checkpoint, Diffusers can warn that the `.safetensors` file
is missing. The adapter leaves PyTorch's loading policy in place.

The `musetalk` extra provides OpenCV and Pillow. Install CUDA PyTorch
and the inference dependencies in the same environment. A tested Linux
configuration uses Python 3.12 with these packages.

```bash
python -m pip install torch==2.8.0 torchvision==0.23.0 --index-url https://download.pytorch.org/whl/cu128
python -m pip install diffusers==0.30.2 transformers==4.39.2 huggingface-hub==0.30.2 accelerate==0.28.0 librosa==0.11.0 einops "numpy<2.5"
```

Choose a torch build compatible with your GPU. Use a centered PNG or JPEG
portrait. OpenCV 4 can detect the face with its Haar cascade. OpenCV 5
and builds without the cascade use a center crop and log a warning.
The adapter converts mono PCM16 to 16 kHz for Whisper and returns RGB24
frames. When feeding the provider directly, call `flush()` after the last
audio block to deliver a partial frame.

### WebSocketAvatarProvider

```python
from roomkit_providers.video import WebSocketAvatarProvider

avatar = WebSocketAvatarProvider("http://127.0.0.1:8765", sample_rate=16000)
await avatar.start(image_bytes, width=512, height=512)
```

Use a trusted animation server. It receives the portrait and audio.
Use HTTPS outside loopback. Configure the server for the same sample rate
as the caller. The client preserves a path prefix in the base URL.

| Endpoint | Exchange |
| --- | --- |
| `POST /start` | Send a base64 `reference_image`, `width`, `height` and `sample_rate` as JSON. The response can set `fps`. |
| `/ws/stream` | Send mono PCM16 little-endian. Read binary frames up to an empty message. Send an empty message to flush. |
| `GET /idle_frame` | Read one binary frame to display during silence. |
| `POST /stop` | End the animation session. |

Each frame starts with two unsigned 16-bit big-endian integers for
width and height, followed by exactly `width * height * 3` RGB bytes.

### Custom AvatarProvider

Implement the `AvatarProvider` ABC for any lip-sync model:

```python
from roomkit.video.avatar import AvatarProvider
from roomkit.video import VideoFrame

class MyAvatarProvider(AvatarProvider):
    @property
    def name(self) -> str:
        return "my-avatar"

    @property
    def fps(self) -> int:
        return 30

    @property
    def is_started(self) -> bool:
        return self._started

    async def start(self, reference_image: bytes, *, width: int = 512, height: int = 512) -> None:
        """Load model and preprocess reference face."""
        self._started = True

    def feed_audio(self, pcm_data: bytes, sample_rate: int = 16000) -> list[VideoFrame]:
        """Generate lip-synced frames from audio. Called per TTS chunk."""
        return [VideoFrame(data=rgb_bytes, codec="raw_rgb24", width=512, height=512)]

    def get_idle_frame(self) -> VideoFrame | None:
        """Return idle animation frame (blinking, neutral). Called at fps rate."""
        return None

    def flush(self) -> list[VideoFrame]:
        """Return remaining frames after speech ends."""
        return []

    async def stop(self) -> None:
        self._started = False
```

## Video Size

The avatar resolution is set in three places that must match:

```python
# 1. Avatar provider — resizes the reference image
await avatar.start(image_bytes, width=640, height=480)

# 2. H.264 encoder — output NAL dimensions
encoder = PyAVVideoEncoder(width=640, height=480, fps=30)
```

The example supports `--size`:

```bash
python -m media.video.avatar_call --image photo.png --size 640x480
python -m media.video.avatar_call --image photo.png --size 1280x720
```

## Idle Frame Loop

When TTS is not playing, `AudioVideoChannel` runs a background loop that calls `avatar.get_idle_frame()` at the configured fps rate. This keeps the avatar visible between speech — showing the reference image, blinking animation, or neutral expression.

The loop automatically pauses during TTS playback (the audio tap generates lip-synced frames instead) and resumes when TTS finishes.

## How It Works

1. **Session binds** → idle frame loop starts, caller sees the avatar immediately
2. **AI responds** → TTS generates audio chunks
3. **Outbound audio tap** fires for each chunk → `avatar.feed_audio()` produces `VideoFrame`s
4. **Thread pool** encodes each frame to H.264 (avoids blocking audio delivery)
5. **SIP video RTP** sends encoded NALs to the caller
6. **TTS ends** → idle frame loop resumes

```
kit.join(room_id, channel_id, session=session)
  ├─ Idle loop: get_idle_frame() → encode → RTP (at fps rate)
  │
  ├─ TTS playing: feed_audio() → encode → RTP (driven by audio chunks)
  │                idle loop paused automatically
  │
  └─ TTS ends: idle loop resumes
      │
kit.leave(session)
  └─ Idle loop cancelled
```

An asynchronous avatar (`is_async` true, such as `AnamAvatarProvider`)
delivers its frames to the first video call of its channel only. A later
call keeps its audio but never receives that avatar's frames, even once the
first call has ended: give each call a fresh avatar instance, on a channel
of its own.

## Echo Cancellation

When avatar audio plays through the caller's speaker and feeds back into their microphone, AEC (Acoustic Echo Cancellation) prevents false barge-in interruptions:

```python
from roomkit.voice.pipeline import AudioPipelineConfig
from roomkit_providers.pipeline.aec import WebRTCAECProvider

av = AudioVideoChannel(
    "voice",
    backend=backend,
    stt=stt,
    tts=tts,
    avatar=avatar,
    avatar_encoder=encoder,
    pipeline=AudioPipelineConfig(aec=WebRTCAECProvider(sample_rate=16000)),
)
```

## Full Example

The [SIP example](https://github.com/roomkit-live/roomkit-examples/blob/main/python/media/video/avatar_call.py)
uses Deepgram, Anthropic and ElevenLabs. Set `DEEPGRAM_API_KEY`,
`ANTHROPIC_API_KEY` and `ELEVENLABS_API_KEY` for the call. The local
mode runs only the avatar on the GPU. Run the commands in
`roomkit-examples/python`. For MuseTalk, install the dependencies above
into the project environment. The `--inexact` option keeps them installed.

```bash
# Mock avatar
uv run --locked --extra sip --extra video --extra video-overlay --extra local-video --extra webrtc-aec --extra deepgram --extra elevenlabs --extra providers python -m media.video.avatar_call

# Remote animation server
uv run --locked --extra sip --extra video --extra video-overlay --extra local-video --extra webrtc-aec --extra deepgram --extra elevenlabs --extra providers --extra websocket-avatar python -m media.video.avatar_call --image photo.png --avatar-url http://127.0.0.1:8765

# Local GPU
uv run --locked --extra sip --extra video --extra video-overlay --extra local-video --extra webrtc-aec --extra deepgram --extra elevenlabs --extra providers --inexact python -m media.video.avatar_call --image photo.png --musetalk ~/MuseTalk --size 512x512
```
