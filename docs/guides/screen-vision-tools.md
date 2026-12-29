# Screen & Vision Tools

Run Python examples from [`roomkit-examples/python/`](https://github.com/roomkit-live/roomkit-examples/tree/main/python).

## Choosing a capture tool

Decide which model may receive the image before registering a tool. A
description can also contain sensitive text from a screen or document.

| Goal | Use | What the chat model receives |
| --- | --- | --- |
| Read a document through a separate vision model | `DescribeWebcamTool` or `DescribeScreenTool` from `roomkit_tools.roomkit.vision` | Text from the vision provider, plus a file status if webcam saving is enabled |
| Give a multimodal chat model a photo or screenshot | `CameraCapture` or `ScreenCapture` from `roomkit_tools` | Text and an image part containing the JPEG or PNG |
| Analyze a live video track | [Continuous video capture](migrating-providers.md#continuous-video-capture) from `roomkit_providers.video` | The application decides which results to send to chat |

The [desktop tools](https://github.com/roomkit-live/roomkit-tools/blob/main/guide/desktop.md)
use different device selectors. Keep these differences in mind when migrating.

- `CameraList` lists names and IDs without opening cameras. Pass a name or ID
  as `camera` to `CameraCapture`. `ListWebcamsTool` probes numeric
  indices with OpenCV to report resolution. `DescribeWebcamTool` uses those
  indices and lets the camera adjust its exposure before capture.
- `ScreenCapture` defaults to a window. Use `{"target": "screen"}` for the
  main display. `DescribeScreenTool(monitor=2, vision=vision)` selects a
  specific secondary monitor.
- For text and keyboard input, check `ClipboardPaste` and `ComputerAct`
  before implementing new tools. `ComputerAct` selects an accessibility
  row by number and name for `click_element`. `ScreenInputTools` locates
  an element from a description and scales its coordinates. Review target
  selection, permissions and [emergency stop](#emergency-stop) when switching.

## How the description tools work

```
Agent decides to look
  → describe_screen / describe_webcam tool call
    → capture_screen_frame() or capture_webcam_frame()
      → VisionProvider (frame → JPEG → AI API → description)
    → result returned to agent as tool output
  → Agent answers user's question with visual context
```

## Installation

The [Python description adapters](https://github.com/roomkit-live/roomkit-tools/blob/main/guide/desktop.md#describing-an-image-in-python)
require a revision newer than the 0.8.0 release. The examples pin this
revision in their lockfile. For a separate project, install it from Git
with a Rust toolchain available for the build.

```bash
pip install "roomkit-tools[roomkit] @ git+https://github.com/roomkit-live/roomkit-tools.git@f6465417094203eef2a88a64b19053cd8883de02"

# Install just the capture support you need.
pip install roomkit "roomkit-providers[screen-capture]>=0.25.0"
pip install roomkit "roomkit-providers[local-video]>=0.26.0"

# Optional keyboard and mouse control
pip install "roomkit[screen-input]"
```

## Available Tools

| Tool | Purpose | Dependency |
|------|---------|------------|
| `DescribeScreenTool` | Capture screenshot and analyze with vision AI | `roomkit-providers[screen-capture]` |
| `DescribeWebcamTool` | Capture webcam frame and analyze with vision AI | `roomkit-providers[local-video]` |
| `ListWebcamsTool` | Discover available camera devices | `roomkit-providers[local-video]` |
| `ScreenInputTools` | Keyboard/mouse control (click, type, scroll) | `roomkit[screen-input]` |

## Quick Start — Webcam Tool

A chat agent that can look through the user's webcam when asked. Just pass tool objects directly — definitions and handlers are extracted automatically:

```python
import asyncio
import os
from contextlib import AsyncExitStack

from roomkit import (
    AIChannel,
    ChannelCategory,
    InboundMessage,
    RoomKit,
    TextContent,
    WebSocketChannel,
)
from roomkit_providers.llm.anthropic import Anthropic, AnthropicConfig
from roomkit_tools.roomkit.vision import (
    DescribeWebcamTool,
    ListWebcamsTool,
)
from roomkit_providers.vision.openai import OpenAIVision, OpenAIVisionConfig

async def main():
    async with AsyncExitStack() as stack:
        vision = OpenAIVision(OpenAIVisionConfig(
            api_key=os.environ["OPENAI_API_KEY"],
            base_url="https://api.openai.com/v1",
            model="gpt-6.2-sol",
            max_tokens=25000,
        ))
        stack.push_async_callback(vision.close)
        chat = Anthropic(AnthropicConfig(
            api_key=os.environ["ANTHROPIC_API_KEY"],
            model="claude-opus-5",
        ))
        stack.push_async_callback(chat.close)
        kit = await stack.enter_async_context(RoomKit())
        ws = WebSocketChannel("ws-user")
        ai = AIChannel(
            "ai-assistant",
            provider=chat,
            system_prompt="You can see through the user's webcam. Use describe_webcam when asked to look.",
            tools=[DescribeWebcamTool(vision, device=0), ListWebcamsTool()],
        )
        kit.register_channel(ws)
        kit.register_channel(ai)

        await kit.create_room(room_id="demo")
        await kit.attach_channel("demo", "ws-user")
        await kit.attach_channel("demo", "ai-assistant", category=ChannelCategory.INTELLIGENCE)

        # Send a message — the AI will call describe_webcam
        await kit.process_inbound(InboundMessage(
            channel_id="ws-user", sender_id="user",
            content=TextContent(body="What do you see on my webcam?"),
        ))

asyncio.run(main())
```

## DescribeScreenTool

Captures a full-resolution screenshot and analyzes it with a `VisionProvider`.

```python
from roomkit_tools.roomkit.vision import (
    DescribeScreenTool,
)
from roomkit_providers.vision.gemini import GeminiVision, GeminiVisionConfig

vision = GeminiVision(GeminiVisionConfig(api_key="AIza..."))
screen_tool = DescribeScreenTool(vision, monitor=1)
```

### Constructor Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `vision` | `VisionProvider` | required | Vision provider for frame analysis |
| `monitor` | `int` | `1` | Monitor index (1 = primary, 2+ = secondary) |

### Tool Schema

The tool exposes one parameter to the agent:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | `string` | yes | Visual question about the screen content |

### Usage with RealtimeVoiceChannel

```python
voice = RealtimeVoiceChannel(
    "voice",
    provider=realtime_provider,
    transport=backend,
    tools=[screen_tool],
)
```

### Programmatic Usage

```python
# Capture and analyze
description = await screen_tool.analyze("What browser tabs are open?")

# Low-level: capture only
from roomkit_tools.roomkit.vision import capture_screen_frame
frame = capture_screen_frame(monitor=1)  # returns VideoFrame or None
```

## DescribeWebcamTool

Captures a single frame from the local webcam and analyzes it. The camera opens, discards a few warmup frames (for auto-exposure), grabs one frame, and releases immediately.

```python
from roomkit_tools.roomkit.vision import (
    DescribeWebcamTool,
)
from roomkit_providers.vision.openai import OpenAIVision, OpenAIVisionConfig

vision = OpenAIVision(OpenAIVisionConfig(
    api_key="sk-...",
    base_url="https://api.openai.com/v1",
    model="gpt-6.2-sol",
    max_tokens=25000,
))
webcam_tool = DescribeWebcamTool(vision, device=0)
```

### Constructor Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `vision` | `VisionProvider` | required | Vision provider for frame analysis |
| `device` | `int` | `0` | Default camera device index |
| `save_dir` | `str`, `Path` or `None` | `None` | Application-controlled directory for JPEGs. Omit to avoid writing files. |

### Tool Schema

The agent can choose a query and a device. Only the application can enable
saving or choose the directory. The tool generates a filename per capture.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | `string` | yes | Visual question about the webcam image |
| `device` | `integer` | no | Camera device index override |

### Programmatic Usage

```python
# Analyze with default device
description = await webcam_tool.analyze("Read the text on this document")

# Enable saving only for this tool instance.
archive = DescribeWebcamTool(vision, device=1, save_dir="./captures")
description = await archive.analyze("What is the user holding?")
```

### Warmup Frames

Webcams need a few frames for auto-exposure to settle. Without warmup, the first frame is often dark or over-exposed. `capture_webcam_frame` discards 5 frames by default:

```python
from roomkit_tools.roomkit.vision import capture_webcam_frame

# Default: 5 warmup frames
frame = capture_webcam_frame(device=0)

# Skip warmup (virtual cameras that don't need it)
frame = capture_webcam_frame(device=0, warmup_frames=0)

# More warmup for slow cameras
frame = capture_webcam_frame(device=0, warmup_frames=15)
```

## ListWebcamsTool

Probes device indices and returns available cameras with their resolution.

```python
from roomkit_tools.roomkit.vision import ListWebcamsTool

list_tool = ListWebcamsTool(max_devices=10)

# Programmatic
print(list_tool.list())
# Found 2 camera(s):
#   Device 0: Camera 0 (AVFoundation) — 1920x1080
#   Device 1: Camera 1 (AVFoundation) — 1280x720
```

### Tool Schema

No parameters — the agent calls it to discover cameras before choosing one.

### Low-level Function

```python
from roomkit_tools.roomkit.vision import WebcamInfo, list_webcams

cameras: list[WebcamInfo] = list_webcams(max_devices=10)
for cam in cameras:
    print(f"Device {cam.device}: {cam.name} ({cam.width}x{cam.height})")
```

## Saving Frames

For an explicit filename chosen by the application, use `save_frame` directly.
It writes a JPEG and replaces any file at the specified path.

```python
from roomkit_tools.roomkit.vision import capture_webcam_frame, save_frame

frame = capture_webcam_frame(device=0)
if frame:
    path = save_frame(frame, "/tmp/document_scan.jpg")
    print(f"Saved to {path}")
```

- Parent directories are created automatically
- JPEG encoding uses OpenCV (quality 85) with Pillow fallback
- `save_frame` propagates write errors. `DescribeWebcamTool` reports the failure in its text result and still analyzes the frame.

## ScreenInputTools

For screen assistants that need to interact with the UI — click buttons, type text, scroll, and press keys:

```python
from roomkit_tools.roomkit.vision import ScreenInputTools

input_tools = ScreenInputTools(vision=vision, monitor=1)
```

Install `roomkit[screen-input]` for keyboard and mouse actions. Visual
clicks also require screen capture. Select the same monitor for description
and input. A position is relative to the captured image. The tool uses the
monitor's origin and scale to translate it to desktop coordinates, including
negative offsets. The host's PyAutoGUI backend must support that display.

### Emergency stop

The model drives a real mouse and keyboard, and it acts on what it reads on the
screen, so text on screen can steer it. RoomKit leaves pyautogui's failsafe as
the host set it, which is on by default: moving the mouse to any corner of the
screen stops every action. While the mouse stays there, each tool call answers
an error the model reads ("Stopped by the user … nothing was typed or clicked")
instead of acting. A host that wants the failsafe off sets
`pyautogui.FAILSAFE = False` itself; the setting is process-wide.

### Keyboard layout support

`type_text` uses **clipboard paste** instead of raw keystrokes, so it works with all keyboard layouts (AZERTY, QWERTZ, etc.). On macOS it uses `pbcopy` + `Cmd+V`, on Linux `xclip` + `Ctrl+V`, on Windows `clip` + `Ctrl+V`. Falls back to `pyautogui.typewrite()` if clipboard tools aren't available.

### Available Actions

| Tool | Description |
|------|-------------|
| `click_element` | Vision-assisted click — describes a UI element, vision locates it, clicks the coordinates |
| `type_text` | Type a string with optional hotkey support |
| `press_key` | Press a single key or key combination |
| `scroll` | Scroll up/down by a given amount |

`click_element` asks the vision provider for the element's position in a fixed
shape (`found`, `cx`, `cy`, `box`, `label`). A provider that supports a
response schema (Gemini, OpenAI-compatible vision) is held to that shape and its
answer is read as it is; any other answers in free text, which is repaired
before use.

### Usage with Voice Agent

```python
voice = RealtimeVoiceChannel(
    "voice",
    provider=realtime_provider,
    transport=backend,
    tools=[screen_tool, *input_tools.definitions],
    tool_handler=input_tools.handler,
)
```

## Combining Screen + Webcam + Input

A full screen assistant with all vision tools:

```python
from roomkit_tools.roomkit.vision import (
    DescribeScreenTool,
    DescribeWebcamTool,
    ListWebcamsTool,
    ScreenInputTools,
)
from roomkit_providers.vision.gemini import GeminiVision, GeminiVisionConfig

vision = GeminiVision(GeminiVisionConfig(api_key="AIza..."))

screen = DescribeScreenTool(vision, monitor=1)
webcam = DescribeWebcamTool(vision, device=0)
lister = ListWebcamsTool()
inputs = ScreenInputTools(vision=vision, monitor=1)

voice = RealtimeVoiceChannel(
    "voice",
    provider=realtime_provider,
    transport=backend,
    tools=[screen, webcam, lister, *inputs.definitions],
    tool_handler=inputs.handler,
)
```

## Vision Providers

The description tools accept any `VisionProvider`. The application owns the
client. Close it after its last use, including when setup fails.

| Provider | Install | Best for |
|----------|---------|----------|
| `GeminiVision` | `roomkit-providers>=0.6.0` | Fast cloud analysis, good OCR |
| `OpenAIVision` | `roomkit-providers>=0.6.0` | GPT-6.2 Sol quality, broad compatibility |
| `OpenAIVision` (Ollama) | `roomkit-providers>=0.6.0` | Local/private, no API key needed |
| `MockVisionProvider` | built-in | Testing without API calls |

```python
# Gemini
from roomkit_providers.vision.gemini import GeminiVision, GeminiVisionConfig
vision = GeminiVision(GeminiVisionConfig(api_key="AIza..."))

# OpenAI GPT-6.2 Sol
from roomkit_providers.vision.openai import OpenAIVision, OpenAIVisionConfig
vision = OpenAIVision(OpenAIVisionConfig(
    api_key="sk-...",
    base_url="https://api.openai.com/v1",
    model="gpt-6.2-sol",
    max_tokens=25000,
))

# Ollama (local)
vision = OpenAIVision(OpenAIVisionConfig(
    base_url="http://localhost:11434/v1",
    model="qwen3-vl:8b",
))

# Mock (testing)
from roomkit.video.vision import MockVisionProvider
vision = MockVisionProvider(descriptions=["A document with text"])
```

## Examples

```bash
# Webcam assistant with Anthropic chat + OpenAI vision
ANTHROPIC_API_KEY=sk-... OPENAI_API_KEY=sk-... \
    uv run --locked --extra tools --extra providers --extra local-video python -m media.video.webcam_assistant

# Screen assistant with Gemini voice + vision
GEMINI_API_KEY=AIza... \
    uv run --locked --extra tools --extra screen-capture --extra screen-input --extra local-audio --extra gemini --extra sherpa-onnx --extra webrtc-aec python -m desktop.screen_assistant
```

## Use Cases

| Scenario | Tools | Description |
|----------|-------|-------------|
| **Document scanning** | `DescribeWebcamTool` | User holds document to camera, agent reads and extracts text |
| **Screen assistance** | `DescribeScreenTool` + `ScreenInputTools` | Agent sees screen, guides user, clicks buttons |
| **Object identification** | `DescribeWebcamTool` | Agent identifies physical objects shown via webcam |
| **Multi-camera monitoring** | `ListWebcamsTool` + `DescribeWebcamTool` | Agent switches between cameras as needed |
| **Visual Q&A** | `DescribeScreenTool` or `DescribeWebcamTool` | User asks questions about what's visible |
| **Accessibility** | `DescribeScreenTool` | Agent describes screen content for visually impaired users |
| **Remote support** | `DescribeScreenTool` + `ScreenInputTools` | Agent sees and controls user's desktop |
