# Agent Skills

RoomKit supports the [Agent Skills](https://agentskills.io) open standard for packaging knowledge, instructions, and scripts into reusable skill bundles that AI channels can activate at runtime. This complements MCP (runtime tool integration) with a structured knowledge-packaging format adopted by Claude Code, Cursor, Gemini CLI, VS Code, and others.

```bash
pip install roomkit
```

No extra dependencies required — skills are built into the core package.

!!! tip "Skills an MCP server publishes"
    A registry also takes the skills an MCP server serves, beside its own: see [Skills over MCP](mcp-skills.md).

---

## What are Agent Skills?

An Agent Skill is a directory containing a `SKILL.md` file with YAML frontmatter and a markdown body. Skills can optionally include scripts and reference files:

```
my-skill/
├── SKILL.md           # Frontmatter + instructions
├── scripts/           # Optional executable scripts
│   └── run.sh
└── references/        # Optional reference documents
    └── api-spec.md
```

The `SKILL.md` file follows this format:

```markdown
---
name: my-skill
description: A brief description of what this skill does
license: MIT
---

# Instructions

Detailed instructions for the AI on how to use this skill...
```

**Key rules:**

- `name` must be kebab-case (`^[a-z0-9]+(-[a-z0-9]+)*$`), 1-64 chars
- `name` must match the directory name
- `description` is required, max 1024 chars
- Instructions body is standard markdown

---

## Quick start

```python
from roomkit import AIChannel
from roomkit.skills import SkillRegistry
from roomkit.providers.ai import MockAIProvider

# 1. Discover skills from a directory
registry = SkillRegistry()
registry.discover("./skills")  # scans subdirectories for SKILL.md

# 2. Pass to AIChannel
ai = AIChannel(
    "ai-assistant",
    provider=MockAIProvider(),
    system_prompt="You are a helpful assistant.",
    skills=registry,
)

# 3. That's it — the AI now has access to:
#    - activate_skill(name)        → load full instructions
#    - read_skill_reference(...)   → read reference files
```

When the AI channel processes an event, it automatically:

1. Appends an `<available_skills>` XML block to the system prompt
2. Registers `activate_skill` and `read_skill_reference` tools
3. Intercepts skill tool calls and returns skill content

---

## SkillRegistry

The registry discovers and manages skills. It uses a two-level loading strategy:

- **Level 1 (discover/register)** — Parses frontmatter only (~100 tokens). Lightweight enough for startup.
- **Level 2 (get_skill)** — Loads full instructions on demand and caches for subsequent access.

```python
from roomkit.skills import SkillRegistry

registry = SkillRegistry()

# Scan one or more directories
count = registry.discover("./skills", "./extra-skills")
print(f"Found {count} skills")

# Or register individually
meta = registry.register("./skills/code-review")

# Access metadata (already loaded)
for meta in registry.all_metadata():
    print(f"  {meta.name}: {meta.description}")

# Load full skill on demand (cached after first call)
skill = registry.get_skill("code-review")
if skill:
    print(skill.instructions)
    print(skill.list_scripts())
    print(skill.list_references())
```

### Prompt XML generation

The registry generates a spec-compliant `<available_skills>` XML block for injection into the system prompt:

```python
xml = registry.to_prompt_xml()
# <available_skills>
#   <skill name="code-review">
#     <description>Review code for bugs and style issues</description>
#   </skill>
#   <skill name="test-writer">
#     <description>Generate test cases from source code</description>
#   </skill>
# </available_skills>
```

Content is HTML-escaped to prevent prompt injection.

### Visibility states

A registered skill is in one of three states, which differ in who can see it
and who can activate it:

| State | In `to_prompt_xml()` | `activate_skill` / `get_skill()` | How it gets there |
|-------|----------------------|----------------------------------|-------------------|
| **Available** | Yes, in `<available_skills>` | Yes | `discover()` / `register()` — the default |
| **Unlisted** | No | Yes | `mark_unlisted(name)` |
| **Unavailable** | Name only, in `<unavailable_skills>` with a reason | No | `mark_unavailable(name, reason)` |

**Unlisted** keeps a skill activatable without advertising it. For catalogues
where advertising every entry would drown the ones that matter: the host keeps
quiet about a skill while any path that names it — a recommender nudge, a user
asking for it — still activates it, which is what lets it earn its listing
back.

```python
registry.mark_unlisted("legacy-import")

registry.listed_names   # what the prompt manifest shows
registry.skill_names    # every registered skill, unlisted included
```

`mark_unlisted` on an unknown name is ignored — there is nothing to hide.

**Unavailable** removes a skill from use entirely but keeps its name and a
reason in the prompt, so the model can explain the gap instead of guessing at
a name that will answer "not found" — for example a `requires` gate dropping a
skill whose tools are not granted in this execution context:

```python
registry.mark_unavailable("deploy-helper", "requires tools not granted here")

registry.get_unavailable_reason("deploy-helper")
registry.unavailable_skills  # {name: reason}
```

The tools an unavailable skill gates (`allowed_tools`) stay closed: nothing can
activate it any more, so marking it never opens them, and a call to one reads
`Tool 'X' is gated by a skill that is not available here.` The gates close
when the registry holds the skill as it is marked: mark it in the registry the
channel uses, or before copying a subset. A pattern an activated skill gates
is that skill's to open, even when an unavailable skill gates it too.

Every activation checks a skill's `requires` the same way, on a text turn as on
a realtime session: against the tools the conversation declares, the
channel's own included, once its tool policy is applied (skill gating aside,
since the skill opens what it gates). A required tool that is absent, denied
by the policy, or held only by an unavailable skill's gate refuses the
activation with `Required tools not available: <names>`.

A `requires` name is an exact tool name by default. A host whose skills name
something else there (a hub whose actions are its `<hub>_*` tools, say) says
how a name is served:

```python
def serves(required: str, offered) -> bool:
    return any(name == required or name.startswith(f"{required}_") for name in offered)

registry = SkillRegistry(requires_match=serves)  # copies keep it
```

An activation on a fixed-declaration realtime provider then hands over the
schemas of every tool that serves the name.

The prompt block then carries both:

```xml
<available_skills>
  ...
</available_skills>
<unavailable_skills>
  <skill name="deploy-helper">
    <reason>requires tools not granted here</reason>
  </skill>
</unavailable_skills>
```

Re-registering a skill clears either mark and makes it fully available again.

See the [skill_visibility.py example](https://github.com/roomkit-live/roomkit-examples/blob/main/python/tools/skills/skill_visibility.py) for a runnable demo of all three states, including a recommender hook that surfaces an unlisted skill by name.

### Skills from a store, and an agent's subset

A host that keeps its skills elsewhere (a database, a marketplace) registers each
one it rebuilds with `registry.add(skill)`, as `register()` does a directory: the
skill's `path` is where its scripts and references are read from, and adding it
clears its marks. A host that narrows a registry for one agent copies it:

```python
allowed = registry.copy(["refunds", "invoices"])           # paths and marks kept
picked = registry.copy(["refunds"], marks=False)           # every copied skill advertised
```

A copy finds every skill the source finds, one discovered but not yet loaded
included (RFC §24.3). See `roomkit-examples/python/tools/skills/agent_skills_in_memory.py`.

---

## AIChannel integration

Pass the registry (and optionally a script executor) to `AIChannel`:

```python
from roomkit import AIChannel
from roomkit.skills import SkillRegistry

registry = SkillRegistry()
registry.discover("./skills")

ai = AIChannel(
    "ai-assistant",
    provider=provider,
    system_prompt="You are a helpful assistant.",
    skills=registry,
    # script_executor=my_executor,  # optional — see Script Execution below
)
```

### Auto-registered tools

| Tool | When available | What it does |
|------|---------------|-------------|
| `activate_skill(name)` | Always (when skills present) | First call in a conversation returns full instructions + lists scripts/references; later calls return a short ack (see [Activation lifecycle](#activation-lifecycle)) |
| `read_skill_reference(skill_name, filename)` | Always | Reads a file from the skill's `references/` directory |
| `run_skill_script(skill_name, script_name, arguments)` | Only when `script_executor` is set | Executes a script via the integrator's executor |

On a provider that can hold a tool declared but unseen (Anthropic), a skill's gated tools are declared that way from the turn's first round, and `activate_skill` makes them callable by reference: the tool list does not change when the skill opens them, so the prompt cache holds (RFC §6.4). A gated tool is still refused until its skill is active.

### How it works

1. **System prompt injection** — The channel appends a preamble and `<available_skills>` XML to the system prompt. If no script executor is configured, a note is added.

2. **Tool handler wrapping** — The channel wraps the user's `tool_handler` with an internal dispatcher that intercepts skill tool names and delegates everything else to the user handler.

3. **Streaming keeps working** — a registry with at least one skill counts as a channel tool surface, so a streaming provider takes the *streaming tool loop* rather than dropping to a single non-streaming call. The model can call `activate_skill` and still stream its answer.

### Activation lifecycle

**An activation lasts for the conversation, not for the turn that made it.**

A skill body delivered as a *tool result* only survives the turn that fetched it: the
rebuilt AI context carries message events, not tool calls. Without a memory of the
activation, a model that keeps working on the same task re-calls `activate_skill` on
every turn and re-pays the whole body each time — on a 9 KB skill over three
exchanges, the reloading outweighs the skill itself.

So the channel records which skills a room activated, and the body moves to where a
per-turn rebuild can carry it:

| | First `activate_skill` in a room | Later calls |
|---|---|---|
| Tool result | Full `instructions` + `scripts` + `references` | `{"ok": true, "already_active": true, ...}` — no body |
| System prompt | *(nothing yet — the prompt was composed before the call)* | `# Active skill instructions (binding rules)` carrying the body |
| Gated tools | Revealed for the rest of the turn | Still revealed, no re-activation needed |

Consequences worth knowing:

- **The ack is safe because the prompt carries the rules.** Lose the record (process
  restart, a channel object replaced) and the prompt block goes with it, so the next
  activation returns the body again. The mechanism degrades to reloading; it never
  leaves the model holding an ack with no rules.
- **The record is hydrated** from the channel's own persisted tool-call history in the
  room, so a channel swapped mid-conversation doesn't restart amnesic; another agent's
  activations in the room are not its own.
- **Bodies are never truncated.** Large tool results are normally evicted behind
  `read_stored_result`; a skill's instructions are exempt, because binding rules
  reduced to a head/tail preview are not rules. References stay evictable — those are
  data, and paginating data is what eviction is for.
- **Four skills stay active per room**, by recency. A fifth activation retires the
  least recently used one, which simply means its next `activate_skill` returns the
  body again.
- **`skills_in_prompt=False` does not disable this.** That flag governs the
  *catalogue* — a host rendering its own `<available_skills>` manifest. Active bodies
  are runtime state a host cannot know, so they are injected either way.
- **An activation counts only once its call is served.** An `ON_TOOL_CALL` hook that
  blocks `activate_skill` blocks the activation, not only the answer: the model reads
  the refusal and no gated tool opens, for the turn or the conversation. The same
  holds on a realtime voice channel, where the hook runs before the result is sent.
  A hook that rewrites the result changes what the model reads, not what the skill
  loads: only a block governs the gates.

Realtime voice channels run the same lifecycle per *session*. `inline_full`
preloads every body at connection time. `on_demand` advertises metadata and loads
only activated bodies: reconfigurable providers receive system instructions;
fixed providers receive the full instructions and reference inventory in the tool
result. Activation also returns the exact schemas of `requires` prerequisites
from the session's authorized catalogue, the tool policy applied: a tool the
policy denies refuses the activation and its schema never goes out. This metadata describes dependencies,
not permission grants; applications still resolve skill availability first.

For fixed providers, `on_demand` requires
`provider.supports_context_preservation`. The channel requests
`provider_config={"preserve_context": True}` and refuses unsupported providers.
Gemini Live disables sliding-window compression for these sessions and stops
with `context_preservation_ended` before reconnecting with uncertain history.
The existing error callback reports that termination; pending operations are
never replayed. Server duration limits still apply (roughly ten minutes per
connection, potentially less). Start a new session after an explicit stop.

```python
voice = RealtimeVoiceChannel(
    "voice", provider=gemini_provider, transport=transport,
    skills=registry, skill_delivery_mode="on_demand",
)
```

The default stays `inline_full` for fixed providers and `on_demand` for native
reconfiguration. Gates open only after successful delivery. Fixed-provider gates
automatically enable [Tool Search](realtime-voice-providers.md#tool-search-with-fixed-declarations),
including for small catalogues; explicitly setting `tool_search=False` in that
configuration is an error. Activation never declares unsupported provider tools.
Skill bodies and references bypass the business-result length limit.

See `roomkit-examples/python/realtime/realtime_skills.py` for a bounded Live session with the bundled
code-review skill, its unmodified reference, a trace and captured speech. Text
input in this example exercises the Live protocol rather than speech recognition.

### Reading which skills are already loaded

`skills_in_prompt=False` hands the manifest to the host — and the catalogue is only
half of what a manifest needs. `AIChannel.active_skill_names(room_id)` supplies the
other half: the skills whose bodies that room is already carrying.

```python
active = ai.active_skill_names("support-room")   # {"code-review"}

rows = [
    f"- {meta.name} ({'loaded' if meta.name in active else 'available'}): {meta.description}"
    for meta in registry.all_metadata()
]
```

Without it every row reads *available*, including the skill whose instructions the
system prompt is already carrying — so the manifest pushes the model toward rules
that are in front of it. The model obeys: an `activate_skill` round answered by an
ack, and a user watching the same skill load twice. The same applies to anything
else a host writes to steer the model, such as a per-message nudge naming a skill.

It reports what is *binding*, not what was ever called: keyed on the room, empty for
a room that has activated nothing (and for `None`), and a skill retired by the
four-per-room limit drops out of it.

See the [skill_active_manifest.py example](https://github.com/roomkit-live/roomkit-examples/blob/main/python/tools/skills/skill_active_manifest.py), which renders the same room's manifest with and without it.

### Combining with user tools

Skills work alongside user-defined tools from binding metadata:

```python
await kit.attach_channel("support-room", "ai-assistant",
    category=ChannelCategory.INTELLIGENCE,
    metadata={
        "tools": [
            {"name": "lookup_order", "description": "Look up an order"},
        ],
    },
)

# The AI now has: lookup_order + activate_skill + read_skill_reference
```

The user's `tool_handler` receives calls for user-defined tools; skill tools are handled internally.

---

## Script execution

Script execution is intentionally left to the integrator — there is no default implementation. This ensures you control sandboxing, timeouts, and allowed interpreters.

The name comes from the model, so `run_skill_script` resolves it before your executor is called: a name that escapes the skill — including via a symlink planted in `scripts/` — is refused and never reaches your code. Which file runs is the framework's call; how it runs is yours.

Use `skill.resolve_script(script_name)` to get that resolved path rather than joining `skill.path / "scripts" / script_name` yourself.

### Implementing a ScriptExecutor

```python
import asyncio
from roomkit.skills import ScriptExecutor, ScriptResult, Skill, SkillPathError

class SubprocessExecutor(ScriptExecutor):
    """Example executor using subprocess — customize for your security needs."""

    async def execute(
        self,
        skill: Skill,
        script_name: str,
        arguments: dict[str, str] | None = None,
    ) -> ScriptResult:
        try:
            script_path = skill.resolve_script(script_name)
        except (SkillPathError, FileNotFoundError) as e:
            return ScriptResult(exit_code=1, stderr=str(e), success=False)

        cmd = [str(script_path)]
        if arguments:
            for k, v in arguments.items():
                cmd.extend([f"--{k}", v])

        proc = await asyncio.create_subprocess_exec(
            *cmd,
            stdout=asyncio.subprocess.PIPE,
            stderr=asyncio.subprocess.PIPE,
            cwd=str(skill.path),
        )
        stdout, stderr = await asyncio.wait_for(proc.communicate(), timeout=30)

        return ScriptResult(
            exit_code=proc.returncode or 0,
            stdout=stdout.decode(),
            stderr=stderr.decode(),
            success=proc.returncode == 0,
        )
```

### Passing to AIChannel

```python
executor = SubprocessExecutor()

ai = AIChannel(
    "ai-assistant",
    provider=provider,
    skills=registry,
    script_executor=executor,  # enables run_skill_script tool
)
```

When `script_executor` is set, the `run_skill_script` tool is added and the AI can execute scripts from skill directories.

A realtime voice channel whose skills belong to another agent (a reasoning
backend's) runs their scripts behind its own gate with
`RunSkillScriptTool(skills, executor)` in its `tools=`: the same schema and the
same handler, so a script outside its skill is refused there too.

---

## Reference files

Skills can include reference documents in a `references/` directory. The AI can read these via the `read_skill_reference` tool.

```python
# In a skill directory:
# my-skill/references/api-spec.md
# my-skill/references/schema.json

skill = registry.get_skill("my-skill")
content = skill.read_reference("api-spec.md")
```

The filename must be a plain name inside the skill's `references/` directory. It is resolved and checked for containment, so a symlink planted in `references/` cannot serve a file from elsewhere — a clean-looking `notes.md` pointing at `/etc/passwd` is rejected. The directory itself is checked the same way: replacing all of `references/` or `scripts/` with a symlink is refused before anything inside it is listed, read or resolved, since a contained child of an escaped directory proves nothing. Violations raise `SkillPathError`, which subclasses `ValueError`.

The checked file is then read through the descriptor its check opened, never by its name again, so a file swapped for a link out between the check and the read is refused rather than read. On Linux the open file's own path (`/proc/self/fd`) must be inside `references/` too, and a `/proc` that cannot be read refuses the file. A skill's `SKILL.md` is read the same way, and must be a regular file inside the skill; a refused one raises `SkillParseError`.

---

## Error handling

### Parse and validation errors

`discover()` is strict by default: a missing directory or an invalid skill raises, and nothing is committed to the registry.

```python
from roomkit.skills import SkillError, SkillRegistry

registry = SkillRegistry()

try:
    count = registry.discover("./skills")
except SkillError as e:
    raise SystemExit(f"Skills are misconfigured: {e}") from e
```

A malformed skill is a deployment error, not a runtime condition. Skipping it removes the capability from the catalogue while the agent keeps answering — the model is never told anything is missing, and neither is anyone reading the conversation. Failing at startup puts the error where someone reads it.

Pass `strict=False` when skills come from a source you do not control and a partial catalogue is genuinely better than no service:

```python
count = registry.discover("./skills", strict=False)  # logs warnings, returns valid count
```

A frontmatter is read as YAML (PyYAML ships with RoomKit), within the bounds a served skill's is: a YAML alias (to an anchor defined before it; a `*` naming none, as in the glob `*_admin`, is not YAML), collections nested past 64 levels, more than 64 brackets or braces open at once (quoted ones counted too) and a frontmatter past 65536 characters raise `SkillParseError` before anything is built. A frontmatter that is not YAML (a description with an unquoted colon) is read line by line: top-level `key: value` lines; a line indented under a key is left out, so the keys of a `metadata:` block do not reach `extra_metadata`. That reading keeps both list forms, a key followed by `- item` lines and `[a, b]` whole on the key's line. Whichever reader, an `allowed_tools` or `requires` that cannot be read whole as a text or a list of texts (a list spread over lines, a block scalar, a mapping, a line under the key that is not a `- item`) refuses the skill with `SkillParseError`: a skill never loads without what it gates.

Each failure keeps its own type, all deriving from `SkillError`:

```python
from roomkit.skills import SkillDiscoveryError, SkillParseError, SkillValidationError

try:
    registry.discover("./skills")
except SkillDiscoveryError as e:
    print(f"Directory problem: {e}")  # missing or unreadable directory
except SkillParseError as e:
    print(f"Parse error: {e}")  # missing frontmatter, a YAML alias, nesting past 64, too long
except SkillValidationError as e:
    print(f"Validation error: {e}")  # bad name, missing description, etc.
```

### Skill not found

When the AI calls `activate_skill` with an unknown name, the handler returns an error with the list of available skills so the AI can self-correct.

A model often takes tools for a skill ("activate the spotify skill" when `spotify_play` and `spotify_search` are tools). When the unknown name matches tools the turn may call, the answer adds a `tools_hint` naming them, and once the call is served (an `ON_TOOL_CALL` block reveals nothing) they are revealed as `find_tools` reveals its matches: declared from the next round, and still there in the next turns. Text and realtime channels answer and reveal alike; on a realtime provider whose declarations are fixed, the hint points to `list_tools(name=...)` and `call_tool` instead. A skill that exists but is unavailable answers with its reason, never with that hint.

---

## Configuration reference

### SkillMetadata fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `str` | Yes | Kebab-case identifier (1-64 chars) |
| `description` | `str` | Yes | Brief description (1-1024 chars) |
| `license` | `str \| None` | No | License identifier (e.g. "MIT") |
| `compatibility` | `str \| None` | No | Compatibility hint |
| `allowed_tools` | `str \| list[str] \| None` | No | Gated tool patterns: a list, or a text separated by commas (`[a, b]` and quoted entries read alike, as `requires` reads them); a text in brackets also gates the glob it is (`[ab]` covers `a` and `b`) |
| `extra_metadata` | `dict[str, str]` | No | Additional frontmatter keys |

### AIChannel constructor params

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `skills` | `SkillRegistry \| None` | `None` | Registry of available skills |
| `script_executor` | `ScriptExecutor \| None` | `None` | Executor for skill scripts |

### AIChannel methods

| Method | Returns | Description |
|--------|---------|-------------|
| `active_skill_names(room_id)` | `set[str]` | Skills binding in that room right now — runtime state, for a host rendering its own manifest |

---

## Example skill directory

```
skills/
├── code-review/
│   ├── SKILL.md
│   ├── scripts/
│   │   └── lint.sh
│   └── references/
│       └── style-guide.md
├── test-writer/
│   ├── SKILL.md
│   └── references/
│       ├── patterns.md
│       └── fixtures.md
└── deploy-helper/
    ├── SKILL.md
    └── scripts/
        ├── check-status.sh
        └── rollback.sh
```

See the [agent_skills.py example](https://github.com/roomkit-live/roomkit-examples/blob/main/python/tools/skills/agent_skills.py) for a complete runnable demo.

## Keeping a local model's conversation cache warm

On a text AI channel, set `capability_prompt=""` to identify the skill and MCP
section for providers that support incremental system updates. You can also
put application-owned catalogue guidance in this string. Keep operator and
agent instructions in `system_prompt`. RoomKit still sends the complete
canonical request, including all active rules and the currently allowed tools.
A compatible provider can append a catalogue change after earlier messages.
Changing operator instructions, compacting history or editing a previous
message can still require rebuilding the cache.
