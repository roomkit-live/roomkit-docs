# AI Tool Calling

Run Python examples from [`roomkit-examples/python/`](https://github.com/roomkit-live/roomkit-examples/tree/main/python).

RoomKit supports AI tool calling (function calling) with per-room tool definitions, streaming tool loops, access control via tool policies, and MCP integration. This guide covers the full tool calling system.

## Quick Start

The recommended way to define tools is with the **Tool protocol** — each tool bundles its JSON schema definition with its handler in a single object. Pass tool objects directly to `AIChannel(tools=[...])` and definitions + handlers are extracted automatically:

```python
from __future__ import annotations

import json

from roomkit import ChannelCategory, RoomKit, Tool
from roomkit.channels import AIChannel
from roomkit.providers.anthropic import AnthropicAIProvider, AnthropicConfig


class GetWeatherTool:
    """Implements the Tool protocol: definition + handler."""

    @property
    def definition(self) -> dict:
        return {
            "name": "get_weather",
            "description": "Get current weather for a city",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {"type": "string", "description": "City name"},
                    "units": {"type": "string", "enum": ["celsius", "fahrenheit"]},
                },
                "required": ["city"],
            },
        }

    async def handler(self, name: str, arguments: dict) -> str:
        city = arguments["city"]
        return json.dumps({"temp": 22, "condition": "sunny", "city": city})


kit = RoomKit()
ai = AIChannel(
    "ai-assistant",
    provider=AnthropicAIProvider(AnthropicConfig(api_key="...", model="claude-opus-5")),
    system_prompt="You are a helpful assistant.",
    tools=[GetWeatherTool()],
)
kit.register_channel(ai)

await kit.attach_channel("room-1", "ai-assistant", category=ChannelCategory.INTELLIGENCE)
```

No separate `tool_handler` or binding metadata `"tools"` list needed — the channel extracts both from the tool objects. When multiple tools are passed, their handlers are composed automatically with first-match-wins dispatch.

## Defining Tools

### AITool Model

```python
from roomkit.providers.ai import AITool

tool = AITool(
    name="get_weather",
    description="Get current weather for a city",
    parameters={
        "type": "object",
        "properties": {
            "city": {"type": "string", "description": "City name"},
            "units": {"type": "string", "enum": ["celsius", "fahrenheit"]},
        },
        "required": ["city"],
    },
)
```

A tool's name has to suit the providers it reaches. `AITool` refuses a name
no vendor accepts: an empty one, or one with a character other than a letter,
a digit, `_`, `.`, `:` or `-`. Each provider checks its own vendor's rule when
it declares the turn's tools and raises a `ProviderError` naming the tool
before the request, rather than letting the vendor reject the turn:

| Provider | Tool names it accepts |
|---|---|
| OpenAI (its own endpoint), Anthropic | `[A-Za-z0-9_-]{1,128}` |
| Gemini | `[A-Za-z_][A-Za-z0-9_.:-]{0,127}`: a dot and a colon, no leading digit |
| Mistral | `[A-Za-z0-9_.-]+`: a dot, no colon |
| A server behind a custom URL (`base_url`, Mistral's `server_url`) | not checked: the server decides |

A realtime provider checks the same way when it declares a session's tools, at
connection and at every reconfiguration. Where the endpoint hands the tools to
another model, the rule is that model's vendor's (measured 2026-10-02):

| Realtime provider | Tool names it accepts |
|---|---|
| OpenAI Realtime and GPT-Live with `HostedReasoning`, each on its own endpoint | `[A-Za-z0-9_-]{1,128}` |
| Deepgram | its think provider's: `open_ai` and `anthropic` as above, `google` as Gemini; any other, or a `think_endpoint`, not checked |
| Gemini Live | as Gemini |
| xAI | not checked: it accepts any name |
| GPT-Live with `IntegratorReasoning`, ElevenLabs | not checked here: the reasoning backend's provider, or the agent's own configuration, decides |

So an MCP tool named `files.read` works on Gemini and Mistral and is refused
up front on OpenAI and Anthropic. A tool without parameters (`parameters={}`
or none) is declared as an object with no properties, which every provider
accepts, and a schema whose root has no `type` is declared an object's:
Anthropic and OpenAI refuse it untyped.

### As Dicts in Binding Metadata

Tools can also be defined as plain dicts in channel binding metadata — they are automatically converted to `AITool` instances:

```python
await kit.attach_channel("room-1", "ai-assistant", metadata={
    "tools": [
        {"name": "search", "description": "Search the knowledge base", "parameters": {...}},
        {"name": "create_ticket", "description": "Create a support ticket", "parameters": {...}},
    ],
})
```

### Hub Tools and Hoisted Arguments

A *hub tool* declares one tool per domain behind an `{action, params}` signature:

```python
BOARDS_TOOL = {
    "name": "boards",
    "description": "Board operations.",
    "parameters": {
        "type": "object",
        "additionalProperties": False,
        "properties": {"action": {"type": "string"}, "params": {"type": "object"}},
        "required": ["action"],
    },
}
```

Models trained mostly on flat schemas (one tool = its arguments) routinely
*hoist* the inner keys one level up — the smaller the model, the more often:

```json
{"action": "list_columns", "board_id": "board-1"}
```

The schema is closed, so the argument gate would refuse `board_id` and the turn
would be spent on an error the model can only fix by re-issuing the call.
RoomKit folds the call back into shape instead, before validation, on both the
AI and realtime voice channels — the handler receives
`{"action": "list_columns", "params": {"board_id": "board-1"}}` and the round
does real work. Each fold is logged at INFO with the tool and the model id, so
the frequency of the case stays measurable per model.

The repair is deliberately narrow. It applies only when the schema closed
itself, declares a `params` property of type `object` **that declares no
properties of its own**, and carries at least one undeclared root key — and only
when `params` is absent or empty:

| Call | Outcome |
|------|---------|
| `{"action": "x", "board_id": "1"}` | folded into `params` |
| `{"action": "x", "params": {}, "board_id": "1"}` | folded into `params` |
| `{"action": "x", "params": {"a": 1}, "board_id": "1"}` | **refused** — both forms at once is ambiguous; the error says to pass every argument inside `params` |
| `{"city": "Laval", "units": "metric"}` on a flat tool | **refused** — no container to fold into, so an unknown argument stays an error |
| `{"titel": "Q3"}` on a tool whose `params` declares its own properties | **refused** by name — that `params` is an options object, not a hub container |
| any call against a schema without `additionalProperties: false` | untouched — undeclared root keys are already legal there |

The shape condition matters as much as the name, because `params` is an ordinary
name for an ordinary options object:

```python
"properties": {
    "title": {"type": "string"},
    "params": {"type": "object", "properties": {"width": {"type": "integer"}}},
}
```

A hub container **cannot** declare its properties — its shape varies with
`action` — so a declared shape means the tool is not a hub. Folding into it
would move a misspelt *root* property (`titel`) inside the container, where the
gate cannot see it: validation does not recurse into nested objects. The call
would then reach the tool with a bogus key and no title. Left alone, the same
call is refused as `unknown argument 'titel' (this tool accepts: params, title)`
— which is the one thing the model can act on.

Arguments rewritten by a `BEFORE_TOOL_USE` hook are validated but never folded:
a flat payload out of a hook is that hook's bug, and naming it beats reshaping
it silently.

Opening the schema (`additionalProperties: true`) would make the error go away
too — and make a genuine typo silent, handing the tool an argument nobody
reads. The schema stays closed.

## Tool Handlers (Advanced)

For most use cases, the `Tool` protocol (shown above) is the recommended approach. The `tool_handler` parameter is available for advanced scenarios: MCP integration, custom auditing/logging wrappers, or dynamic dispatch logic that doesn't fit the per-tool-object model.

A tool handler is an async function that receives the tool name and arguments, and returns a string result:

```python
from __future__ import annotations

import json

from roomkit import UnservedToolCallError


async def my_handler(name: str, arguments: dict) -> str:
    if name == "get_weather":
        city = arguments["city"]
        # Call your weather API
        return json.dumps({"temp": 22, "condition": "sunny"})
    if name == "search":
        query = arguments["query"]
        # Search your knowledge base
        return json.dumps({"results": ["result1", "result2"]})
    raise UnservedToolCallError(f"{name} is not mine")  # not this handler's tool


ai = AIChannel("ai", provider=provider, tool_handler=my_handler)
```

When both `tools` and `tool_handler` are provided, the channel merges them — Tool object handlers are tried first, then the explicit `tool_handler`.

`channel.tool_handler` is this handler, the host's: reading it returns it, and
assigning it replaces it alone. The tools the channel serves itself (skills,
Tool Search, `read_stored_result`, the planner, the sandbox) and the ones
orchestration sets up (a handoff, a delegation, a strategy's tools) are served
before it, whatever it is.

### One tool per name

A name is served by one tool in a room, so a tool given under a name the
channel already has is refused when it is given (RFC §21.1):

- two tools of the host under one name raise `ValueError` when they are given
  (an `AIChannel` or a `RealtimeVoiceChannel` at construction, a realtime
  `configure(tools=)`, a conference's `ConferenceRealtimeConfig`): composing two
  MCP servers that both expose `search` would otherwise declare one server's
  schema for a call the other serves;
- `setup_handoff`, `setup_delegation` or a strategy setting a tool up under a
  name one of the host's tools carries raise `roomkit.ToolNameCollisionError` (a
  `ValueError`): rename one of them. The same strategy installed again in a room
  replaces its own tools, and an install that sets up several tools sets up all
  of them or none.

A tool that arrives with the turn (binding metadata, a `config_provider`, a
`BEFORE_AI_GENERATION` hook) comes too late to be refused: under a name the
channel or orchestration serves it is left out, with a warning, and a name it
gives twice is declared once, with the later definition.

A handler answers with text, or with a list of content parts (text and images)
for a multimodal result. Anything else it returns (a dict, a list of values, a
number, `None`) reaches the model as its JSON serialization, the same on
`AIChannel` and `RealtimeVoiceChannel`: `{"ok": True}` reads as `{"ok": true}`
and `None` as `null`. A result an `ON_TOOL_CALL` hook supplies in its place is
read the same way.

The pre-execution gates — the declared-catalogue check, the tool policy, skill
gating, argument validation against the declared schema, and the
`BEFORE_TOOL_USE` hook, in that order — are a property of the channel, not of
the handler. They run before the call is routed, so a tool served by an
`ON_TOOL_CALL` hook on a `RealtimeVoiceChannel` with no `tool_handler` is gated
exactly like one served by a handler. Access comes before the arguments: a tool
the policy denies is refused without its arguments being read, so its refusal
never names what its schema requires.

A refusal reads the same text for the same cause on every door — an
`AIChannel` turn, a reasoning backend's turn, a `RealtimeVoiceChannel` session,
a conference:

| Cause | What the model reads |
|---|---|
| The tool policy denies it | `Tool 'X' is not permitted by the agent's tool policy.` |
| A skill keeps it closed | `Tool 'X' is gated by a skill. Activate the skill first using activate_skill.` (a reasoning backend, which cannot activate one: `… gated by a skill the conversation has not activated.`) |
| Nothing carries the name | `Tool 'X' is not declared.` (under Tool Search, text or realtime, `call_tool` and `list_tools` included: none exists, with a hint to search) |

A tool the policy denies and a skill gates reads the policy's text: activating
the skill would not let it through.

A tool of the turn's catalogue that the round did not declare because the
policy or a skill hides it reads its cause, not "not declared", so a model
learns to activate the skill rather than give up.

A declared tool that no handler serves reaches the `ON_TOOL_CALL` sync hooks
with `result=None`: a hook may serve it by supplying the result (`HookResult`
with `metadata={"result": ...}`). If none does, the model reads
`{"error": "No handler for tool <name>"}` and the call is reported once, as
failed. The channel's own outcomes are refusals too: a repeat of the same call
with the same arguments that the channel stops, and a tool outside the turn's
toolset. `HumanInputToolHandler` refuses a request a human or an
`ON_USER_INPUT_REQUIRED` hook rejected; one nobody answered in time is a
failure.

A call one of those gates refuses never reaches the handler, and a handler that
raises never returns — but both are still reported. They fire `ON_TOOL_CALL`
with `is_error=True`, on the async observers only, on every door (an AI
channel's, an external handler's, ACP, realtime, a conference): an audit hook
sees the refusal, while a hook that could have served the call does not, so a
denial prevents the side effect instead of hiding it. A refusal is also marked
`refused=True`, a cancellation `cancelled=True`, and a failure neither. Read the
outcome from these markers rather than from the result text, which is written
for the model.

On a realtime channel the model can also abandon a call it issued: Gemini Live
sends `tool_call_cancellation` when the caller interrupts while the tool runs.
The channel cancels the handler (it sees `asyncio.CancelledError` at its next
`await`), sends nothing back, and fires the observers with `cancelled=True`
beside `is_error=True`. The provider-level callback is described in the
[realtime providers guide](realtime-voice-providers.md#background-tool-calls).
An AI channel reports the same way every call its turn announced and nothing
else reported, whatever cut it: a stop while the calls were announced, a
transport that stopped reading (a voice barge-in), the turn cancelled in the
gate, in the handler or while `ON_TOOL_CALL` judged the call. Each is stored
`cancelled` and reaches the observers once, with `cancelled=True`. A call
whose outcome the model already read (one the provider ran, one an external
handler decided) keeps that
outcome when a cut interrupts its own report: the observers hear it once,
with that outcome, never a second time cancelled.

A handler that declines a call it owns raises `ToolRefusedError`. A refusal
returned as a body reads as work that was done, and any other exception reads
as `{"error": "Tool '<name>' failed (<ExceptionClass>)"}` on every channel:
its message never reaches the model, since it can hold anything the failing
code held (a connection string with its password), and goes to the log and to
`ON_TOOL_CALL` observers as `event.error_detail`. Raising `ToolRefusedError`
keeps both: the call is marked `is_error`, the observers fire (`refused=True`),
and the message reaches the model verbatim. A tool that ran and failed, and
has words for the model, raises `ToolFailedError` instead: the call is marked
failed, not refused (`refused=False`), the model reads the message verbatim
and the observers read it as `error_detail`, on every channel.
`MCPToolProvider.as_tool_handler()` raises `ToolFailedError` for a result that
says `isError`: the tool ran and failed.
A tool that is not the handler's own is a different case: raise
`UnservedToolCallError`, so a composed handler passes the call on (see below)
and the channel reads the call as served by nothing, on every path (RFC §21.4).
The `{"error": "Unknown tool: ..."}` answer an earlier convention returned is
still read the same way, as text or as a mapping.

```python
from roomkit import ToolRefusedError


async def my_handler(name: str, arguments: dict) -> str:
    if name == "delete_account" and not arguments.get("confirmed"):
        raise ToolRefusedError("Refused: deleting an account needs confirmed=true.")
    ...
```

!!! tip
    Raise `UnservedToolCallError` for a tool that is not yours. This is what tool handler composition reads (see below), and what lets an `ON_TOOL_CALL` hook still serve the call.

## What a Handler Knows About the Call

The handler protocol is `(name, arguments) -> str` — no room, no speaker, no
toolset. That omission is deliberate: an `AIChannel` object is registered once
per `channel_id` and shared by every room it serves, so anything a handler
closed over when it was built describes whoever attached it, not the turn now
running. These accessors read the current turn from a contextvar instead:

| Accessor | Answers |
|----------|---------|
| `current_tool_room_id()` | Which room this turn belongs to |
| `current_tool_room()` | The turn's `Room` itself, the object `RoomContext.room` holds for the same turn: read its `organization_id`, `metadata` or `status` without a store round trip. It is the room as the store loaded it when the turn began, shared with the whole turn: a patch written to the store mid-turn is not in it, and the object itself must not be mutated (room changes go through the store); on a realtime tool call, which runs no turn, the room as loaded for that call |
| `current_tool_actor_id()` | Whose turn it is — the participant id of the event that woke the channel |
| `current_tool_chain_depth()` | The chain depth of the response the turn produces, the turn over or not (0 outside a turn): work the turn hands to another context (a task outside it, another process) reads it with the actor and runs under both with `tool_turn_context`, so what it sends continues the turn's chain |
| `current_tool_allowed_names()` | Every tool name the turn resolved, and every tool a round declared beyond it (`read_stored_result`), nothing withdrawn, that its tool policy admits, so a call is validated against the live toolset rather than an attach-time snapshot (a tool a skill keeps closed stays in); on a realtime tool call, every tool the session declares that its policy admits (`None` when it declares no catalogue: no list, the gate still judges each call) |
| `current_tool_call()` | The per-call context: the call's id, its channel, and the `structured_content` reverse channel the handler may fill |
| `current_response_metadata()` | The turn's response-metadata record — what the reply's MESSAGE events will carry (see below) |

Contextvars propagate down the async call chain, so they work at any depth
without a signature change. The realtime voice channel and a conference
install the same context around each tool call they serve (the session's room
and participant as the turn's room and actor; a conference's mix names no
participant, so its actor is `None`), so one handler works on every path for
the room id, the `Room`, `current_tool_call()` and
`current_tool_allowed_names()` (there, every tool the session declares that
its policy admits: its catalogue, what orchestration set up, the channel's
own; `None` for a session that declares no catalogue: no list, its gate still
judges each call);
`current_response_metadata()` returns `None` there (no turn merges a record on
that path, so the `if record is not None` guard below skips a write nothing
would carry). Each returns `None` outside a
tool call (a direct call) — keep your own fallback there. A test that calls a
handler directly describes the turn with `tool_turn_context`
(see [Testing a handler on its own](#testing-a-handler-on-its-own)).

A `BEFORE_TOOL_USE` hook of an `AIChannel` runs under the call's turn and reads
the same accessors, so a gate knows who asked without trusting a name the
model was shown: `current_tool_actor_id()` is the sender id of the message the
turn answers, a participant's id when the room knows them. It names the turn
and authenticates no one. Compare it with the id you expect and never test it
for absence: a turn the host opened with `kit.deliver()` reads `"system"`,
and `None` does not single out the host: it is an event that names no
participant (a `kit.send_event()` or `kit.post()` without one, another
agent's answer), or a participant's id on a channel that does not reach them,
which a sender can produce. In the gate of a realtime voice channel it answers
`None` today: read `event.session.participant_id` there.

```python
from roomkit import HookResult, HookTrigger
from roomkit.tools import current_tool_actor_id


@kit.hook(HookTrigger.BEFORE_TOOL_USE, name="email_gate")
async def email_gate(event, ctx) -> HookResult:
    if event.name == "send_email" and current_tool_actor_id() != "p-alice":
        return HookResult.block("Only Alice may ask for an email.")
    return HookResult.allow()
```

```python
from roomkit.tools import current_tool_actor_id, current_tool_room, current_tool_room_id


async def my_handler(name: str, arguments: dict) -> str:
    room_id = current_tool_room_id()
    actor_id = current_tool_actor_id()
    room = current_tool_room()  # the same object the turn's RoomContext.room holds
    tenant = room.metadata.get("tenant") if room is not None else None
    ...
```

### What a Handler Can Tell the Turn

A handler's return value is what the model reads. Two things it learns belong
to the turn instead, and both travel through the per-call context:

- **`current_response_metadata()`** is the turn's one `ResponseMetadata` record
  (`roomkit.models`): a dict-like mapping created with the turn and merged into
  every MESSAGE event the turn produces, as it stands when each event is
  created. A memory provider writes it while the context is built, a
  `BEFORE_AI_GENERATION` hook writes `event.ai_context.response_metadata`, and a
  tool handler or a `BEFORE_TOOL_USE` hook writes here: all of them reach the
  same object, the one `InboundResult.response_metadata` hands the caller,
  whether the turn answered or failed. A document the tool read mid-loop can
  therefore be named as a source of the reply, and a host can count the calls a
  turn started.
- **`current_tool_call().structured_content`** is the structured copy of an MCP
  result that the tool-call events persist verbatim for UI surfaces. A handler
  that rewrites the text before the model reads it (a provider's private
  address turned into a relay link, say) rewrites the copy here too. The copy
  reaches `ON_TOOL_CALL` the same way on an AI channel, a realtime session and
  a conference: a SYNC hook sees it and may replace or clear it, and the
  observers receive what the chain left.

```python
from roomkit.tools import current_response_metadata


async def my_handler(name: str, arguments: dict) -> str:
    result = await call_my_tool(name, arguments)
    record = current_response_metadata()
    if record is not None:
        record.setdefault("cited", []).append({"tool": name, "id": result["id"]})
    return result["text"]
```

Segments streamed before a tool round carry what was known then; the answer,
persisted after it, carries what the handler wrote. `None` outside a turn.

### The Actor Names the Turn, It Does Not Authenticate It

`current_tool_actor_id()` returns a room `Participant.id`. The inbound pipeline
substitutes the resolved `Identity.id` for it only once identification
succeeds — a sender still pending, ambiguous or unknown keeps whatever the
channel supplied, or a synthetic `pending-…`, and reads back just as
non-`None`. Reaching a person's rows with the raw value trades one wrong
principal (whoever attached the handler) for another (whoever the channel
claimed). Resolve it against the roster first:

```python
import json

from roomkit.models import IdentificationStatus
from roomkit.tools import current_tool_actor_id, current_tool_room_id


async def my_handler(name: str, arguments: dict) -> str:
    room_id = current_tool_room_id()
    actor_id = current_tool_actor_id()
    if room_id is None or actor_id is None:
        return json.dumps({"error": "No turn to act for"})

    participant = await kit.store.get_participant(room_id, actor_id)
    if participant is None or participant.identification is not IdentificationStatus.IDENTIFIED:
        return json.dumps({"error": "Sender not identified"})

    return await fetch_rows_for(participant.identity_id)
```

The author need not be human, either: an AI participant the host records in the
room takes `ParticipantRole.BOT` — compare `participant.role` against it when
that matters. `ParticipantRole.AGENT` is a human advisor, a person. An agent
that answers through its intelligence channel names no participant: the turn
its answer wakes reads `None`.

!!! warning
    `None` is an answer, not a missing value. An event that names no
    participant has no author (one the host sends with none named, another
    agent's answer); falling back to whoever spoke last is how a tool answers
    one person with another person's data. Refuse, or use a principal you
    configured on purpose.

See [Identity Resolution](identity-resolution.md) for how a sender becomes an
identified participant, and `roomkit-examples/python/tools/agent_tools/tool_call_context.py` for a runnable
two-speaker room.

## Per-Room Tool Binding

Tools, system prompts, and temperature can be configured per-room via binding metadata:

```python
# Room 1: Weather assistant
await kit.attach_channel("room-1", "ai-assistant", metadata={
    "system_prompt": "You are a weather assistant.",
    "temperature": 0.3,
    "tools": [weather_tool_dict],
})

# Room 2: Support assistant with different tools
await kit.attach_channel("room-2", "ai-assistant", metadata={
    "system_prompt": "You are a support agent.",
    "temperature": 0.7,
    "max_tokens": 2048,
    "thinking_budget": 5000,
    "tools": [search_tool_dict, ticket_tool_dict],
})
```

| Metadata Key | Type | Description |
|-------------|------|-------------|
| `tools` | `list[dict]` | Tool definitions (JSON Schema format) |
| `system_prompt` | `str` | Override the channel's default system prompt |
| `temperature` | `float` | Override the channel's default temperature |
| `max_tokens` | `int` | Override max output tokens |
| `thinking_budget` | `int` | Override thinking budget tokens |

## Tool Policy (Access Control)

Control which tools are available to which roles:

```python
from __future__ import annotations

from roomkit.channels import AIChannel
from roomkit.tools import RoleOverride, ToolPolicy

policy = ToolPolicy(
    allow=["get_weather", "search_*"],  # Glob patterns
    deny=["delete_*"],                   # Always blocked
    role_overrides={
        "supervisor": RoleOverride(
            allow=["delete_*"],          # Supervisors can delete
            mode="replace",              # Fully override base policy
        ),
        "intern": RoleOverride(
            allow=["search_*"],          # Interns can only search
            mode="restrict",             # Intersect with base (default)
        ),
    },
)

ai = AIChannel("ai", provider=provider, tools=[weather_tool, search_tool], tool_policy=policy)
```

The role an override is chosen by is the role of the participant who sent the message the turn answers, as the room reached them on that message's channel (RFC §5.5): the same sender id arriving through a channel the participant was never reached through has no role, and the base policy applies.

### Resolution Rules

1. Empty allow AND empty deny → permit all (backward compatible)
2. If tool matches any deny pattern → **blocked**
3. If allow is non-empty and tool matches NO allow pattern → **blocked**
4. Otherwise → **permitted**

### Override Modes

| Mode | Behavior |
|------|----------|
| `restrict` (default) | Deny lists union, allow lists intersect (dual-constraint) |
| `replace` | Override completely replaces the base policy |

Patterns use `fnmatch` glob syntax: `search_*`, `mcp_*`, `tool_?`.

!!! note "What the policy covers"
    The policy governs every tool the channel offers, including the ones it injects itself: sandbox commands (`sandbox_*`), `run_skill_script` and `plan_tasks` must be allowed like any host tool. Six tools only read or unlock and are never filtered when the channel serves them itself: `activate_skill`, `read_skill_reference`, `read_stored_result`, `find_tools`, `list_tools`, and `call_tool`, which only carries a call on a fixed-declaration realtime provider: the policy judges the tool it names. A provider's native tool without a name (`{"google_search": {}}`) is never filtered nor hidden by Tool Search: a policy names the tools it governs. A tool of yours or of an MCP server under one of these names is filtered like any other; better, don't use them: a tool passed to the channel's `tools=` under a name the channel serves raises `ValueError` at construction (pass `tool_search=False` to free `find_tools` and `list_tools`), as does a realtime voice channel's tool under a name its reasoning backend's agent serves itself, and one that arrives later (a binding's tools, orchestration) is not declared, with a warning. No name is declared twice. The same rule decides what the model is offered and what it may call, and Tool Search's `find_tools` / `list_tools` never name a tool the policy denies or a skill gates. A call under an MCP alias (`mcp__<server>__<tool>`, which `MCPToolProvider.as_tool_handler()` runs as `<tool>`) is judged under both names, on every gate (a channel's, `PolicyExternalToolHandler`'s): with `deny=["delete_*"]`, `mcp__crm__delete_records` is refused as `delete_records` is. Patterns judge the tool's own name: an allow-list written in alias form (`mcp__crm__*`) refuses the alias calls too.

## MCP Tool Provider

Integrate tools from an MCP (Model Context Protocol) server:

```python
from __future__ import annotations

from roomkit.channels import AIChannel
from roomkit.tools import MCPToolProvider

async with MCPToolProvider.from_url("http://localhost:8000/mcp") as mcp:
    tools = mcp.get_tools()              # list[AITool]
    handler = mcp.as_tool_handler()      # ToolHandler

    ai = AIChannel("ai", provider=provider, tool_handler=handler)

    # Bind tools to a room
    await kit.attach_channel("room-1", "ai", metadata={
        "tools": mcp.get_tools_as_dicts(),
    })
```

A tool the server lists under a name no provider accepts (see
[the AITool model](#aitool-model)) is skipped with a warning; the server's
other tools stay available.

### MCPToolProvider Options

```python
MCPToolProvider(
    url="http://localhost:8000/mcp",
    transport="streamable_http",      # or "sse"
    tool_filter=lambda name: not name.startswith("internal_"),
    headers={"Authorization": "Bearer ..."},
)
```

## Composing Multiple Handlers

When you pass multiple `Tool` objects to `tools=[...]`, their handlers are composed automatically — no manual composition needed.

For advanced cases where you have raw `ToolHandler` callables (e.g., MCP handlers, custom dispatchers), use `compose_tool_handlers` to chain them with first-match-wins dispatch:

```python
from __future__ import annotations

from roomkit.tools import compose_tool_handlers

local_handler = my_local_handler
mcp_handler = mcp.as_tool_handler()

combined = compose_tool_handlers(local_handler, mcp_handler)
# local_handler is tried first; if it declines the call, mcp_handler is tried
```

A handler declines a call by raising `UnservedToolCallError`, or with the earlier `{"error": "Unknown tool: ..."}` answer. Any other response (including other errors) is treated as a valid result and returned immediately. The last handler's answer is the composition's, a decline included: the channel then reads the call as served by nothing.

## Streaming Tool Calls

Every turn runs its tool calls through the streaming tool loop:

```python
ai = AIChannel(
    "ai",
    provider=provider,
    tools=[my_tool],       # or tool_handler=handler for advanced use
)
```

The streaming loop emits `StreamEvent` objects: `StreamTextDelta`, `StreamThinkingDelta`, `StreamToolCallDelta`, `StreamToolCall`, and `StreamDone`. By default, the channel [schedules its local calls](#concurrent-tool-execution) once it finishes reading the stream. You can [start selected reads during generation](#early-read-only-tools).

`StreamToolCallDelta` carries one fragment of a call's arguments as the model composes them, so a long composition is observable while it happens; `StreamToolCall` still follows and remains the unit of execution and persistence.

## Tool Call Events

AIChannel automatically publishes ephemeral `TOOL_CALL_DELTA`, `TOOL_CALL_START` and `TOOL_CALL_END` events that you can subscribe to:

```python
from __future__ import annotations

from roomkit.realtime import EphemeralEvent, EphemeralEventType


async def on_tool_event(event: EphemeralEvent) -> None:
    if event.type == EphemeralEventType.TOOL_CALL_DELTA:
        # The call being composed: its name and how far along, never the
        # argument content. See the realtime-features guide.
        call = event.data["tool_calls"][0]
        print(f"Composing {call['name']}: {call['arguments_chars']} chars")
    elif event.type == EphemeralEventType.TOOL_CALL_START:
        tools = event.data["tool_calls"]
        print(f"Calling: {[t['name'] for t in tools]}")
    elif event.type == EphemeralEventType.TOOL_CALL_END:
        # status is "completed" or "failed": a refused, failed, blocked,
        # unserved or cancelled call ends "failed".
        failed = [t["name"] for t in event.data["tool_calls"] if t["status"] == "failed"]
        print(f"Completed in {event.data.get('duration_ms')}ms, failed: {failed}")


sub_id = await kit.subscribe_room("room-1", on_tool_event)
```

The streaming-only `TOOL_CALL_DELTA` reports the tool name and cumulative
argument size, never the argument content. An empty `tool_calls` terminal frame
closes every composition attempt, including cancellation, provider failure,
retry, or fallback. Counts restart when a retry begins.

`TOOL_CALL_START` carries each call's `id` and `name`, and `TOOL_CALL_END` its
`status`, each with the call's `intent` when it has one. A call's arguments and
its result's preview (500 characters) are opt-in, as the reasoning's text is:
no hook judges an ephemeral, so what a `BEFORE_BROADCAST` hook blocks or
redacts on the call's stored rows would reach a subscriber in clear. Build the
channel with `AIChannel(publish_tool_call_text=True)` and `TOOL_CALL_START`
adds each call's `arguments`, `TOOL_CALL_END` each call's `result`.

### A call's intent, for the person

A live surface showing `shell {"command": "find . -name '*.txt'"}` explains
little. With `tool_call_intents=True`, the model writes, with each call, one
short sentence saying what the call does, and the events carry it beside the
call's id:

```python
ai = AIChannel(
    "assistant",
    provider=provider,
    tools=[shell],
    tool_handler=run_tool,
    tool_call_intents=True,
)


async def on_tool_event(event: EphemeralEvent) -> None:
    if event.type == EphemeralEventType.TOOL_CALL_START:
        for call in event.data["tool_calls"]:
            # "Je recherche les fichiers texte du projet."
            print(call.get("intent") or call["name"])
```

Each tool's schema is shown to the model with one optional string property
more, `_roomkit_intent`; the tool's own schema is unchanged. With
`tool_call_intents_required=True` the property is listed in the shown schema's
`required` too, for a model that leaves optional properties out; a call that
still comes without one runs, with no intent. The loop takes the
property out of the call's arguments before anything reads them, so the
handler, `BEFORE_TOOL_USE` and the schema check see the tool's own arguments,
and a closed schema (`additionalProperties: false`) does not refuse the call.
The value, normalized (a string only, control characters as spaces,
bidirectional controls removed, whitespace collapsed, at most 200
characters), is the call's `intent`:

| Where | What carries it |
|---|---|
| hooks | `ToolCallEvent.intent` (`BEFORE_TOOL_USE`, `ON_TOOL_CALL`, refusals, cut calls) |
| live events | `intent` beside each call's `id` in `TOOL_CALL_START` and `TOOL_CALL_END`, only when set |
| stored rows | `ToolCallContent.intent` on both rows, only when set, so a replay of the conversation shows it too |

A missing or unusable intent is `None` and never fails a call. A tool whose own
schema declares `_roomkit_intent` keeps it as its argument. The model reads its
calls back with their intent, in the turn and in later turns. The intent is
display text the model wrote: it grants nothing, is not what an approval shows
(the arguments are), and says nothing about the call's outcome. A realtime
session's own calls, an ACP agent's calls and the calls a provider serves
itself carry none. See `roomkit-examples/python/tools/agent_tools/tool_call_intent.py`.

## Cross-turn tool memory

`AIChannel` keeps what it did with its tools from one turn to the next, with
no configuration needed:

- **Earlier calls in the history** — each round of tool calls an earlier
  turn made reads, at its place in the conversation, the way the turn itself
  sent it: the assistant's calls, with the text the model wrote beside them
  in the same message, then their results, as the tool messages a chat API
  carries. A follow-up question ("and the fifteenth board?") is answered from
  the result instead of invented, and a model never takes the recall for
  something the person asked. The rounds are read from the store each turn,
  so they outlive a restart. What a round replays is what the model was
  given, as it was given:
  - the arguments it wrote, never what a `BEFORE_TOOL_USE` hook rewrote them
    to, under the id the model gave the call;
  - the result it read, whole, an `ON_TOOL_CALL` rewrite included.

  Which calls replay: the agent's own, every one its turn ended, whatever
  the outcome or the tool (a refusal, `find_tools`, `activate_skill`,
  `read_stored_result` included), but a call cancelled before it answered,
  whose result no model read.

  Nothing shortens a round from one turn to the next, so each turn's first
  request opens with what the turn before sent, then its answer: a provider
  that caches a prompt's prefix (OpenAI, a llama.cpp server) keeps
  the whole history in its cache instead of reprocessing it at each turn.
  A result too large for the turn itself is stored by eviction
  (`evict_threshold_tokens`), and replays as the placeholder the model read,
  which `read_stored_result` serves while the room still stores it; once the
  stored copy is gone, after a restart, the result reads as its size alone.
  A context the provider refuses as too long gets one compacted replay: the
  older history summarized, or the long results of the turn's older rounds
  stored the same way, a preview in their place.

  A round older than the history the memory keeps is not replayed. The
  footprint the turn measures before its memory reads the room lists each
  round apart (`current_turn_footprint().replayed`): `BudgetAwareMemory`,
  `CompactingMemory` and `SummarizingMemory` charge it to the event it reads
  with, and keep or cut a turn whole, its rounds with it.
- **Images tools returned** — A vision model can refer back to the two latest
  images its tools returned in the room. While a call is in history, its image
  stays in its original tool result. Follow-up messages can extend the same
  cached prompt. If the memory drops that call, its image accompanies the new
  input after the turn notes, labelled with the call that produced it.
  RoomKit keeps inline PNG, JPEG, GIF and WebP images up to 2,000,000 data-URI
  characters in memory. It budgets for each retained image once per request.
  A restart clears them, as does a provider refusal attributed to the
  request's content. A newer image can displace an older one and change the
  cached prefix.
- **Sticky re-exposure** — the distinct tool names called recently are
  re-revealed each turn, so a tool used once stays callable even while Tool
  Search hides the rest of the catalogue. Bounded by recent distinct *tools* —
  the conversation's working set — since this is the part that costs full tool
  schemas.

On a provider that can hold a tool declared but unseen (Anthropic, `AIProvider.supports_deferred_tools`), the hidden catalogue is declared that way (`defer_loading`) from the first round, and `find_tools` makes its matches callable by reference: the tool list does not change within the turn, so the provider's prompt cache holds across the reveal (RFC §6.4). A skill's gated tools are held the same way until `activate_skill` opens them. A hidden tool the model calls by its name, without a search, is made visible by that call's result once the tool answered it, a failure included, or when the arguments do not fit its schema, so the model can correct its call; any other refused call shows nothing. The declaration holds from one turn to the next as well, and the room's history says what is open: the end row of a call that made tools callable keeps their names (`ToolCallContent.references`), a later turn replays its result with them, and those tools stay held. A turn's request then starts as the last one's did, whichever process serves the room, so the provider's cache holds, and it carries no call the model did not make. A tool an earlier turn opened is declared plainly instead once its result has left the history (the context window moved past it, a compaction summarized it away), or when its row was written before 0.119. A turn that cannot call such a tool (the policy denies it, its skill closed) replays the result without its reference, and a standalone instruction, which reads nothing of the room, opens none. Anthropic behind a `base_url` (a proxy or a gateway) holds nothing, since what it forwards to may not accept the form, and a provider a router hands the generation to that cannot hold a tool receives the tools the turn made callable, declared plainly.

Tool Search never hides a tool orchestration injected: a handoff
(`handoff_conversation`), a delegation (`delegate_task`, a supervisor's tools)
or a delegation's `submit_result` stays declared as a pinned tool does, is not
named by `find_tools`, and does not count toward the catalogue that switches
Tool Search on. The agent is told to call these tools, not to go and find them.

A `BEFORE_AI_GENERATION` hook sees the whole catalogue under Tool Search,
deferred tools included, so it can withdraw one: `find_tools` and `list_tools`
do not name it and a call to it is refused. An `AFTER_TOOL_ROUND` hook, between
two rounds, withdraws with the same guarantees, and its event names what
`BEFORE_AI_GENERATION` is shown (`tools`): the whole catalogue the policy and
skill gating let the turn reach, nothing withdrawn. A tool the hook adds is declared at
every round of the turn, as a pinned tool is, and `find_tools` does not name it.

A `find_tools` reveal counts once its call is served, as a skill activation
does (RFC §6.4): `ON_TOOL_CALL` judges the call before the model reads its
result, on a text turn and a realtime session alike. A SYNC hook that blocks
it reveals nothing, neither for the next round nor for the next turns, and
one that replaces its result is what the model reads. A search that finds
nothing reveals nothing, so what an earlier search revealed stays.

A hidden tool the model calls by its exact name, skipping `find_tools`, is
recovered for that call, and stays revealed only once the tool answered it
(served, failed, or its result withheld by an `ON_TOOL_CALL` hook), as the
sticky re-exposure above keeps any tool used. Arguments that do not fit its
schema reveal it for the rest of the turn, so the model can correct them, and
not for the next turns. Any other refusal (a `BEFORE_TOOL_USE` block, the
handler's `ToolRefusedError`), or a call nothing served, reveals nothing,
neither for the next round nor for the next turns, and leaves every other
reveal of its round as it was.

The record is scoped per room and kept in memory; after a process restart it is
rebuilt once per room from the channel's own persisted tool-call events, so a
conversation that outlives its channel object keeps its tool memory. Another
agent's calls in the room are not part of it, whatever that agent let it see,
and each call keeps the arguments of its own turn. Those
events hold what the model was given: a result that had been evicted comes back
as a short preview, not as the stored id.

## Tool Loop Configuration

```python
ai = AIChannel(
    "ai",
    provider=provider,
    tools=[my_tool],
    max_tool_rounds=50,              # Max iterations (default: 50)
    tool_loop_timeout_seconds=300,   # Hard timeout in seconds (default: 300)
    tool_timeout_seconds=30,         # One call's bound in seconds (default: 30)
    tool_loop_warn_after=25,         # Soft warning threshold (default: 25)
    turn_budget_usd=0.05,            # What a turn may cost (default: no budget)
)
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `max_tool_rounds` | `50` | Maximum tool loop iterations before forced stop |
| `tool_loop_timeout_seconds` | `300.0` | Hard timeout for entire loop. `None` disables |
| `tool_loop_warn_after` | `25` | Log warning at this round count |
| `tool_timeout_seconds` | `30.0` | How long one tool call may take. `None` disables |
| `tool_timeouts` | `None` | A bound per tool name, above the default (`None` for no bound) |
| `turn_budget_tokens` | `None` | Billed tokens a turn may spend, cache included |
| `turn_budget_usd` | `None` | What a turn may cost at the model's catalogue price |

A turn can also be capped by what it spends: `turn_budget_tokens` counts every token the provider bills for the turn (input, cache reads and writes, output), `turn_budget_usd` prices each generation at the model's catalogue rate. At the first round boundary where the turn has reached either, the loop ends `budget_exceeded`: the calls that round asked for do not run and no further generation is asked for, so the turn overshoots by one generation at most. Both are off by default and can be set per room (binding metadata) or per turn (`AIChannelTurnConfig`). A budget that is not a positive number, or a cost budget on a model with no catalogue price, raises `ValueError`: on the channel when it is built, otherwise in the turn that reads it. Every generation of a turn is priced at the rate of the provider it started on, one a router hands to another provider included; a provider priced otherwise is logged once (RFC §6.4).

!!! note
    A tool result over `evict_threshold_tokens` (5,000 by default) is stored and replaced by a preview the model can page back with `read_stored_result`, or search with its `query` for the lines that contain one line of text: a search reads every line of the result whole, so no match means the text is absent (RFC §21.5).

When the provider refuses a round's context as too long, the channel compacts it once and replays the round. The turn's input and its notes (plan, speakers) stay whole, and the earlier rounds the history replays are summarized with the rest of it. When the input falls in the older half of the messages, the history before it is summarized and the long results of the turn's older tool rounds are stored like an evicted result, a short preview in their place, so the model can page them back with `read_stored_result`; a skill's instructions and a page already read back stay whole. Otherwise the older half is summarized. Every call keeps its result, a summary joins the user message that follows it instead of forming a second one in a row (RFC §6.4), and a context with nothing left to shorten before the input fails the round rather than cutting the input.

### Tool call timeout

The loop's timeout is read between rounds, so it cannot stop a handler that never answers. Every call has its own bound for that (RFC §21.6): past `tool_timeout_seconds`, the handler is cancelled and the call fails like one whose handler raised, the model reading `{"error": "Tool 'x' failed (ToolTimeoutError)"}` and the observers the detail, and the turn goes on.

```python
ai = AIChannel(
    "ai",
    provider=provider,
    tool_handler=handler,
    tool_timeout_seconds=30,                         # every call (default: 30)
    tool_timeouts={"export_report": 120, "train": None},  # a tool's own bound
)
```

The same two settings exist on `RealtimeVoiceChannel` and `ConferenceRealtimeConfig`, with 10 s by default: a person waits in silence for the answer. A cascade voice agent answers through an `AIChannel` and takes its 30 s unless you lower it. A tool that keeps a bound of its own is not subject to the default: one that waits on another agent or a person by design (a delegation, a supervisor's or a loop's strategy tool, a `HumanInputToolHandler`'s tools) and `sandbox_bash`, whose `timeout` argument your `SandboxExecutor` enforces. A bound set in `tool_timeouts` still applies to them. A pipeline agent's own tools are yours and bounded like any other. A `TimeoutError` your handler raises itself is its own failure, not an expired bound. A bound that is not a positive number, nor `None`, raises `ValueError` when the channel or the config is built.

## Concurrent Tool Execution

`AIChannel` and `Agent` run independent local calls in parallel by default.
Use `tool_concurrency` when a model can request several actions on the same
resource in one round. The host chooses the policy by tool name.

| Policy | When the call can run |
| --- | --- |
| Unlisted or `"parallel"` | Alongside other independent calls. |
| `"sequential"` | After all earlier local calls in this round finish. Later calls in this round wait for it. |
| An `ExclusiveToolGroup` instance | When no other call holds that group, including calls from other rooms and channels sharing the instance. |

For example, assume `provider` and `tools` are your provider and registered
tools. Give every operation that touches the same desktop one shared group.

```python
from roomkit import Agent
from roomkit.tools import ExclusiveToolGroup

desktop = ExclusiveToolGroup()
agent = Agent(
    "assistant",
    provider=provider,
    tools=tools,
    tool_concurrency={
        "click": desktop,
        "type_text": desktop,
        "screenshot": desktop,
        "save_checkpoint": "sequential",
    },
)
```

Suppose the model requests `click`, `type_text`, `lookup`, `save_checkpoint`
and `screenshot` in that order. The click and lookup can overlap. Typing
waits for the click and can start while the lookup is still running.
The checkpoint waits for all three. The screenshot waits for the checkpoint.
The model and `AFTER_TOOL_ROUND` receive results in call order, even when
the lookup finishes first.

In Rust, clone a single group for all tools that use the desktop. Pass
the options to `AiChannel::new` or use them as `AgentOptions::ai`.

```rust
use roomkit_ai::{AiChannelOptions, ToolConcurrency};

let desktop = ToolConcurrency::exclusive();
let options = AiChannelOptions {
    tool_concurrency: [
        ("click".into(), desktop.clone()),
        ("type_text".into(), desktop.clone()),
        ("screenshot".into(), desktop),
        ("save_checkpoint".into(), ToolConcurrency::Sequential),
    ].into(),
    ..AiChannelOptions::default()
};
```

Use a separate group for each independent desktop. A group protects one
call at a time within the process (one event loop in Python). Calls from
different turns can interleave between actions. To keep a whole sequence
together, expose it as one tool. Avoid waiting for another call that needs
the same group while holding it.

Scheduling happens before the usual policy, skill and argument checks.
Each call keeps its own hooks and telemetry. Waiting for a group or an
earlier call leaves the full [handler timeout](#tool-call-timeout) available.
A failure or cancellation releases the group. The turn's existing limits
still apply. `changes_state` controls repeat detection separately.

This setting applies to calls that the AI channel executes locally. The
provider controls calls it serves itself.

### Decide from the arguments

One tool can inspect a job or change it. Use a pure, synchronous predicate
to let inspections overlap while a change runs alone within its round.
In this example an unknown action also runs alone.

```python
from roomkit import AIChannel
from roomkit.tools import ConsecutiveRounds

channel = AIChannel(
    "jobs",
    provider=provider,
    tool_handler=handler,
    tool_barriers={"job": lambda args: args.get("action") != "inspect"},
    tool_repeat_policy=ConsecutiveRounds(
        is_wait=lambda name, args, seconds: name == "wait_for_job" and seconds >= 1,
    ),
)
```

The scheduler evaluates the original arguments before any tool gate.
A true result waits for earlier calls and holds later calls, including
for [observation freshness](#invalidate-observations-after-a-write).
A false result leaves the static policy in place. An exclusive group still
protects the resource across rooms. Calls with a predicate always wait for
the ordinary execution boundary, even if listed in `early_tools`. Argument
repair or a hook that would introduce a new barrier causes a refusal.

## Choosing a repeat guard

`ToolRepeatPolicy.PER_CALL` keeps the default guard. It refuses the third identical
ordinary call in a turn and the second identical built-in tool search.
Choose `ToolRepeatPolicy.CONSECUTIVE_ROUNDS` for a job whose status can change between reads.
The loop compares the whole batch in model order, including effective
arguments, outcomes and result contents. Call ids and completion order
can change without breaking the streak.

| Consecutive identical rounds | What happens |
| --- | --- |
| 3 | The model gets one warning on the last plain text result, if present. Structured values and images stay intact. |
| 8 | The model gets a final request to summarize. Further calls are skipped and the loop ends with `force_stopped`. |

A different batch starts a fresh count. Steering that changes the conversation,
a message from `AFTER_TOOL_ROUND` or a successful call recognized by `is_wait`
resets the guard. The callback gets the name, effective arguments and elapsed
seconds. Failed waits still count. The third identical `changes_state` call
is refused before execution until a round omits that change.

Use [steering in a waiting tool](ai-steering.md#wake-a-waiting-tool) to
respond while a job is pending. To measure the time spent reading the model,
read `generation_ms` on `ON_AI_RESPONSE`. It sums all generations, retries
and streaming. `latency_ms` includes the whole turn. Early tools can overlap
generation, so the difference includes only the work outside those intervals.
An external agent can report `None` for generation time.

## Early Read-Only Tools

Use `early_tools` when a lookup can safely run while the provider is still
writing the rest of its response. The default is an empty set. Choose tools
whose reads are safe even if the user cancels or the provider fails. A
completed read cannot be undone.

For example, give an agent two independent catalogue lookups and a tool
that saves the selection. Assume all three tools are already registered in
`tools`. The same option works on `AIChannel`.

```python
agent = Agent(
    "assistant",
    provider=provider,
    tools=tools,
    early_tools={"lookup_price", "lookup_stock"},
    tool_concurrency={"save_selection": "sequential"},
)
```

In Rust, configure `AiChannelOptions` or the `ai` field of `AgentOptions`.

```rust
use roomkit_ai::{AiChannelOptions, ToolConcurrency};

let options = AiChannelOptions {
    early_tools: ["lookup_price".into(), "lookup_stock".into()].into(),
    tool_concurrency: [("save_selection".into(), ToolConcurrency::Sequential)].into(),
    ..AiChannelOptions::default()
};
```

If the model requests `lookup_price`, `lookup_stock`, then `save_selection`,
each lookup can start when its complete `StreamToolCall` arrives. The two
lookups can overlap each other and the rest of the stream. The save waits
for the stream and both lookups. If the model puts the save first, *all*
three calls wait for the stream to finish.

The first ineligible local call holds every subsequent local call until
the ordinary round boundary. An early call must be declared in this request
and run in parallel. Exclusive and sequential tools, tools flagged
`changes_state`, incomplete arguments, duplicate IDs and calls beyond the
round cap are ineligible. Argument deltas alone never start a handler.
Whole-response providers, turns with token or cost budgets and final rounds
forced by the loop keep the usual timing.

The start marker, policy checks and per-call hooks can now happen while
the provider is streaming. Timeouts still apply to each handler. Pending
reads join the first concurrent batch. The next request and the single
`AFTER_TOOL_ROUND` hook see results in model order. If the stream fails
or the turn is cancelled, RoomKit cancels pending reads, keeps completed
outcomes and sends no follow-up request for that round.

## Invalidate Observations After a Write

Suppose the user asks the agent to open Alice’s contact and verify the
heading. Reading the window gives `Contacts`. Looking up Alice in the
directory gives `Alice #42`. A click opens the contact but only acknowledges
dispatch. The title from before the click can no longer prove what is on screen.

```python
agent = Agent(
    "assistant",
    provider=provider,
    tools=tools,
    early_tools={"read_window", "lookup"},
    tool_concurrency={"click": "sequential"},
    tool_invalidation={"click": {"read_window"}},
)
```

```rust
use roomkit_ai::{AiChannelOptions, ToolConcurrency};

let options = AiChannelOptions {
    early_tools: ["read_window".into(), "lookup".into()].into(),
    tool_concurrency: [("click".into(), ToolConcurrency::Sequential)].into(),
    tool_invalidation: [("click".into(), ["read_window".into()].into())].into(),
    ..AiChannelOptions::default()
};
```

| Call | Actual result in the round hook | Next request to the model |
| --- | --- | --- |
| First `read_window` | Contacts | `[stale_tool_result]` and a request to read again |
| `lookup` | Alice #42 | Alice #42 |
| `click` | ack | ack |
| Subsequent `read_window` after the click | Alice | Alice |

Only a **served local writer** invalidates observations. Each entry maps a
writer to the names of the reads it invalidates. The empty mapping is the
default. A writer with targets always waits for generation to finish, even
if included in `early_tools`. Use `changes_state=True` separately to reset the
repeat guard after a successful write.

Invalidation covers successful reads from earlier rounds in this turn,
earlier calls in the same round and calls in the same concurrent batch.
A slow capture can arrive after the click and still show the old screen.
An explicit sequential barrier or a shared exclusive group orders a later
read after the write. A later round can also read afresh.

RoomKit replaces the stale payload, including images, while keeping the
call id, success status and position. Observers and stored events keep the
actual result. A refused or failed write leaves earlier observations alone.
Provider-served calls, other turns, previous conversation history and
external caches are outside this policy. It cannot detect a manual change
on the desktop or guarantee an action happened. Recheck the target before
acting and request a fresh observation when confirmation matters.

Explore the [interactive timeline in French](../demos/desktop-observations.fr.html) to compare four recorded runs and step through a late observation.

Run either example from its language directory in `roomkit-examples`. Both use the real
tool loop with a simulated provider and desktop. The scripted model requests
verification itself. Invalidation never automatically repeats an action.

| Example | Command | What to look for |
| --- | --- | --- |
| Python (`python/`) | `uv run --locked python -m desktop.desktop_observations` | Compare all four timelines and the results seen by the round hook and the model. |
| Rust (`rust/`) | `cargo run --locked --example desktop_observations` | Follow the third variant from the original tool event through the model's verification. |

For voice callbacks and delegation, see [Scheduling live tool calls](realtime-voice-providers.md#scheduling-live-tool-calls).
A live session can replace a pending result. Only an agent managing the
next model request can also replace earlier results in its replay.

## Refresh the model’s view between tool calls

A voice-operated desktop can prepare a screen image during speech, then
replace it after a click. A robot can use the same mechanism with a camera.
Set `observations` on an `Agent` or `AIChannel`. The default is off.

```python
from roomkit import Agent, ModelObservation, ObservationPolicy, ObservationRequest

# The capture task replaces each entry with a newer, immutable sample.
latest: dict[tuple[str | None, str], ModelObservation] = {}


async def observe(request: ObservationRequest) -> ModelObservation | None:
    return latest.get((request.room_id, request.channel_id))


latest[("demo", "operator")] = ModelObservation(
    source="screen", sequence=42, description="Finder — Documents"
)
operator = Agent(
    "operator", provider=provider, tools=tools, tool_handler=handle,
    observations=ObservationPolicy(observe, invalidate_after=frozenset({"click"})),
    steer_room_turns=True,
)
```

In Rust, supply the same policy in the channel options or `AgentOptions::ai`.

```rust
use roomkit_ai::{AiChannelOptions, ModelObservation, ObservationPolicy};

let mut views = ObservationPolicy::new(|request| async move {
    if request.room_id.as_str() != "demo" || request.channel_id.as_str() != "operator" {
        return None;
    }
    // A real source can await a newer frame using request.previous_sequence.
    let mut view = ModelObservation::new(42);
    view.description = "Finder — Documents".into();
    Some(view)
});
views.invalidate_after.insert("click".into());
let options = AiChannelOptions { observations: Some(views), ..Default::default() };
```

| Generation | Source returns | What the model sees |
| --- | --- | --- |
| Opening request | 42, Documents | The instruction and view 42 |
| After a served click | 42, Documents | The tool result alone, since 42 expired |
| After a new capture | 43, RBC | The conversation, tool results and view 43 |

The callback runs once per generation, including the first. It can await
a frame when `needs_fresh` is true. `served_tools` lists successful local
calls in order. An absent view or a timeout (default two seconds) leaves
the request without an observation. An invalidated sequence stays expired
through missing frames. Failed and provider-served calls leave it alone.
Use a monotonically increasing sequence per source and isolate each room.

Only the description and optional image appear on a trailing user message.
Treat screen text as untrusted data. Metadata, sequence and capture time
stay local unless the application includes them in the description.
The provider and any configured fallback can receive the image. Retries
reuse it. History, compaction and tool events do not contain the injected
message. Keep screenshots out of ordinary tool results if they must remain
ephemeral. The existing `tool_invalidation` mapping acts on those results
independently.

### Select frames and handle speech

`roomkit.video.FrameSelection` accepts speech onset, action and request by
default. A host can opt into `change` when a local filter detects a meaningful
difference. Check the selection before running `VideoPipeline.process_vision`.
No background upload or timer starts when a policy is created.

For a voice-controlled agent, use one `roomkit.voice.SpeechGate` per session.
At speech onset call `token = gate.begin()` and prepare the next view. Save
`gate.revision` when planning starts. Before dispatch, await
`gate.wait(revision)` and discard the action if it returns false.
Commit a nonempty transcript with `gate.commit(token, text)`, deliver it
through the room with `steer_room_turns=True`, then call `gate.resume(token)`
as soon as the instruction is accepted. Empty transcripts only resume.
Call `gate.stop()` on an explicit stop and cancel any pending driver work.
The gate cannot undo input that already reached a device.

The [voice desktop example](https://github.com/roomkit-live/roomkit-tools/blob/main/guide/voice-desktop.md)
combines these components with local OCR, Dock accessibility and a visible mouse.

## Testing

Use `MockAIProvider` for deterministic tool calling tests:

```python
from __future__ import annotations

from roomkit.channels import AIChannel
from roomkit.providers.ai import MockAIProvider

# MockAIProvider can return tool calls and then final responses
provider = MockAIProvider(responses=["The weather in Paris is 22C and sunny."])

ai = AIChannel("ai", provider=provider, tools=[GetWeatherTool()])
```

### Testing a handler on its own

A handler that reads the turn answers `None` everywhere when a test calls it
directly. `tool_turn_context` installs the context a tool loop would, from the
arguments you give it, and restores the previous one when the block exits, an
exception included:

```python
from roomkit.providers.ai import AITool
from roomkit.tools import (
    ToolCallContext,
    current_response_metadata,
    current_tool_actor_id,
    tool_turn_context,
)


async def whoami(name: str, arguments: dict) -> str:
    record = current_response_metadata()
    if record is not None:
        record["sources"] = ["roster"]  # what the handler tells the turn
    return f"you are {current_tool_actor_id()}"


async def test_the_handler_answers_the_speaker() -> None:
    call = ToolCallContext(room_id="r1", tool_call_id="tc1")
    with tool_turn_context(
        room_id="r1",
        actor_id="alice",
        tools=[AITool(name="whoami", description="Say who is asking")],
        call=call,
    ):
        result = await whoami("whoami", {})
        record = current_response_metadata()

    assert result == "you are alice"
    assert record is not None and record["sources"] == ["roster"]
```

| Argument | What the handler reads |
|----------|------------------------|
| `room_id` | `current_tool_room_id()` |
| `room` | `current_tool_room()`, and its id as the room id (both given must agree, or `ValueError`) |
| `actor_id` | `current_tool_actor_id()`; leave it out for a turn with no author |
| `tools` | `current_tool_allowed_names()`; `None` (the default) for a toolset not resolved, `[]` for an empty one |
| `chain_depth` | The depth a result delivered later on the turn's behalf inherits |
| `call` | `current_tool_call()`; a handler writing `structured_content` writes this object. Its `room_id` is the turn's (`ValueError` otherwise) |

The block always carries a response-metadata record, as an AI channel's turn
does; the realtime path, which carries none, is not what it describes.
