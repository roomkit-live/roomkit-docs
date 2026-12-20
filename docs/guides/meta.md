# Meta Model API providers

The Meta integrations live in [roomkit-providers](https://github.com/roomkit-live/roomkit-providers/tree/main/crates/roomkit-providers-meta).
The Python examples on this page use that package's native extension.
The Rust crate is `roomkit_providers_meta`. Build from the matching source
revision for features marked unreleased in the package changelog.

Keep the hosted key on your server. The examples read `META_API_KEY`.
[Meta's documentation](https://dev.meta.ai/docs/overview) uses `MODEL_API_KEY`.

| Task | Python module under `roomkit_providers` | Provider |
|---|---|---|
| Hosted chat, vision and tools | `llm.meta` | `Meta` |
| Local Glimmer 1.5 | `llm.muse_inference` | `MuseInference` |
| Image generation and edits | `image.meta` | `MetaImage` |
| Video generation, media understanding and segmentation | `media.meta` | `MetaMedia` |
| Batch and streaming transcription | `stt.meta` | `MetaSttProvider` |
| Speech-to-speech with optional reasoning | `realtime.meta` | `MetaRealtimeProvider` |

## Muse Spark, Wonder and Ember (chat)

```python
import os
from roomkit import AIChannel, RoomKit
from roomkit_providers.llm.meta import Meta, MetaConfig

key = os.environ["META_API_KEY"]
provider = Meta(MetaConfig(api_key=key, model="muse-ember-1.1", reasoning_effort="low"))
kit = RoomKit()
kit.register_channel(AIChannel("assistant", provider=provider))
```

The hosted chat default is `muse-spark-1.3`. Select `muse-ember-1.1` for
[flat pricing](https://dev.meta.ai/docs/pricing-rate-limits) across the full
1,048,576-token window. Per million tokens, input costs $0.07, cached input
$0.002 and output $0.35. Ember 1.0 retains its long-context rate above
200,000 input tokens. The catalogue also includes Spark 1.1, 1.2 and 1.3
and Wonder 1.0 preview.

- Hosted Muse models always reason. An off request selects `minimal`.
  Use `low`, `medium`, `high` or `xhigh` to increase the budget.
  Ember and Wonder also support `max`.
- `list_models()` keeps the hosted chat models returned by the endpoint.
  [Contributor variants](https://dev.meta.ai/help/policies-and-privacy/contributor-tier)
  retired on December 16, 2026. Select a standard model explicitly.

From [roomkit-examples/python](https://github.com/roomkit-live/roomkit-examples/tree/main/python),
run `uv run --locked --extra providers python -m models.meta_ai --effort low`.

## Local Glimmer 1.5

Start [Muse Inference](https://dev.meta.ai/docs/muse-glimmer/muse-inference)
on the model host. `MuseInference(MuseInferenceConfig())` uses the local
`glimmer_1_5` deployment at `http://127.0.0.1:8000/v1` without a hosted key.
Use `low`, `medium`, `high` or `xhigh`. The client defaults to `low` and maps
an off request to `low`. Set `AIContext.temperature` to 1.0 for
[Meta's recommended sampling](https://dev.meta.ai/docs/muse-glimmer/settings).
Only enable `vision=True` with an image-capable export and use inline images.

For GGUF, use `roomkit_providers.llm.llamacpp`. The managed server selects
a compatible build for filenames or repositories containing `Glimmer-1.5`.
Pass `--mmproj` and the projector path in `extra_args` for vision.

## Muse Image

```python
from roomkit_providers.image.meta import MetaImage, MetaImageConfig

images = MetaImage(MetaImageConfig(api_key=key, model="muse-image-2.0"))
```

[Muse Image 2.0](https://dev.meta.ai/docs/muse-image) takes exact dimensions
or `auto`. Use a ratio from 1:4 to 4:1 and 262,144 to 4,608,000 pixels after
rounding each side up to a multiple of 16. The returned size stays exact.
Request up to ten outputs or supply up to ten references. Pass
`AIImagePart(url="meta-file://file-abc123")` for a previously uploaded file.
The default `muse-image-1.0` uses the ratio only and keeps its tool,
moderation and reasoning settings.

## Video and multimodal input

```python
from roomkit_providers.media import VideoRequest
from roomkit_providers.media.meta import MetaMedia, MetaMediaConfig

media = MetaMedia(MetaMediaConfig(api_key=key))

async def submit():
    job = await media.create(VideoRequest(prompt="A boat crosses a lake", duration=6))
    return job.id

async def resume(saved_id):
    job = await media.wait(saved_id)
    if job.status == "failed":
        return job.error
    return await media.download(job.id)
```

Persist the id after submission. Only `create` starts a new render.
A timeout stops polling and leaves the remote job available for `get` or
`wait`. [Muse Video 2](https://dev.meta.ai/docs/muse-video) renders MP4
at 720p for 4 to 30 seconds. Check the input clip requirements before
referencing a previous video.

Use `media.stream("Summarize", [{"file": "file-abc123"}])` to ask about an
uploaded document. The [Responses API](https://dev.meta.ai/docs/media-understanding)
also accepts image, video and audio inputs.
[Segment Anything 3.1](https://dev.meta.ai/docs/sam/segmenting) takes one
concept and one image or clip. Select `model="sam-3.1"` and collect the raw
box and mask tokens in order. An empty result means no matches.

## Muse Voice Transcribe (speech-to-text)

`MetaSttProvider(MetaSttConfig(api_key=key, language_bias=["French"]))`
supports PCM16 passages and streaming audio. Choose `ENDPOINTING` for
automatic turns, `PUSH_TO_TALK` for a final result at the end of input,
or `DIARIZATION` for speaker labels. The stream reports partial text,
speech boundaries and final segments.

## Muse Realtime Voice

[Realtime Voice](https://dev.meta.ai/docs/muse-realtime-voice) uses mono
24 kHz PCM16. Set `preseeded_history` to earlier `role` and `text` pairs.
With `delegation="RESPONSES"`, `responses_instructions` guides the hosted
reasoning model. With `delegation="CLIENT"`, the channel supplies the
reasoning backend. Call `await provider.close()` when finished.
