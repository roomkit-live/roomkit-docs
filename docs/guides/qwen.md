# Qwen Provider

Run `uv run --locked --extra providers python -m models.qwen_ai`
from `roomkit-examples/python` after setting up the model and its credentials.
See [migrating Python providers](migrating-providers.md) for older SDK imports.

[Alibaba Cloud Model Studio](https://www.alibabacloud.com/help/en/model-studio/) serves the **Qwen** lineup behind an OpenAI-compatible Chat Completions API. RoomKit's catalog lists `qwen3.7-max`, `qwen3.7-plus`, `qwen3.6-flash` and `qwen3-vl-plus`, with 1M-token context windows on most of the line and image input on all but the flagship.

The native client uses the OpenAI-compatible Chat Completions API for messages, tools and streaming. Configure the endpoint and model with the provider’s own configuration type.

For speech-to-speech sessions, see [Qwen Audio Live](qwen-audio-live.md). For
recognition, synthesis and voice cloning with Qwen Audio 4, see
[STT & TTS Providers](stt-tts-providers.md#qwen-audio-cloud-api-streaming-batch).

From `roomkit-providers` 0.34, the catalog also lists `qwen4-max`, with a
1M-token context window and image input. Qwen 4 models count their reasoning in
`max_tokens`, so `QwenConfig` sets no bound for them by default. Earlier models
keep 1024.

## Install

```bash
python -m pip install roomkit "roomkit-providers>=0.32.0"
```

For local recognition, see [Qwen3 ASR with Sherpa](stt-tts-providers.md#qwen3-asr-local-batch).
The `qwen-tts` extra installs speech synthesis separately.

## Quick start

```python
from roomkit import AIChannel, RoomKit
from roomkit_providers.llm.qwen import Qwen, QwenConfig

provider = Qwen(
    QwenConfig(
        api_key="sk-...",        # from https://bailian.console.aliyun.com
        model="qwen3.7-max",
    )
)

kit = RoomKit()
ai = AIChannel("ai-assistant", provider=provider, system_prompt="You are helpful.")
kit.register_channel(ai)
```

See `roomkit-examples/python/models/qwen_ai.py` for an interactive chat.

## Choosing your endpoint

Model Studio runs several deployments and your key belongs to exactly one. The default is the international endpoint; everything else is a `base_url` override:

| Deployment | `base_url` |
|---|---|
| International (default) | `https://dashscope-intl.aliyuncs.com/compatible-mode/v1` |
| China (Beijing) | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| US (Virginia) | `https://dashscope-us.aliyuncs.com/compatible-mode/v1` |
| Workspace-scoped, any region | `https://{WorkspaceId}.{region}.maas.aliyuncs.com/compatible-mode/v1` |

The workspace form takes its id from the Model Studio console, which is why it cannot be a default — there is no correct value to guess.

## Thinking

Qwen takes a boolean switch plus a **token cap**, both outside the OpenAI schema:

```python
QwenConfig(
    api_key="sk-...",
    model="qwen3.7-plus",
    enable_thinking=True,   # None leaves the model's own default
)
```

Per turn, `AIChannel(thinking_budget=2048)` maps **straight onto** Qwen's `thinking_budget` — this is the one provider where RoomKit's budget is the vendor's parameter rather than an approximation of it. A budget of `0` switches thinking off. The trace comes back in a dedicated field and surfaces as `AIResponse.thinking` (and as `StreamThinkingDelta` while streaming).

!!! note "`reasoning_effort` is not sent"
    The client accepts this field for compatibility. Model Studio accepts it only for the third-party DeepSeek models it also hosts — see the [DeepSeek guide](deepseek.md) for talking to those directly.

## Model discovery

Model Studio's OpenAI-compatible deployment serves `/chat/completions` **and nothing else** — there is no `/v1/models`. `list_models()` therefore returns RoomKit's offline catalog rather than the account's own set, which is also why that catalog carries every id a caller is expected to reach:

```python
for m in await provider.list_models():
    print(m.id, m.context_window, m.supports_vision)
```

An id outside the catalog still works on the wire; it just reports `context_window is None`, and `supports_vision` defaults to `True` so an image is never silently dropped.

## Scope: Qwen, not the gateway

Model Studio also hosts DeepSeek, Kimi, GLM and MiniMax on the same endpoint. This provider is scoped to the Qwen family it is named for — its catalog, prices and thinking switch are Qwen's. Reaching the others through it would work on the wire and report the wrong metadata for every one of them; use their own providers, or `OpenRouter` if a single key across vendors is what you want.

## Pricing

The catalog carries Alibaba's **international list prices**, which is what `ModelPricing.cost_for()` costs a response against.

!!! note "Promotions, regions and tiers"
    Alibaba runs near-permanent limited-time promotions, quotes different rates per deployment (Beijing bills `qwen3.7-max` roughly a third below international), and tiers several models by input length. `ModelPricing` carries one list rate and a single long-context threshold, so `qwen3-vl-plus`, with three bands, reports **no** price rather than one that would understate a long-context bill. Check the [billing page](https://www.alibabacloud.com/help/en/model-studio/billing-for-model-studio) when the figure has to be exact.
