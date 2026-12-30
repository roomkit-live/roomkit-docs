# AI Providers

## Native chat clients

Install both packages with `pip install roomkit "roomkit-providers>=0.31.0"`.
The clients implement `AIProvider`. Import a client and its configuration
from the same module, for example `OpenAI` and `OpenAIConfig`. The client
also accepts the matching RoomKit configuration when migrating an existing app.

```python
import os

from roomkit import AIChannel
from roomkit_providers.llm.openai import OpenAI, OpenAIConfig

provider = OpenAI(OpenAIConfig(api_key=os.environ["OPENAI_API_KEY"], model="gpt-6.2-sol"))
channel = AIChannel("assistant", provider=provider)
```

The application owns the client. Call `await provider.close()` after all
channels using it have stopped. Pass gateway URLs and credentials explicitly.

OpenAI, Azure AI, Cerebras, DeepSeek, Kimi, LiteLLM, Meta, MiniMax,
OpenRouter, Qwen, vLLM and xAI also accept a trusted
`httpx2.AsyncBaseTransport` via `transport=`. The client sends authenticated
requests through it, including retries, streaming and model discovery.
Use a separate transport for each client. Closing the client closes its
transport. A policy can reject a destination by raising `ValueError`.
The client reports a `ProviderError` and never retries over a direct connection.

Run `uv run --locked --extra openai python -m models.openai_outbound_policy`
from `roomkit-examples/python` for an offline example. It applies the same
policy to the native chat and image clients.

| SDK constructor | Native module | Client |
| --- | --- | --- |
| `AnthropicAIProvider` | `roomkit_providers.llm.anthropic` | `Anthropic` |
| `AzureAIProvider` | `roomkit_providers.llm.azure` | `AzureAI` |
| `CerebrasAIProvider` | `roomkit_providers.llm.cerebras` | `Cerebras` |
| `DeepSeekAIProvider` | `roomkit_providers.llm.deepseek` | `DeepSeek` |
| `GeminiAIProvider` | `roomkit_providers.llm.gemini` | `Gemini` |
| `GeminiVertexProvider` | `roomkit_providers.llm.vertex` | `GeminiVertex` |
| `KimiAIProvider` | `roomkit_providers.llm.kimi` | `Kimi` |
| `LiteLLMAIProvider` | `roomkit_providers.llm.litellm` | `LiteLLM` |
| `LlamaCppAIProvider` | `roomkit_providers.llm.llamacpp` | `LlamaCpp` |
| `MetaAIProvider` | `roomkit_providers.llm.meta` | `Meta` |
| `MiniMaxAIProvider` | `roomkit_providers.llm.minimax` | `MiniMax` |
| `MistralAIProvider` | `roomkit_providers.llm.mistral` | `Mistral` |
| `OllamaAIProvider` | `roomkit_providers.llm.ollama` | `Ollama` |
| `OpenAIAIProvider` | `roomkit_providers.llm.openai` | `OpenAI` |
| `OpenRouterAIProvider` | `roomkit_providers.llm.openrouter` | `OpenRouter` |
| `PolarGridAIProvider` | `roomkit_providers.llm.polargrid` | `PolarGrid` |
| `QwenAIProvider` | `roomkit_providers.llm.qwen` | `Qwen` |
| `create_vllm_provider` | `roomkit_providers.llm.vllm` | `VLLM` |
| `XAIAIProvider` | `roomkit_providers.llm.xai` | `XAI` |

### Migrating SDK imports

See the [Python provider migration guide](../guides/migrating-providers.md)
for old and new imports, caller-owned clients and transport options.
Legacy provider exports warn about their future removal.

On the SDK's `main` branch, all 19 constructors in the first column use
RoomKit Providers 0.32.0 or later. Concrete settings also come from
that package, including on legacy SDK paths. Existing applications can keep the named extras or install
`roomkit-providers` separately. On RoomKit 0.126.0, use the direct imports
in the table to select the native clients.

This direct import works without the `openai` package.

```python
import os

from roomkit_providers.llm.openai import OpenAI, OpenAIConfig

provider = OpenAI(
    OpenAIConfig(api_key=os.environ["OPENAI_API_KEY"], model="gpt-6.2-sol")
)
```

Installing a vendor SDK alongside RoomKit leaves chat routing unchanged.
The native client reads its configuration once. Build a new client to change
the model or request settings. Renewable token sources are still called for
each request.

The native package version determines model support and request options.
Model listings preserve the values reported by the client. RoomKit fills
missing metadata from its offline catalog.

- SDK constructors reject gateway settings they cannot honor. Pass an
  explicit `base_url` for OpenAI and Anthropic. Use a Vertex client when
  you need Vertex rather than switching implicitly through the environment.
- The PolarGrid region catalog remains available offline. Call
  `await provider.connected_region()` for the edge selected by the client.
- Voice, image and realtime integrations have their own installation steps.

### Local checks

In [roomkit-examples](https://github.com/roomkit-live/roomkit-examples/tree/main/python/models),
run these from `python/` without an account. Both servers listen on loopback.

```bash
uv run --locked --extra providers python -m models.providers.local_server
uv run --locked --extra providers python -m models.openai_responses_token_source
```

The SDK reference below covers the individual integrations and their optional
dependencies. For new chat integrations use the native imports above.

## SDK reference

::: roomkit.providers.ai.AIProvider

::: roomkit.providers.ai.AIContext

::: roomkit.providers.ai.AIMessage

::: roomkit.providers.ai.AITextPart

::: roomkit.providers.ai.AIImagePart

::: roomkit.providers.ai.AITool

::: roomkit.providers.ai.AIToolCall

::: roomkit.providers.ai.ServedCall

::: roomkit.providers.ai.AIResponse

::: roomkit.providers.ai.FinishReason

A response and a stream's end say why the generation stopped in one closed
vocabulary (RFC §6.7): `stop`, `tool_calls`, `length`, `content_filter`,
`refusal`, `malformed_call`, `unexpected_call` or `error`, or `None` for no
reason the provider knows. A provider maps its vendor's words onto it in its
adapter (Anthropic's `end_turn` is `stop`, Gemini's `MAX_TOKENS` is `length`),
and `AIResponse` and `StreamDone` refuse any other word: the tool loop reads no
vendor's word. See `roomkit-examples/python/agents/ai_finish_reason.py`.

::: roomkit.providers.ai.ModelInfo

::: roomkit.providers.ai.ModelPricing

`ModelPricing` is also exported from the package root. Its rates are finite and
non-negative, its multipliers finite and positive, and `cost_for()` accepts only
non-negative integer token counters. Invalid accounting input raises instead of
producing a negative or non-finite cost.

::: roomkit.providers.ai.MockAIProvider

## Model capability tags

A conversational provider's `list_models()` also lists the speech models its
vendor serves. They carry `transcription` (speech-to-text) or `speech`
(text-to-speech) in `ModelInfo.capabilities`, read from what the vendor
reports or from the model's name, so a model picker can keep them out of a
chat list. A curated catalog's own `capabilities` stay out of a live listing.

::: roomkit.providers.ai.TRANSCRIPTION_CAPABILITY

::: roomkit.providers.ai.SPEECH_CAPABILITY

::: roomkit.providers.ai.speech_tags

::: roomkit.providers.ai.with_speech_tags

## Response schema

`AIContext.response_schema` constrains the answer of `generate()` to a JSON
Schema within a portable subset. See the
[Structured Output guide](../guides/structured-output.md).

::: roomkit.providers.ai.check_portable_schema

::: roomkit.providers.ai.schema_mismatch

::: roomkit.providers.ai.ResponseSchemaError

## Image parts

Every provider turns an `AIImagePart` into what its API takes through one
reader: media type from the header, then the part's `mime_type`, then
`image/png`; a payload an encoder wrapped or left unpadded is repaired; a
corrupt one is refused before the request leaves, as a non-retryable
`ProviderError` that names the cause.

::: roomkit.providers.ai.image_part_payload

::: roomkit.providers.ai.image_part_base64

::: roomkit.providers.ai.image_part_uri

## Handing the loop a tool call

Every provider hands the tool loop the same thing for the same call (RFC
§6.4): arguments as a mapping, never an error; an id no other call of the
response carries; and `partial=True` on a call whose arguments do not read as
an object, which the loop answers without running it, whatever stop reason
the response gave. The model reads why: `garbled=True` says the model wrote
the arguments unreadable; a partial call that is not garbled was cut (the
output cap or the context window, a content filter or a refusal, a stream that
stopped without a stop reason). Only a response's last call can be cut: a call
another followed was closed by it.
A custom provider builds its calls through these rules rather than its own.
A realtime provider hands `on_tool_call` the result of `readable_arguments`:
the mapping, or the model's text for a call whose arguments do not read, which
the channel refuses (RFC §12.4). A provider whose wire says whether the
response cut a call reads it with `realtime_call_arguments` instead, which
marks a call the cut stopped as `CutArguments` (RFC §6.4).

::: roomkit.providers.ai.tool_arguments

::: roomkit.providers.ai.readable_arguments

::: roomkit.providers.ai.realtime_call_arguments

::: roomkit.providers.ai.CutArguments

::: roomkit.providers.ai.unreadable_arguments

::: roomkit.providers.ai.call_partial

::: roomkit.providers.ai.call_cut

::: roomkit.providers.ai.call_garbled

::: roomkit.providers.ai.CallIds

::: roomkit.providers.ai.partial_call_error

::: roomkit.providers.ai.tool_call_of

## Declaring tools

A provider declares the turn's tools in its vendor's format (RFC §6.7). A
tool without parameters is declared as an object with none, which every
vendor accepts: Anthropic refuses an empty map, and Anthropic and Mistral a
declaration without a schema. Tool names differ by vendor, so a provider
checks its vendor's rule before the request and raises a `ProviderError`
naming the tool and the rule; a provider in front of a server it does not
know (a custom URL: `base_url`, Mistral's `server_url`) checks none.

::: roomkit.providers.ai.declared_parameters

::: roomkit.providers.ai.chat_tool_declarations

::: roomkit.providers.ai.ToolNameRule

## Rendering a conversation as Chat Completions messages

OpenAI and its derivatives, Mistral and PolarGrid render a conversation
through one builder. What a provider renders differently is its
`ChatDialect`: the message field a vendor reads a model's earlier reasoning
from (Cerebras's `reasoning`, DeepSeek's `reasoning_content`; without one none
is sent), whether a tool message names its tool, whether text goes flat. A derivative of
`OpenAIAIProvider` whose service renders differently sets `_chat_dialect`.

::: roomkit.providers.ai.ChatDialect

::: roomkit.providers.ai.chat_messages

::: roomkit.providers.ai.is_truncation

## Explicit models and modern request profiling

`model=` is required by both `OpenAIConfig` and `AnthropicConfig`, so a RoomKit
upgrade cannot silently change cost, latency, or model behavior. For the model
the caller selects, `OpenAIConfig` profiles first-party `gpt-5`/o-series models
to use `max_completion_tokens` and omit a custom temperature.
`AnthropicConfig` profiles modern Claude reasoning models to use adaptive
thinking and omit temperature. This prevents selected modern model ids from
being paired with parameters those models reject.

Explicit compatibility flags always win. A custom `base_url` also keeps the
conservative legacy defaults, since OpenAI-compatible and Anthropic-compatible
proxies may implement the older request shape.

The OpenAI provider uses Chat Completions. On OpenAI's own endpoint, what a
turn carrying function tools sends of `reasoning_effort` comes from the model
catalogue: the turn's effort for the reasoning models before GPT-5.4, and
`"none"` explicitly from GPT-5.4 on, where it is the only value accepted
alongside tools and leaving it out answers 400 on the models that default
higher. A model the catalogue does not tag, a custom `base_url` and Azure send
none on such a turn, and log one warning per provider when an effort is left
out, unless `supports_reasoning_effort_with_tools` on the config says whether
the server takes it there; a model the catalogue tags follows its tag whatever
the field says. Tool-free turns use the turn's effort, else
`OpenAIConfig.reasoning_effort`, else the model default. See
[Reasoning settings on a turn with tools](../guides/ai-thinking.md#reasoning-settings-on-a-turn-with-tools).

The catalogue also says what Chat Completions refuses a model, and the
request fails before it is sent, with a non-retryable `ProviderError`: GPT-6
Astra and GPT-6.1 Sol take no function tools there (the Responses API
serves them with tools), and the `-pro` models are not chat models there. A
custom `base_url` leaves it to the server.

## Per-Room AI Configuration

AI channel settings can be overridden per-room using binding metadata:

```python
# Default AI channel
ai = AIChannel("ai", provider=anthropic, system_prompt="Default assistant")
kit.register_channel(ai)

# Override per room
kit.attach_channel(room_id, "ai", metadata={
    "system_prompt": "You are a customer support agent for Acme Corp.",
    "temperature": 0.3,  # More deterministic
    "max_tokens": 2048,
})
```

### Silent Observer Pattern (Meeting Notes)

```python
# Attach AI as note-taker
kit.attach_channel(meeting_room_id, "ai", metadata={
    "system_prompt": """You are a meeting note-taker.
    Listen to the conversation silently.
    When someone says 'meeting ended', compile and send a summary.""",
})

# Mute so AI listens but doesn't respond
await kit.mute(meeting_room_id, "ai")

# Later, unmute to let AI send summary
await kit.unmute(meeting_room_id, "ai")
```

## Tools/Function Calling

Tools can be passed via binding metadata for function calling:

```python
kit.attach_channel(room_id, "ai", metadata={
    "tools": [
        {
            "name": "search_knowledge_base",
            "description": "Search the company knowledge base",
            "parameters": {
                "type": "object",
                "properties": {
                    "query": {"type": "string"}
                },
                "required": ["query"]
            }
        }
    ]
})
```

Tool calls are returned in `AIResponse.tool_calls`:

```python
response = await provider.generate(context)
for tool_call in response.tool_calls:
    print(f"Tool: {tool_call.name}, Args: {tool_call.arguments}")
```

## Gemini Provider

::: roomkit.providers.gemini.GeminiAIProvider

::: roomkit.providers.gemini.GeminiConfig

::: roomkit.providers.gemini.GeminiVertexProvider

::: roomkit.providers.gemini.GeminiVertexConfig

### Usage

```python
from roomkit_providers.llm.gemini import Gemini, GeminiConfig

config = GeminiConfig(api_key="your-api-key")
provider = Gemini(config)

# Use with AIChannel
ai_channel = AIChannel("ai", provider=provider)
```

Install `roomkit` and `roomkit-providers>=0.32.0`.

A tool result whose call was refused, failed, blocked, served by nothing or
cancelled goes to Gemini (and Vertex) under the `error` key of its function
response, any other under `result`; the text the model reads is the same
either way. Gemini Live does not flag it yet.

### Schema Cleaning

Gemini rejects extra JSON Schema fields common in MCP/OpenAPI tool definitions. RoomKit auto-cleans schemas when building `FunctionDeclaration` objects; nothing is to call.

## Meta Muse Provider

::: roomkit.providers.meta.MetaAIProvider

::: roomkit.providers.meta.MetaConfig

Muse Spark, Wonder and Ember cannot turn reasoning off: `reasoning_effort="none"` is sent as
`"minimal"`. See the [Meta Model API guide](../guides/meta.md).

## vLLM Provider (Local LLM)

::: roomkit.providers.vllm.VLLMConfig

::: roomkit.providers.vllm.create_vllm_provider

### Usage

```python
from roomkit_providers.llm.vllm import VLLM, VLLMConfig
from roomkit.channels import AIChannel

# Configure connection to a local vLLM server
config = VLLMConfig(
    model="meta-llama/Llama-3.1-8B-Instruct",
    base_url="http://localhost:8000/v1",
)

provider = VLLM(config)

# Use with AIChannel like any other AI provider
ai_channel = AIChannel("ai", provider=provider)
```

Install `roomkit` and `roomkit-providers>=0.32.0`.

## llama.cpp Provider (Local LLM, nothing to run beside it)

RoomKit downloads the llama.cpp build for the machine and the model, runs
`llama-server`, and stops it on `close()`. See the
[llama.cpp guide](../guides/llamacpp.md).

::: roomkit.providers.llamacpp.LlamaCppConfig

::: roomkit.providers.llamacpp.LlamaCppAIProvider

### Usage

```python
from roomkit_providers.llm.llamacpp import LlamaCpp, LlamaCppConfig

provider = LlamaCpp(
    LlamaCppConfig(model="unsloth/Qwen3-4B-Instruct-2507-GGUF:Q4_K_M")
)
await provider.start()  # optional: load the model before the first request
```

Install `roomkit` and `roomkit-providers>=0.32.0`.

## Anthropic Provider

For new applications, install `roomkit` and `roomkit-providers>=0.32.0`.
The native client implements RoomKit's `AIProvider`. Pass it to an
`AIChannel` and close it when the application has finished using it.

```python
import os

from roomkit import AIChannel
from roomkit_providers.llm.anthropic import Anthropic, AnthropicConfig

config = AnthropicConfig(api_key=os.environ["ANTHROPIC_API_KEY"], model="claude-opus-5")
provider = Anthropic(config)
channel = AIChannel("assistant", provider=provider)
```

The native client reads the key and endpoint from the configuration.
Set `base_url` explicitly when using a gateway. From `roomkit-examples/python`,
run `uv run --locked --extra providers python -m models.anthropic_ai` with
`ANTHROPIC_API_KEY` set. For a local demonstration with a simulated Messages
endpoint and a tool call, run
`uv run --locked --extra providers python -m agents.providers.anthropic_agent`.

### SDK compatibility

::: roomkit.providers.anthropic.AnthropicAIProvider

::: roomkit.providers.anthropic.AnthropicConfig

The curated catalog includes `claude-fable-5-2`: a 1,000,000-token context window,
image input, deferred tools and always-on adaptive thinking. Its rates are
$8 / $40 per million input/output tokens, $0.20 for cache reads and $10 for
five-minute cache writes ([Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing),
verified 2026-11-09). A turn requesting no reasoning uses its lowest effort, `low`.

A tool result whose call was refused, failed, blocked, served by nothing or
cancelled goes to Anthropic with `is_error` set on its `tool_result` block;
the text the model reads is the same as on any other provider.

#### Usage

```python
from roomkit_providers.llm.anthropic import Anthropic, AnthropicConfig
from roomkit.channels import AIChannel

config = AnthropicConfig(api_key="your-api-key", model="claude-opus-5")
provider = Anthropic(config)

ai_channel = AIChannel("ai", provider=provider)
```

#### Per-request credentials

The configured key remains the default. In a multi-tenant host where a caller
uses their own Anthropic subscription, a `BEFORE_AI_GENERATION` hook can select
that credential for one turn without rebuilding the shared provider:

```python
from roomkit import HookResult, HookTrigger
from roomkit.providers.ai import API_KEY_METADATA_KEY

@kit.hook(HookTrigger.BEFORE_AI_GENERATION)
async def select_anthropic_key(event, ctx):
    key = await tenant_secrets.anthropic_key(ctx.room.metadata["tenant_id"])
    event.ai_context.metadata[API_KEY_METADATA_KEY] = key
    return HookResult.allow()
```

RoomKit stores the value as a Pydantic secret, so rendering or serializing the
context redacts it. An absent, empty, or non-string value — or one equal to the
configured key — falls back to `AnthropicConfig.api_key` and its shared client.

Per-key clients are cached in a pool bounded by a soft limit: only entries whose
last turn has finished are evicted and closed. A burst of distinct credentials
may hold the pool briefly above that limit, and it trims itself as those turns
end, because closing a client underneath an in-flight stream would break a
response that has nothing to do with the new caller.

Install `roomkit` and `roomkit-providers>=0.32.0`.

## OpenAI Provider

::: roomkit.providers.openai.OpenAIAIProvider

::: roomkit.providers.openai.OpenAIConfig

### Usage

```python
from roomkit_providers.llm.openai import OpenAI, OpenAIConfig
from roomkit.channels import AIChannel

config = OpenAIConfig(api_key="your-api-key", model="gpt-5.6-sol")
provider = OpenAI(config)

ai_channel = AIChannel("ai", provider=provider)
```

Install `roomkit` and `roomkit-providers>=0.32.0`.

## MiniMax Provider

::: roomkit.providers.minimax.MiniMaxAIProvider

::: roomkit.providers.minimax.MiniMaxConfig

Install with `pip install "roomkit[minimax]"`. See the [MiniMax guide](../guides/minimax.md).

## Kimi Provider

::: roomkit.providers.kimi.KimiAIProvider

::: roomkit.providers.kimi.KimiConfig

Install with `pip install "roomkit[kimi]"`. See the [Kimi guide](../guides/kimi.md).

## Cerebras Provider

::: roomkit.providers.cerebras.CerebrasAIProvider

::: roomkit.providers.cerebras.CerebrasConfig

Install with `pip install "roomkit[cerebras]"`. The provider uses the shared
OpenAI-compatible async transport and supports text, streaming, reasoning,
function calls and image input on vision-capable models.

```python
import os

from roomkit import AIChannel
from roomkit_providers.llm.cerebras import Cerebras, CerebrasConfig

provider = Cerebras(CerebrasConfig(
    api_key=os.environ["CEREBRAS_API_KEY"],
    model="gpt-oss-120b",
    reasoning_effort="low",
))
ai = AIChannel("assistant", provider=provider)
```

Choose `model` explicitly. `await provider.list_models()` queries the models
available to the account; `CerebrasAIProvider.available_models()` supplies
offline capabilities, context limits and dated prices. The snapshot includes
GPT OSS 120B, Qwen 3.8 27B and Gemma 4 31B; Gemma may require a dedicated
endpoint. Qwen uses a conservative 65,536-token limit covering the trial tier.
Its model card advertises a larger window on paid tiers. Unknown model ids
remain usable, with unknown context size and vision disabled.

`reasoning_effort` remains active when tools are supplied; a per-turn
`AIContext.reasoning_effort` overrides the provider setting. GPT OSS accepts
`low`, `medium` or `high`. Qwen 3.8 also accepts `none` to disable reasoning.
`thinking_budget` is not translated into an effort level. Available values
depend on the selected model, as described in the
[Cerebras reasoning guide](https://inference-docs.cerebras.ai/capabilities/reasoning).

`reasoning_format="parsed"` is the default, keeping thinking separate from
answer text. Historical `AIThinkingPart` values are sent in the assistant's
`reasoning` field, including across tool rounds. `clear_thinking` is optional
and should only be set for a model supporting it. Selecting `raw` can mix
reasoning into visible text; GPT OSS supplies no separator in that mode.

The output cap uses `max_completion_tokens`. Token usage is collected from
Cerebras's final streaming chunk without requesting `stream_options`.
Cache reads are reported separately and priced at the ordinary input rate.
Errors and latency metrics identify the provider as `cerebras`; SDK retries
default to zero so RoomKit's retry policy remains in control.

See `roomkit-examples/python/models/cerebras_ai.py` for a complete conversation.

## Mistral Provider

::: roomkit.providers.mistral.MistralAIProvider

::: roomkit.providers.mistral.MistralConfig

With the SDK on `main`, install `roomkit[mistral]` for chat. Install `mistralai`
separately if your own application imports it. Voxtral speech uses
`roomkit[mistral-voice]` independently.

```python
import os

from roomkit import AIChannel
from roomkit_providers.llm.mistral import Mistral, MistralConfig

config = MistralConfig(api_key=os.environ["MISTRAL_API_KEY"])
ai_channel = AIChannel("ai", provider=Mistral(config))
```

During migration, the deprecated imports for `MistralAIProvider` and
`MistralConfig` from `roomkit.providers.mistral` still work. The offline
`MistralAIProvider.available_models()` catalog uses the native package
without a key or network connection. A failed live `list_models()` call raises `ProviderError`.

## Azure Provider

::: roomkit.providers.azure.AzureAIProvider

::: roomkit.providers.azure.AzureAIConfig

### Usage

```python
from roomkit_providers.llm.azure import AzureAIConfig, AzureAI
from roomkit.channels import AIChannel

config = AzureAIConfig(
    azure_endpoint="https://your-resource.openai.azure.com/",
    api_key="your-api-key",
    model="your-deployment-name",
)
provider = AzureAI(config)

ai_channel = AIChannel("ai", provider=provider)
```

Install `roomkit` and `roomkit-providers>=0.32.0`.

## Ollama Provider (Local / Cloud LLM)

Native provider for [Ollama](https://ollama.com). Calls `/api/chat` directly, so
the `think` parameter and streamed reasoning work without `<think>` tag parsing.
See [AI Thinking — Native Ollama provider](../guides/ai-thinking.md#native-ollama-provider-authentication)
for thinking, authentication, and sampling options (`temperature`, `num_ctx`,
`top_p`, `top_k`, `min_p`, `keep_alive`).

::: roomkit.providers.ollama.OllamaAIProvider

::: roomkit.providers.ollama.OllamaConfig

### Usage

With the SDK on `main`, run `pip install "roomkit[ollama]"` for the native client.
For a new application, use the provider package directly.

```python
from roomkit import AIChannel
from roomkit_providers.llm.ollama import Ollama, OllamaConfig

config = OllamaConfig(host="http://localhost:11434", model="llama3.2")
provider = Ollama(config)
ai_channel = AIChannel("ai", provider=provider)
```

During migration, the deprecated imports for `OllamaAIProvider` and
`OllamaConfig` from `roomkit.providers.ollama` still work. The offline catalog is
provided by the native package. Calling `list_models()` queries
the server. Handle a failed listing with `ProviderError`, just like a failed
generation. Applications importing `ollama` themselves need to install it
separately.

The native client sends nested tool parameters, including `properties`,
`required` and `anyOf`, directly to Ollama. The server can drop `$ref`
and constraints such as `minLength`, so spell them out in tool descriptions.

## Streaming

::: roomkit.providers.ai.StreamEvent

::: roomkit.providers.ai.StreamTextDelta

::: roomkit.providers.ai.StreamThinkingDelta

::: roomkit.providers.ai.StreamToolCall

::: roomkit.providers.ai.StreamDone

## Response Parts

::: roomkit.providers.ai.AIThinkingPart

::: roomkit.providers.ai.AIToolCallPart

::: roomkit.providers.ai.AIToolResultPart

::: roomkit.providers.ai.ProviderError
