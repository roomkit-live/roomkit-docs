# OpenRouter Provider

Run `uv run --locked --extra providers python -m models.openrouter_ai`
from `roomkit-examples/python` after setting up the model and its credentials.
See [migrating Python providers](migrating-providers.md) for older SDK imports.

[OpenRouter](https://openrouter.ai) is an aggregator that exposes **300+ models** from Anthropic, OpenAI, Google, Meta, DeepSeek, Mistral, xAI, Qwen, and more — all behind a **single API key** and the OpenAI-compatible Chat Completions API. Use it to switch models (or providers) by changing one slug, without managing a key per vendor.

The native client uses the OpenAI-compatible Chat Completions API for messages, tools and streaming. Configure the endpoint and model with the provider’s own configuration type.

## Install

```bash
python -m pip install roomkit "roomkit-providers>=0.32.0"
```

## Quick start

```python
from roomkit import AIChannel, RoomKit
from roomkit_providers.llm.openrouter import OpenRouter, OpenRouterConfig

provider = OpenRouter(
    OpenRouterConfig(
        api_key="sk-or-...",                     # from https://openrouter.ai/keys
        model="anthropic/claude-sonnet-5",       # any OpenRouter slug
    )
)

kit = RoomKit()
ai = AIChannel("ai-assistant", provider=provider, system_prompt="You are helpful.")
kit.register_channel(ai)
```

The `model` field is **required** — choosing the model is the whole point of OpenRouter. Pass any slug from the [models list](https://openrouter.ai/models), e.g. `openai/gpt-5.5`, `google/gemini-3.6-flash`, `deepseek/deepseek-v4-pro`, or `x-ai/grok-4.20`.

## App attribution (optional)

OpenRouter can surface your app on its leaderboards and analytics. Set `site_url` (sent as the `HTTP-Referer` header) and `app_name` (sent as `X-Title`):

```python
OpenRouterConfig(
    api_key="sk-or-...",
    model="openai/gpt-5.5",
    site_url="https://github.com/your-org/your-app",  # creates the app page
    app_name="My RoomKit App",                        # display name in rankings
)
```

Both are omitted from requests when left unset. `X-Title` only creates an app page when paired with `site_url`.

## Listing models

OpenRouter's catalog is large and moves fast, so model discovery is a first-class feature. Two entry points, inherited from every RoomKit AI provider:

```python
# Offline, curated snapshot — a classmethod, so no key, network, or SDK needed.
for m in OpenRouter.available_models():
    print(m.id, m.display_name, m.context_window, m.supports_vision)

# Live — every model OpenRouter exposes right now, with rich metadata.
provider = OpenRouter(OpenRouterConfig(api_key="sk-or-...", model="openai/gpt-5.5"))
models = await provider.list_models()          # 300+ ModelInfo entries
print(len(models))
for m in models:
    print(m.id, m.context_window, m.supports_vision)
await provider.close()
```

- **`available_models()`** returns a small, hand-maintained slice of current flagships (sourced from the live endpoint). Use it to discover sensible defaults without a key.
- **`list_models()`** is **authoritative**: it reads OpenRouter's `/models` endpoint and maps each entry's id, display name, `context_length`, and vision support (from `architecture.input_modalities`). Curated metadata backfills anything the endpoint leaves blank.

From `roomkit-examples/python`, run
`uv run --locked --extra providers python -m models.list_models` to compare
the catalogs in `roomkit-providers`. Set `OPENROUTER_API_KEY` for a live
OpenRouter listing. The example also contacts OpenAI if `OPENAI_API_KEY`
is set. Unset both keys to stay offline. For an interactive chat, see
`roomkit-examples/python/models/openrouter_ai.py`.

## Thinking / reasoning

OpenRouter exposes a **unified `reasoning` parameter** that normalises thinking tokens across every upstream provider, so a reasoning trace comes back whether you route to Claude, GPT, Gemini, or DeepSeek. The provider requests it automatically based on the channel's `thinking_budget` and the config's `reasoning_effort`:

```python
from roomkit import AIChannel

ai = AIChannel(
    "assistant",
    provider=OpenRouter(OpenRouterConfig(
        api_key="sk-or-...",
        model="anthropic/claude-sonnet-5",
        reasoning_effort="high",     # used when thinking_budget is None
    )),
    thinking_budget=4096,            # >0 → reasoning on (max_tokens cap); 0 → off
)
```

| Turn | Request sent to OpenRouter |
|------|----------------------------|
| `thinking_budget=0`, `enable_thinking=False` or `reasoning_effort="none"` | `reasoning: {enabled: false}` — thinking off |
| `thinking_budget > 0` | `reasoning: {max_tokens: <budget>}` — Anthropic-style cap |
| otherwise, a `reasoning_effort` (the turn's, else the configured one) | `reasoning: {effort: <reasoning_effort>}` |
| otherwise, `enable_thinking=True` | `reasoning: {enabled: true}` |
| nothing set | omitted (the model decides) |

The reasoning trace streams as `StreamThinkingDelta` events, so a `CLIChannel(show_thinking=True)` renders it inline (💭) above the answer — see `roomkit-examples/python/models/openrouter_ai.py`. A tool-call turn carries the same `reasoning` object as any other: every upstream of the curated catalogue (Claude, GPT, Gemini, Grok, DeepSeek, Qwen, Mistral) took it across tool rounds, measured with a round's reasoning still sent as text, which now stays out of the next round's request. The turn's `reasoning_effort` outranks the configured one.

!!! note "Streaming vs non-streaming"
    Both paths surface the trace: the streaming one as `StreamThinkingDelta` events, a non-streaming `generate()` on `AIResponse.thinking`, read from OpenRouter's `message.reasoning` field.

## How it works

| Aspect | Behaviour |
|--------|-----------|
| Transport | OpenAI Chat Completions API at `https://openrouter.ai/api/v1` |
| Config | Pass `OpenRouterConfig` from the same module as the client. |
| Streaming & tools | Supports the OpenAI-compatible stream format, including `<think>` / `reasoning_content` handling |
| Telemetry | Errors and TTFB metrics are tagged `provider="openrouter"` |

To target a self-hosted OpenRouter-compatible proxy, override `base_url`.
