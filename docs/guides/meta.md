# Meta Model API Providers

Run Python examples from [`roomkit-examples/python/`](https://github.com/roomkit-live/roomkit-examples/tree/main/python).

The [Meta Model API](https://dev.meta.ai/docs/overview) serves chat, image and speech
models RoomKit uses, on one key (`https://api.meta.ai/v1`, sent as a bearer token; Meta's docs
name it `MODEL_API_KEY`, RoomKit's examples read `META_API_KEY`):

| Model | RoomKit provider | What it does | Extra |
|-------|------------------|--------------|-------|
| `muse-spark-1.3` (and 1.2, 1.1), `muse-wonder-1.0` (preview), `muse-ember-1.0` | `MetaAIProvider` | Chat, tools, images in, 1M-token window | `roomkit[meta]` |
| `muse-image-1.0` | `MetaImageProvider` | Image generation and editing | `roomkit[meta]` |
| `muse-voice-transcribe-1.0` | `MetaSTTProvider` | Streaming and batch speech-to-text, with speaker labels | `roomkit[meta-stt]` |

Each provider sits with the contract it implements: the chat and image providers in
`roomkit.providers.meta`, the STT beside the other recognisers in
`roomkit.voice.stt.meta`. Meta has no text-to-speech and no speech-to-speech
model. `muse-glimmer-30b` is open weights and not served by the API: reach it
through a self-hosted server with the vLLM, llama.cpp or Ollama providers.

The account needs a payment method before any billable call: without one every
request answers `402 billing_not_configured`, and the realtime STT socket closes
with 1008.

## Muse Spark, Wonder and Ember (chat)

```python
from roomkit import AIChannel, RoomKit
from roomkit.providers.meta import MetaAIProvider, MetaConfig

provider = MetaAIProvider(MetaConfig(api_key="...", reasoning_effort="low"))

kit = RoomKit()
kit.register_channel(AIChannel("assistant", provider=provider, system_prompt="..."))
```

`MetaAIProvider` subclasses `OpenAIAIProvider` on Meta's Chat Completions:
message building, tool calls, streaming, usage (reasoning and cached tokens) and
errors are inherited. What is Meta's own:

- **Reasoning cannot be turned off.** `reasoning_effort` takes `minimal`, `low`,
  `medium`, `high` or `xhigh` (`max` too on Wonder and Ember) and rides every request, tool turns included —
  it is the only lever over the cost and latency of a turn. `"none"` is refused
  by the service and sent as `"minimal"`. Measured on a one-line answer
  (2026-09-27): 3.0 s at `minimal`, 4.6 s at `low`; streaming at `low` showed
  its first text after ~7 s, the reasoning coming first. The reasoning is
  counted in `reasoning_tokens`, never returned.
- **`list_models()`** keeps the `muse-spark-*`, `muse-wonder-*` and `muse-ember-*` ids: Meta's
  `/v1/models` also lists the image, speech and segmentation models.
- **Contributor ids** (`muse-spark-1.3-contributor`, `-1.2-contributor`) cost
  $0.10 / $0.20 per million tokens instead of $1.25 / $4.25, because Meta trains
  its models on their prompts and completions. They are never a default.
- **Muse Wonder** (`MetaConfig(model="muse-wonder-1.0")`) is Meta's preview
  model above Muse Spark: the same window, tools and image input, reasoning from
  `minimal` to `max` (`"none"` refused, sent as `"minimal"` as for Spark), at
  $4.00 / $20.00 per million tokens ($0.20 cached), Standard mode only, with no
  contributor id.
- **Muse Ember** (`MetaConfig(api_key="...", model="muse-ember-1.0")`) has the
  same 1,048,576-token window, tools and image input, with reasoning from
  `minimal` to `max`. It is Standard-only: $0.10 input / $0.50 output per million
  tokens, $0.004 for cached input. Above 200,000 input tokens, including cache
  hits, all token rates triple for the whole request. The catalog's
  `pricing.cost_for(usage)` applies this tier automatically.
  [Meta's pricing](https://dev.meta.ai/docs/pricing-rate-limits) was verified on 2026-11-09.

`roomkit-examples/python/models/meta_ai.py` is a terminal chat on it (`--effort minimal` for speed).
Select Ember with `uv run --locked --extra meta python -m models.meta_ai --model muse-ember-1.0 --effort max`.

## Muse Image

`MetaImageProvider` is covered in [Image Generation](image-generation.md): its
web search, image search and shell tools are sent **off** unless asked, `size`
sets the aspect ratio only, and the default format is WebP.

## Muse Voice Transcribe (speech-to-text)

`MetaSTTProvider` is covered in
[STT & TTS Providers](stt-tts-providers.md#meta-muse-voice-transcribe-cloud-api-streaming-batch):
the `ENDPOINTING` mode lets the model end each turn itself (about 550 ms of
silence), and `DIARIZATION` labels each turn's speaker, which a continuous
`VoiceChannel` carries into the room.
