# Image Generation

An agent that can describe a picture cannot draw one. `ImageProvider` (RFC §25) is the surface that lets it — and it is deliberately **separate from the AI provider**, the way speech-to-text and text-to-speech already are.

```python
from roomkit.providers.image import MockImageProvider

images = MockImageProvider()
results = await images.generate("an origami fox", size="1024x1024")

results[0].data        # "data:image/png;base64,iVBORw0KGgo…"
results[0].mime_type   # "image/png"
results[0].decoded()   # b"\x89PNG\r\n…"
```

## Why it is not part of the conversation

Reaching image generation *through* the conversational response would tie the capability to the provider holding the conversation. It would then exist only for the subset of conversations already run by a model that draws, and acquiring it would mean migrating the conversation — a room at a time.

Decoupled, an agent conversing through Anthropic draws with a Gemini key, exactly as it transcribes with a Deepgram one. That is the arrangement roomkit already uses for every non-conversational capability, and it is what the RFC requires here (§25.1).

The second reason is narrower and just as decisive: `AIResponse.content` is a `str` read by every consumer of the framework. Turning it into a union of parts would impose a migration on all of them for a capability two providers offer.

## Providers

| Provider | Endpoint | Models | Extra |
|----------|----------|--------|-------|
| `OpenAIImageProvider` | `/v1/images` (`images.generate`, `images.edit`) | `gpt-image-2.5-flare`, `gpt-image-2.5-sunburst`, `gpt-image-2`, `gpt-image-1.5`, `gpt-image-1`, `gpt-image-1-mini`, `chatgpt-image-latest` | `roomkit[openai]` |
| `GeminiImageProvider` | Interactions API (`interactions.create`) | `gemini-nano-banana-2.1`, `gemini-nano-banana-3`, `gemini-3-pro-image`, `gemini-3.1-flash-image`, `gemini-3.1-flash-lite-image`, `gemini-2.5-flash-image` (deprecated) | `roomkit[gemini]` |
| `XAIImageProvider` | `/v1/images/generations`, edits as JSON on `/v1/images/edits` | `grok-imagine-image-2.0`, `grok-imagine-image` | `roomkit[xai]` |
| `MetaImageProvider` | Meta Model API `/v1/images/generations`, edits as JSON on `/v1/images/edits` | `muse-image-1.0` | `roomkit[meta]` |
| `OpenRouterImageProvider` | OpenRouter Image API (`POST /api/v1/images`) | 40+ aggregated slugs — `google/gemini-3.1-flash-image`, `x-ai/grok-imagine-image-2.0`, `bytedance-seed/seedream-5-0-pro`, `black-forest-labs/flux.2-pro`, … | none |
| `AzureImageProvider` | Azure OpenAI images endpoint | your deployments (`gpt-image-*` behind user-chosen names) | `roomkit[azure]` |
| `MockImageProvider` | — | `mock-image` | none — draws a real 1×1 PNG |

```python
from roomkit.providers.openai import OpenAIImageConfig, OpenAIImageProvider

images = OpenAIImageProvider(
    OpenAIImageConfig(api_key=..., model="gpt-image-2", quality="high")
)
```

```python
from roomkit.providers.gemini import GeminiImageConfig, GeminiImageProvider

images = GeminiImageProvider(
    GeminiImageConfig(api_key=..., model="gemini-nano-banana-2.1")  # the default
)
```

```python
from roomkit.providers.openrouter import OpenRouterImageConfig, OpenRouterImageProvider

images = OpenRouterImageProvider(
    OpenRouterImageConfig(api_key=..., model="x-ai/grok-imagine-image-2.0")
)
```

```python
from roomkit.providers.meta import MetaImageConfig, MetaImageProvider

images = MetaImageProvider(
    MetaImageConfig(api_key=..., reasoning_strength="low")  # one refinement pass, ~10 s
)
```

Meta's generator can search the web, fetch reference images and run code while
it draws, and Meta turns all three on when a request says nothing.
`MetaImageProvider` always sends them **off** unless `MetaImageConfig.tools`
lists them (`"web_search"`, `"image_search"`, `"shell"`) or a call asks through
`ImageOptions.search_types` — a prompt does not leave for the web by default.
Its default format is WebP, and `size` sets the aspect ratio only: the service
draws at its own resolution (`1536x1024` came back 1920x1280, 2026-09-27). It
takes `output_format`, `moderation`, `thinking_level` (`minimal` → one pass,
`high`) and `search_types` per call; no mask.

Connection settings and deployment defaults live on the provider config. OpenAI, Gemini and Meta also support per-request `ImageOptions` through `generate_with_options()`. Existing `generate()` calls keep their shape. Other providers reject unsupported advanced controls before making a request.

## One size string, every vendor

`generate(size=...)` takes `"WIDTHxHEIGHT"` and the provider translates. Gemini and xAI speak aspect ratios and resolution tiers, so those providers reduce the fraction and pick the smallest tier that covers the request. OpenAI validates known model geometry before sending it. OpenRouter and Azure pass pixels through and the vendor judges: OpenAI's `gpt-image-2` takes near-arbitrary geometry (edges in multiples of 16, long edge up to 3840px, ratio up to 3:1) while the `gpt-image-1` series keeps a fixed menu, OpenRouter maps or refuses per routed model, and an Azure deployment name does not say which model's size list applies:

| `size` | Gemini | xAI | OpenAI / OpenRouter / Azure |
|--------|--------|-----|------------------------------|
| `1024x1024` | `1:1`, `1K` | `1:1`, `1k` | verbatim |
| `1536x1024` | `3:2`, `2K` | `3:2`, `2k` | verbatim |
| `1920x1080` | `16:9`, `2K` | `16:9`, `2k` | verbatim |
| `1300x600` | rejected | `19.5:9`, `2k` | verbatim |
| `3840x2160` | `16:9`, `4K` | rejected | verbatim |

A size a provider cannot produce **raises** rather than becoming a different one silently — an image of the wrong geometry is a failure the caller can neither see nor correct. Verbatim pass-through keeps the same property: the vendor's rejection surfaces as an error, never as a substituted geometry.

## Editing

Editing is `generate()` with references, not a second method:

```python
[original] = await images.generate("an origami fox")

[edited] = await images.generate(
    "make the paper blue",
    reference_images=[original.to_image_part()],
)
```

Under the hood the vendors disagree — OpenAI routes to `images.edit` with a multipart upload, Gemini puts the images in the same call's content, xAI wants JSON on a separate `/images/edits` path (its API refuses the SDK's multipart form), OpenRouter takes them as `input_references` on the same request — and each provider absorbs its vendor's split. A provider that cannot edit reports `supports_editing == False` and raises when handed references, rather than quietly generating from the prompt alone; `XAIImageProvider` reads that answer per model off its catalog, since the base `grok-imagine-image` does not edit while its siblings do.

## The data-URI invariant

`ImageResult.data` is **always** a `data:<mime>;base64,<payload>` URI. Never bare base64, never a remote link. That removes the sniffing every consumer would otherwise have to do, and it makes the result immediately usable:

```python
from roomkit.models import MediaContent

await kit.send_event(
    room_id="atelier",
    channel_id="bot",
    content=MediaContent(url=result.data, mime_type=result.mime_type),
    addressed_to=[],   # the picture answers the turn; it does not start a new one
)
```

`MediaContent.url` accepts `data:` URIs, so the generated image enters the room with no conversion step, and `result.to_image_part()` hands it back for the next edit.

!!! warning "Address the injected image to nobody"
    Posting the image with `addressed_to=[]` (RFC §19.3) is what stops the loop: left unaddressed, the media message re-enters as a fresh prompt, the agent draws again, and the room fills up.

## Cost

`ImageResult.usage` is a report of what the call consumed, not a price. How that becomes money is the vendor's business and yours: the OpenAI and Google lineups meter **per token**, with the pixels on their own counter at roughly an order of magnitude above the text rate, while xAI and most of OpenRouter's lineup charge a flat amount per image. RoomKit carries the rates it can state, and `cost_for()` applies them; nothing obliges you to use either.

Because OpenAI and Google meter per token, their counters are disjoint and pricing is a single call:

```python
entry = next(m for m in type(images).available_models() if m.id == images.model_name)
cost = entry.pricing.cost_for(result.usage)   # USD
```

`result.usage` carries `input_tokens`, `input_image_tokens`, `output_tokens` and `output_image_tokens`; each token is counted exactly once, so summing them bills the call once. Where a vendor reports image tokens nested inside a total, the provider subtracts them before reporting.

The catalogs read the vendors' own price lists (verified 2026-08-07; Nano Banana 2.1 on 2026-10-09). Google's advertised per-image figures are that same token rate restated — a 1K image is 1120 output-image tokens, which at `$120`/M is the `$0.134` Nano Banana Pro advertises.

The per-image-billed catalogs — xAI's and OpenRouter's — deliberately carry **no** `pricing`: a flat per-image charge restated per token would be a wrong number rather than a missing one. OpenRouter closes the gap itself by reporting the amount it billed on every response, which the provider surfaces as `result.usage["cost"]` (USD) alongside the token counters; for xAI, read the current per-image amounts from the vendor's pricing page.

## Catalogs are disjoint

`ImageProvider.available_models()` is a separate list from `AIProvider.available_models()`. The two sets never intersect: `gpt-image-2` does not converse, `gpt-5.6-sol` does not draw. Merging them would save no maintenance — the entries are written once either way — while forcing every consumer of the conversational catalog, including anything populating a model picker for a chat agent, to filter out models it can never use.

Entries are still tagged `capabilities=["image_gen", "edit"]`, so a consumer that combines the lists on purpose can tell them apart.

## Testing without a key

`MockImageProvider` returns a real (tiny) PNG, so a consumer's tests exercise the whole path — decode, write, measure — offline:

```python
from roomkit.providers.image import MockImageProvider

images = MockImageProvider(supports_editing=False)   # or a list of your own bytes
[result] = await images.generate("anything")
assert result.decoded().startswith(b"\x89PNG")
assert images.calls == [("anything", None, 1, [])]
```

## End to end

`roomkit-examples/python/media/images/image_generation.py` runs the whole path: an `AIChannel` calls a `generate_image` tool, the tool draws through the `ImageProvider`, and the picture lands in the room as `MediaContent` and on disk as an image file named for its type. It runs with no key at all (mock), and with `OPENAI_API_KEY`, `GEMINI_API_KEY`, `XAI_API_KEY`, `OPENROUTER_API_KEY`, or `AZURE_OPENAI_API_KEY` + `AZURE_OPENAI_ENDPOINT` it draws for real.

## What this is not

Image generation defines no hook triggers and is not a pipeline stage. It is called by a tool handler or an application, and its result enters a room as ordinary message content — which the inbound and broadcast pipelines already govern. Video generation and avatar synthesis are elsewhere; image *understanding* is already covered by multimodal message parts (`AIImagePart`).


## Advanced controls and model capabilities

Use the structured `image` field on an `ImageModelInfo` returned by
`available_models()`. It describes the controls verified on that model's image
endpoint, including allowed values and reference limits. Unknown models have no
inferred capabilities. Verified dated OpenAI aliases resolve to the same entry.

```python
from roomkit import ImageOptions

results = await images.generate_with_options(
    "A cutout of an origami fox",
    options=ImageOptions(quality="high", background="transparent", output_format="webp",
                         output_compression=85),
)
```

For Gemini, use `ImageOptions(aspect_ratio="16:9", image_size="2K")` to request
native geometry. A tier is not an exact pixel count. Do not combine this with
`size`. Flash supports 512, 1K, 2K and 4K; Nano Banana 2.1, the default
model, supports 1K, 2K and 4K and returns JPEG only; Lite supports 1K; Pro
supports 1K, 2K and 4K. Flash and Lite expose `thinking_level="minimal"` or
`"high"` through the Interactions `generation_config`; Nano Banana 2.1 also
takes `"medium"`, its own default when none is sent. Pro has no advertised
thinking control, and Meta's Muse Image takes `minimal` or `high` only.
OpenAI 2.5 adds `xhigh` and `max` quality. Gemini 2.5 Flash Image is marked
deprecated, with its shutdown moved to 2027-03-15 (Google's earliest date).

An OpenAI edit can supply `mask=AIImagePart(...)` alongside ordered
`reference_images`. Masks must be PNG and match the first reference's geometry
as required by the vendor. Gemini continuity uses
`ImageOptions(previous_interaction_id=...)`; authorize the prior interaction in
your application before forwarding its id. Set `store=False` for stateless
Gemini requests, or explicitly choose `store=True` when you want to continue
that interaction later. Omitting `store` preserves the SDK default (stored).
Retention depends on the provider account and configuration; see the
[Interactions storage contract](https://ai.google.dev/gemini-api/docs/interactions-overview).
Keep the same credential identity and check access to prior inputs before reuse.
`GeminiImageProvider.resolve_size(size)` exposes the adapter’s portable-size
conversion for applications that need matching preflight and execution geometry;
it checks the size against Gemini's whole lineup, not the selected model.
A size whose ratio or tier the selected model does not offer is refused before
the call, by its own name (`size '512x512' needs Gemini's 512 tier, which
gemini-3-pro-image does not offer (its tiers: 1K, 2K, 4K)`), never replaced by
another size.

Gemini Flash and Nano Banana 2.1 support `search_types=["web_search",
"image_search"]`; Pro supports web search; Lite supports neither. Result metadata retains response
steps, citations and `search_suggestions`. Applications enabling search must
display the required attribution and suggestions. Search can carry charges
beyond the token counters; preserve the original usage rather than treating an
unmeasured search charge as zero.

See the official [OpenAI Images reference](https://developers.openai.com/api/reference/resources/images/methods/generate),
[image edit reference](https://developers.openai.com/api/reference/resources/images/methods/edit),
and [Gemini image guide](https://ai.google.dev/gemini-api/docs/image-generation)
for the provider constraints verified by this catalogue.

## Partial results, progress and cancellation

```python
from roomkit import ImageAttempt, ImageGenerationError, ImageOptions

async def progress(attempt: ImageAttempt) -> None:
    # Persist a snapshot under attempt.id; updates reuse the same id.
    # Preview results are provisional, not completed images.
    logger.info("Image request %s: %s", attempt.id, attempt.status)

try:
    results = await images.generate_with_options(
        "An origami fox", n=2, on_progress=progress,
    )
except ImageGenerationError as error:
    results = error.results
    # error.attempts includes available usage even without usable pixels.
```

Each vendor call emits `started` followed by `succeeded`, `failed` or `unknown`.
OpenAI `partial_images=0..3` enables streaming; values above zero request previews
emitted with status `preview`. Previews can incur provider charges. The same
attempt id identifies all events for a call. Callback failure preserves the
available outcome in `ImageGenerationError` and never triggers a second call.

Concurrent Gemini calls settle independently. A failed call does not erase a
successful sibling. Cancellation remains `CancelledError`: callbacks preserve
completed outcomes and mark in-flight calls unknown. Local cancellation does not
promise vendor cancellation or a refund. These errors have `retryable=False`;
reconcile the known outcomes before explicitly generating again.

RoomKit never retries a paid generation. A vendor's failed status is marked
`retryable` only where the vendor did not run the generation: 408, 409, 429 and
503. A 500, 502 or 504 may follow a generation the vendor ran and billed, so it
is final; whether to generate again is the host's call. A transport failure is
`retryable` only when the request never left (the client could not connect): a
timeout or a connection lost once the request went out is final, and so is an
image the vendor delivered in a form RoomKit cannot return (Gemini's link),
which was generated and billed.

`ImageAttempt.usage` measures a complete vendor call. OpenAI reports batch usage
once; the first result carries it for compatibility. Do not add attempt usage
and result usage together. `raw_usage` retains the provider's original report,
while metadata excludes inline pixel payloads and credentials. Missing counters
remain absent. Unclassified totals use `unclassified_input_tokens` or
`unclassified_output_tokens`: per-modality pricing cannot be inferred from them.
A catalogue's `cost_for({})` is arithmetic, not proof of a free generation.

Run `roomkit-examples/python/media/images/image_generation_options.py` without a key for its offline path;
select OpenAI or Gemini explicitly to make a paid request.

Every image provider disables SDK retries, so a paid request with an unknown outcome is never
repeated; the image configs take no `max_retries`. The Gemini extra requires `google-genai>=3.2`, whose
Interactions adapter honors the status retry configuration.
