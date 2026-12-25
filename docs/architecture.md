# Architecture

## High-Level Overview

RoomKit organizes conversations around rooms and channels. This page describes the Python runtime. The [Rust SDK](guides/rust.md) uses Tokio and separates its I/O-free core from the runtime. It provides a unified abstraction over heterogeneous communication channels (SMS, MMS, RCS, Email, WebSocket, HTTP webhooks, Messenger, WhatsApp) and intelligence layers (AI providers), all coordinated through a central event pipeline.

The architecture follows a **hub-and-spoke model**: the `RoomKit` orchestrator sits at the center, routing messages between channels attached to shared conversation rooms.

```mermaid
graph TB
    subgraph External["External Systems"]
        WS["WebSocket Clients"]
        SMS_EXT["SMS (Twilio, Telnyx, Sinch, VoiceMeUp)"]
        RCS_EXT["RCS (Twilio, Telnyx)"]
        EMAIL_EXT["Email (ElasticEmail, SendGrid)"]
        MSG_EXT["Facebook Messenger"]
        TG_EXT["Telegram Bot API"]
        WA_EXT["WhatsApp"]
        HTTP_EXT["HTTP Webhooks"]
        AI_EXT["AI APIs (Anthropic, OpenAI, Gemini)"]
        VOICE_EXT["Voice Clients (FastRTC / WebRTC)"]
        STT_EXT["STT (Deepgram)"]
        TTS_EXT["TTS (ElevenLabs)"]
    end

    subgraph RoomKit["RoomKit Orchestrator"]
        IR["Inbound Router"]
        IP["Identity Pipeline"]
        HE["Hook Engine"]
        ER["Event Router"]
        TC["Transcoder"]
        CB["Circuit Breakers"]
        RL["Rate Limiter"]
        LM["Lock Manager"]
        RT["Realtime Backend"]
    end

    subgraph Channels["Channel Layer"]
        WS_CH["WebSocketChannel"]
        SMS_CH["SMSChannel"]
        RCS_CH["RCSChannel"]
        EMAIL_CH["EmailChannel"]
        MSG_CH["MessengerChannel"]
        TG_CH["TelegramChannel"]
        WA_CH["WhatsAppChannel"]
        HTTP_CH["HTTPChannel"]
        AI_CH["AIChannel"]
        VOICE_CH["VoiceChannel"]
    end

    subgraph VoiceStack["Voice Stack"]
        VB["VoiceBackend (FastRTC)"]
        STT["STTProvider (Deepgram)"]
        TTS["TTSProvider (ElevenLabs)"]
    end

    subgraph Storage["Storage Layer"]
        STORE["ConversationStore"]
        MEM["InMemoryStore"]
        SQLITE["SQLiteStore"]
        PG["PostgresStore"]
    end

    WS --> WS_CH
    SMS_EXT --> SMS_CH
    RCS_EXT --> RCS_CH
    EMAIL_EXT --> EMAIL_CH
    MSG_EXT --> MSG_CH
    TG_EXT --> TG_CH
    WA_EXT --> WA_CH
    HTTP_EXT --> HTTP_CH
    AI_EXT --> AI_CH
    VOICE_EXT --> VB

    WS_CH --> IR
    SMS_CH --> IR
    RCS_CH --> IR
    EMAIL_CH --> IR
    MSG_CH --> IR
    TG_CH --> IR
    HTTP_CH --> IR
    VOICE_CH --> IR

    IR --> IP
    IP --> HE
    HE --> ER
    ER --> TC
    ER --> CB
    ER --> RL

    ER --> WS_CH
    ER --> SMS_CH
    ER --> RCS_CH
    ER --> EMAIL_CH
    ER --> MSG_CH
    ER --> TG_CH
    ER --> WA_CH
    ER --> HTTP_CH
    ER --> AI_CH
    ER --> VOICE_CH

    HE --> STORE
    ER --> STORE
    STORE --> MEM
    STORE --> SQLITE
    STORE --> PG

    WS_CH -.-> RT
    RT -.-> WS_CH

    VOICE_CH --> VB
    VOICE_CH --> STT
    VOICE_CH --> TTS
    VB --> VOICE_EXT
    STT --> STT_EXT
    TTS --> TTS_EXT
```

---

## Component Breakdown

### Core Components

The `RoomKit` class is composed via four mixins, each responsible for a distinct aspect of the orchestrator:

| Mixin | File | Responsibility |
|---|---|---|
| **InboundMixin** | `core/_inbound.py` | Full inbound message pipeline: room routing, identity resolution, hook execution, event storage, broadcast, reentry drain loop. |
| **ChannelOpsMixin** | `core/_channel_ops.py` | Channel registration, attachment/detachment, muting/unmuting, visibility and access control, binding metadata updates. |
| **RoomLifecycleMixin** | `core/_room_lifecycle.py` | Room CRUD, timer-based state transitions (ACTIVE/PAUSED/CLOSED), participant management, identity resolution for participants. |
| **HelpersMixin** | `core/_helpers.py` | Shared utilities: context building, binding lookups, system event emission, framework event dispatch, identity hook execution, side-effect persistence. |

Supporting core modules:

| Component | File | Responsibility |
|---|---|---|
| **HookEngine** | `core/hooks.py` | Manages global and per-room hooks. Executes sync pipelines (block/allow/modify) and async side effects. Priority-based ordering with timeout enforcement. Supports channel-type/ID/direction filtering. |
| **EventRouter** | `core/event_router.py` | Broadcasts events to eligible channels. Enforces access control, transcodes content, applies circuit breakers and rate limiting. Collects reentry events and side effects. |
| **InboundRoomRouter** | `core/inbound_router.py` | Resolves which room an inbound message belongs to, given the caller's organization and the sender's identity resolved within it. Default implementation searches that organization's rooms only: it finds the sender's own room (the binding of this channel naming them, then a room where they are a participant), then a channel bound to a single conversation that is open to the sender, else returns null for a new room (RFC §10.4). The framework checks the room again under its lock before recording the sender, and routes once more when it is no longer the message's. |
| **ContentTranscoder** | `core/transcoder.py` | Converts content between channel capabilities (e.g., rich text to plain text for SMS, media to caption text). |
| **CircuitBreaker** | `core/circuit_breaker.py` | Fault isolation via closed/open/half-open state machine. Per-channel instances isolate failing providers. |
| **TokenBucketRateLimiter** | `core/rate_limiter.py` | Per-channel token bucket rate limiter. Supports per-second, per-minute, and per-hour limits. |
| **RoomLockManager** | `core/locks.py` | Room-level async locks preventing race conditions during concurrent inbound message processing. Ships with `InMemoryLockManager` (LRU eviction, max 1024 locks). |
| **RetryWithBackoff** | `core/retry.py` | Exponential backoff retry mechanism for transient delivery failures. Configurable per channel binding. |
| **RealtimeBackend** | `realtime/base.py` | Pluggable backend for ephemeral events (typing, presence, read receipts). Ships with `InMemoryRealtime`. |

### Channel Layer

Channels bridge external systems and the RoomKit event pipeline. Two categories exist:

- **Transport** channels push events to external recipients via `deliver()`.
- **Intelligence** channels react to events by generating content via `on_event()`.

All transport channels (SMS, RCS, Email, WhatsApp, Messenger, Telegram, HTTP) use the unified `TransportChannel` class, configured via factory functions with channel-specific capabilities. Only `WebSocketChannel` and `AIChannel` have dedicated implementations.

| Channel | Category | Factory | Provider(s) |
|---|---|---|---|
| `WebSocketChannel` | Transport | Direct class | Built-in (callback-based) |
| `SMSChannel` | Transport | `SMSChannel()` factory | VoiceMeUp, Twilio, Telnyx, Sinch (roomkit-providers) |
| `RCSChannel` | Transport | `RCSChannel()` factory | Twilio RCS, Telnyx RCS (roomkit-providers) |
| `EmailChannel` | Transport | `EmailChannel()` factory | Elastic Email and SendGrid (roomkit-providers) |
| `MessengerChannel` | Transport | `MessengerChannel()` factory | Facebook Messenger (roomkit-providers) |
| `TelegramChannel` | Transport | `TelegramChannel()` factory | Telegram Bot API (roomkit-providers) |
| `WhatsAppChannel` | Transport | `WhatsAppChannel()` factory | WhatsApp Business (mock only) |
| `HTTPChannel` | Transport | `HTTPChannel()` factory | Generic webhook |
| `AIChannel` | Intelligence | Direct class | Anthropic Claude, OpenAI GPT, Google Gemini |
| `VoiceChannel` | Transport | Direct class | FastRTC backend + Deepgram STT + ElevenLabs TTS |
| `RealtimeVoiceChannel` | Transport | Direct class | Gemini Live / OpenAI Realtime + WebSocket or WebRTC transport |

The `TransportChannel` class is data-driven: it reads a `recipient_key` from binding metadata for the delivery address, and passes configurable `defaults` to the provider's `send()` method. This eliminates the need for per-channel subclasses.

#### AI tool loop

Every turn of an `AIChannel` runs one tool loop, whatever its provider streams
(a provider that does not is read through its `generate()`) and whether the
turn carries tools. `AIChannel` separates the lifetime of a conversation turn from the generation
rounds and provider attempts within it. Each turn and round owns its mutable
state, so concurrent rooms sharing a channel keep separate transcripts, tool
contexts and token counters.

| Module under `channels/` | Responsibility |
|---|---|
| `_ai_streaming.py` | Orchestrates rounds, applies termination decisions and emits local tool lifecycle markers. Owns turn registration, cumulative usage and the final response report. |
| `_ai_stream_round.py` | Consumes one generation on demand. Tracks raw text and delivered text separately, filters repeated prefixes, and closes reasoning and tool-composition windows. |
| `_ai_stream_external_tools.py` | Handles the calls the provider serves itself: one carrying its result is reported; a pending call to a tool the channel does not serve goes to the external tool handler. Every other call is the loop's (gate, handler, or unserved). |
| `_ai_loop_rules.py` | Supplies the per-round rules: context preparation, bounded empty-response retries, budgets, message assembly and tool execution. |
| `_ai_generation.py` | Fires `BEFORE_AI_GENERATION`, logs a provider error that fails a turn before any round, and gives the telemetry provider. |
| `_ai_tools.py` | Validates and authorizes local calls, dispatches them concurrently and joins abandoned calls before propagating an abort. |
| `_ai_resilience.py`, `_ai_coalescers.py` | Own provider retries, compaction and fallback, and batch observable reasoning/composition events respectively. |

The streaming orchestrator follows a short sequence: prepare a round, forward its
fragments, decide whether the turn is over, execute local tools if needed, then
prepare the next round. Provider event handling belongs in the round component;
rules applying to both generation modes belong in `_ai_loop_rules.py`.

```mermaid
flowchart LR
    Consumer["Stream consumer"] --> Turn["Turn orchestrator"]
    Turn --> Round["Generation round"]
    Round --> Recovery["Retry / fallback wrapper"]
    Recovery --> Provider["Provider stream"]
    Turn --> Tools["Local tool execution"]
```

Every layer closes the iterator it consumes and awaits its finalizer. A round
closes any open reasoning/composition window when it completes or is interrupted;
the turn then reports its outcome and releases its activity registration. A retry
closes the previous composition attempt before restarting its character counts.
Argument contents never appear in composition progress events.

Fragments remain demand-driven. The provider's complete text is retained for
subsequent model context, while `ON_AI_RESPONSE` reports only the text actually
delivered to the consumer. An anti-loop stop permits one final generation and
ends there, even if that generation asks for another tool or returns no text.
That generation keeps the round's tools declared: a tool list that changes
mid-turn invalidates a provider's prompt cache, so the declaration only
changes where a tool must appear (a Tool Search reveal, a skill activation).

### Voice Stack

The voice subsystem provides real-time audio support via three pluggable abstractions:

| Component | ABC | Implementations | Responsibility |
|---|---|---|---|
| **VoiceBackend** | `voice/base.py` | `FastRTCVoiceBackend` (FastRTC WebSocket), `MockVoiceBackend` | Audio transport: WebSocket/WebRTC connections, VAD callbacks, session management, audio streaming |
| **STTProvider** | `voice/stt.py` | `DeepgramSTTProvider`, `MockSTTProvider` | Speech-to-text: transcribe audio chunks or streams to text |
| **TTSProvider** | `voice/tts.py` | `ElevenLabsTTSProvider`, `MockTTSProvider` | Text-to-speech: synthesize text to audio chunks for streaming |

The `VoiceChannel` orchestrates the full pipeline:

```
Client audio → VoiceBackend (VAD) → STTProvider → Hook pipeline → inbound pipeline
                                                                        ↓
Client audio ← VoiceBackend ← TTSProvider ← AI response ← Event broadcast
```

**VoiceBackend capabilities** are declared via `VoiceCapability` flags:
- `INTERRUPTION` -- Backend can cancel ongoing audio playback
- `PARTIAL_STT` -- Backend provides partial/streaming transcription
- `VAD_SILENCE` -- Backend emits silence detection events
- `VAD_AUDIO_LEVEL` -- Backend emits periodic audio level events
- `BARGE_IN` -- Backend detects user interrupting TTS playback

**Voice hook triggers** extend the standard hook system:
- `ON_SPEECH_START`, `ON_SPEECH_END` -- VAD events
- `ON_TRANSCRIPTION` -- After STT, sync; receives `TranscriptionEvent(session, text)`
- `BEFORE_TTS`, `AFTER_TTS` -- Around TTS synthesis, sync (can modify text)
- `ON_BARGE_IN`, `ON_TTS_CANCELLED` -- Interruption events
- `ON_PARTIAL_TRANSCRIPTION`, `ON_VAD_SILENCE`, `ON_VAD_AUDIO_LEVEL` -- Streaming events

### Realtime Voice Stack

For speech-to-speech AI (no intermediate STT/TTS), the `RealtimeVoiceChannel` uses a separate architecture:

| Component | ABC | Implementations | Responsibility |
|---|---|---|---|
| **RealtimeVoiceProvider** | `voice/realtime/provider.py` | `GeminiLiveProvider`, `OpenAIRealtimeProvider`, `MockRealtimeProvider` | Speech-to-speech AI: connect, send/receive audio, tool calling, transcriptions |
| **VoiceBackend** (realtime transport) | `voice/backends/base.py` | `WebSocketRealtimeTransport`, `FastRTCRealtimeTransport`, `MockRealtimeTransport` | Browser-to-server audio: a VoiceBackend that accepts WebSocket or WebRTC connections, no VAD |

```
Client audio → Transport (passthrough) → Provider (server-side VAD + AI) → Transport → Client
                    ↓                           ↓
              on_audio_received          transcriptions emitted as RoomEvents
```

The `FastRTCRealtimeTransport` uses FastRTC in passthrough mode (no `ReplyOnPause`) for WebRTC audio. The `WebSocketRealtimeTransport` uses WebSocket for the same purpose. Both transports leave VAD to the provider's server-side implementation.

### Storage Layer

The `ConversationStore` ABC defines the complete persistence interface:

- **Rooms** -- CRUD, pagination, filtering by organization/status/metadata, find by participant
- **Events** -- Timeline storage, idempotency keys, visibility filtering, event counting
- **Bindings** -- Channel-to-room attachment management (add, get, update, remove, list)
- **Participants** -- Room membership tracking with identity resolution
- **Identities** -- Resolved user identity records and address linking
- **Tasks** -- Work items generated as side effects (add, get, list, update)
- **Observations** -- Intelligence findings with category and confidence (add, list)
- **Read tracking** -- Per-channel read markers, mark-all-read, and unread counts

The library ships with `InMemoryStore` for development and testing,
`SQLiteStore` for embedded single-process persistence, and `PostgresStore` for
shared production storage. The ABC remains open to custom backends.

### Model Layer

All data models use **Pydantic v2** `BaseModel` for validation and serialization. Content types use a discriminated union pattern for type-safe polymorphism. See [technical.md](technical.md#data-models) for the full schema reference.

---

## Data Flow

### Inbound Message Pipeline

```mermaid
sequenceDiagram
    participant Ext as External System
    participant Ch as Channel
    participant IR as Inbound Router
    participant IP as Identity Pipeline
    participant HE as Hook Engine (Sync)
    participant Store as ConversationStore
    participant ER as Event Router
    participant AH as Hook Engine (Async)

    Ext->>Ch: Raw message
    Ch->>IR: InboundMessage
    IR->>IR: Resolve room_id (or auto-create)
    IR->>Ch: handle_inbound()
    Ch-->>IR: RoomEvent

    IR->>IP: Resolve sender identity
    IP-->>IR: IdentityResult

    rect rgb(240, 248, 255)
        Note over IR,Store: Per-room lock acquired
        IR->>IR: Idempotency check (per room and source channel)
        IR->>Store: Assign event index

        IR->>HE: Run sync hooks (BEFORE_BROADCAST)
        alt Blocked
            HE-->>Store: Store blocked event (status=BLOCKED)
            HE-->>IR: InboundResult(blocked=true)
        else Allowed (possibly modified)
            HE-->>IR: allowed=true, event

            IR->>Store: add_event() (status=DELIVERED)
            IR->>ER: broadcast(event)

            ER->>ER: For each target binding
            Note over ER: 1. Transcode content
            Note over ER: 2. Enforce max_length
            Note over ER: 3. on_event() for every receiver
            Note over ER: 4. deliver() for transports whose binding sends
            Note over ER: 5. Circuit breaker + rate limiter + retry

            ER-->>IR: BroadcastResult

            IR->>IR: Drain reentry events (AI responses)
            IR->>Store: Store tasks & observations
            IR->>Store: Update room activity timestamp
        end
        Note over IR,Store: Per-room lock released
    end
    IR->>AH: Run async hooks (AFTER_BROADCAST, lock released)
```

### Event Routing Decision Flow

For each target channel binding, the EventRouter applies this logic:

```mermaid
flowchart TD
    A[Event received] --> B0{Source bound in the room?}
    B0 -- No --> Z00["Store BLOCKED: source_unbound"]
    B0 -- Yes --> B{Source has write access?}
    B -- No --> Z["Store BLOCKED: source_read_only"]
    B -- Yes --> B2{Source is muted?}
    B2 -- Yes --> Z0["Store BLOCKED: source_muted"]
    B2 -- No --> C{Target is source?}
    C -- Yes --> Z2[Skip: don't echo to sender]
    C -- No --> D{Target has read access?}
    D -- No --> Z3[Skip: target cannot read]
    D -- Yes --> E{Visibility filter passes?}
    E -- No --> Z4[Skip: visibility mismatch]
    E -- Yes --> F[Transcode content for target]
    F --> G[Enforce max_length]
    G --> H["on_event() — all channels react"]
    H --> I{Channel category?}
    I -- Intelligence --> J[Collect response events]
    I -- Transport --> I2{Binding sends? OUTBOUND or BIDIRECTIONAL}
    I2 -- No --> Z6["Done: on_event() only"]
    I2 -- Yes --> K{Circuit breaker open?}
    K -- Yes --> Z5[Skip delivery: circuit open]
    K -- No --> L{Rate limit?}
    L -- Yes --> L2[Wait for token]
    L -- No --> M["deliver() with retry policy"]
    L2 --> M
    M --> N{Delivery succeeded?}
    N -- Yes --> O[Record success in breaker]
    N -- No --> P[Record failure in breaker]
    J --> Q{Muted?}
    Q -- Yes --> R[Suppress response events, keep tasks/observations]
    Q -- No --> S{Chain depth exceeded?}
    S -- Yes --> T[Block event, create observation]
    S -- No --> U[Queue reentry events]
```

Note: the three source checks run when the event is committed, before any target is considered: a refused event is stored `BLOCKED` with the reason in `blocked_by` and delivered to nobody. A source both read-only and muted is refused as `source_read_only`, the lasting cause.

Muted channels **do** receive events via `on_event()` and can produce side effects (tasks, observations). Only their `response_events` are suppressed. The RFC principle is: "muting silences the voice, not the brain."

### Reentry Drain Loop

When AI channels generate response events, these are processed in a drain loop within the same locked section:

```mermaid
flowchart TD
    A[Broadcast returns reentry events] --> B{Queue empty?}
    B -- Yes --> C[Done]
    B -- No --> D[Dequeue next reentry event]
    D --> D2["Write its source: the responder, OUTBOUND, depth + 1, responds_to"]
    D2 --> E[Store event]
    E --> F[Broadcast to all channels]
    F --> G[Store any blocked events]
    G --> H[Enqueue nested reentry events]
    H --> B
```

This ensures AI-to-AI conversations complete atomically within a single inbound pipeline call, bounded by the `max_chain_depth` limit.

The pipeline, not the channel, writes who a response comes from: its responder's channel id and type, direction `OUTBOUND`, the trigger's room, the trigger's chain depth plus one, `responds_to` the trigger (unless the response names the event it answers), and no idempotency key. A response that claims another source is committed as its responder's, with a warning. Every committed event gets a fresh id from the pipeline.

An event a hook injects (`InjectedEvent`) is not part of this loop's agent turns: it is committed after the event that caused it as a pass of its own, once the cause's locked section has released the room lock (a section of its own, the `BEFORE_BROADCAST` hooks, the reentry budget), so another event may commit between them; it is delivered to its transport targets only, fires `AFTER_BROADCAST`, and asks no agent, a realtime model among its targets taking it silently. See [Injected events](features.md#injected-events).

### Voice Pipeline

When a `VoiceChannel` is configured with a backend, STT, and TTS, the full real-time voice pipeline runs:

```mermaid
sequenceDiagram
    participant Client as Voice Client (Browser)
    participant VB as VoiceBackend (FastRTC)
    participant VC as VoiceChannel
    participant STT as STTProvider (Deepgram)
    participant HE as Hook Engine
    participant RK as RoomKit (inbound pipeline)
    participant AI as AIChannel
    participant TTS as TTSProvider (ElevenLabs)

    Client->>VB: Audio stream (WebSocket)
    VB->>VB: VAD: detect speech start
    VB->>VC: on_speech_start(session)
    VC->>HE: ON_SPEECH_START hooks

    VB->>VB: VAD: detect pause (speech end)
    VB->>VC: on_speech_end(session, audio_bytes)
    VC->>HE: ON_SPEECH_END hooks
    VC->>STT: transcribe(audio_chunk)
    STT-->>VC: "Hello, I need help"

    VC->>VB: send_transcription(session, text, "user")
    VC->>HE: ON_TRANSCRIPTION hooks (sync, can block/modify)

    VC->>RK: inbound pipeline (InboundMessage)
    RK->>AI: Event broadcast
    AI-->>RK: AI response text

    RK->>VC: deliver(event) with AI response
    VC->>HE: BEFORE_TTS hooks (sync, can modify)
    VC->>VB: send_transcription(session, text, "assistant")
    VC->>TTS: synthesize_stream(text)
    TTS-->>VC: AudioChunk stream
    VC->>VB: send_audio(session, stream)
    VB->>Client: mu-law audio (WebSocket)
    VC->>HE: AFTER_TTS hooks
```

---

## External Integrations

### AI Providers

| Provider | SDK | Purpose |
|---|---|---|
| Anthropic Claude | `anthropic>=1.8,<2` | Conversational AI responses via `AnthropicAIProvider` |
| OpenAI | `openai>=3,<4` | Conversational AI responses via `OpenAIAIProvider` |
| Google Gemini | `google-genai>=3.2,<4` | Conversational AI responses via `GeminiAIProvider` with native vision and function calling |
| Mistral AI | `mistralai>=2.0,<4` | Conversational AI responses via `MistralAIProvider` with streaming, vision, and function calling |

All AI providers support:
- **Per-room configuration** via binding metadata (system_prompt, temperature, max_tokens)
- **Function calling / tools** via the `AITool` model
- **Vision** (Gemini built-in, others configurable via `supports_vision`)

### Voice Providers

| Provider | SDK | Purpose |
|---|---|---|
| Sherpa-ONNX STT | `roomkit-providers[sherpa-onnx]>=0.11.0` | Local streaming and offline speech recognition |
| Gradium STT | `roomkit-providers>=0.10.0` | Mono PCM16 recognition via `GradiumSTTProvider` |
| Deepgram | `roomkit-providers>=0.9.0` | Streaming speech-to-text via `DeepgramSTTProvider` |
| ElevenLabs | `elevenlabs>=2.40,<2.72`, `websockets>=14.2` | Text-to-speech synthesis via `ElevenLabsTTSProvider` |
| FastRTC | `roomkit-providers[fastrtc]` | WebSocket and WebRTC audio via `FastRTCVoiceBackend`; WebRTC passthrough via `FastRTCRealtimeTransport` |
| Gemini Live | `google-genai>=3.2,<4` | Speech-to-speech AI via `GeminiLiveProvider` |
| OpenAI Realtime | `openai>=3,<4`, `websockets>=14.2`, `tiktoken>=0.7` | Speech-to-speech AI via `OpenAIRealtimeProvider` |

Voice providers use the same **lazy dependency loading** pattern as other providers -- the SDK is imported only when the provider is instantiated. The `roomkit-providers[fastrtc]` extra supplies a headless FastRTC transport without Gradio.

### Communication Providers

| Provider | SDK | Channel | Features |
|---|---|---|---|
| VoiceMeUp | `roomkit-providers` | SMS/MMS | Delivery, webhook ingestion, MMS aggregation |
| Twilio | `roomkit-providers` | SMS/MMS, RCS | Delivery, signature verification (HMAC-SHA1) |
| Telnyx | `roomkit-providers` | SMS/MMS, RCS | Delivery, capability check, signature verification (ED25519) |
| Sinch | `roomkit-providers` | SMS/MMS | Delivery, signature verification (HMAC-SHA1) |
| Elastic Email | `roomkit-providers` | Email | Email delivery |
| SendGrid | `roomkit-providers` | Email | Email delivery |
| Facebook Messenger | `roomkit-providers` | Messenger | Delivery, signature verification and webhook parsing |
| Telegram Bot API | `roomkit-providers` | Telegram | Delivery, message updates, webhook verification and parsing |

All external providers use **lazy dependency loading** -- the SDK is only imported when the specific provider class is instantiated. This keeps the core library lightweight with only `pydantic`, `pyyaml` (skill frontmatter) and `httpx2` (the HTTP client) as hard dependencies.

---

## Infrastructure and Deployment

### Runtime Requirements

- **Python 3.12+** (tested on 3.12 and 3.13)
- **AsyncIO** event loop (all I/O is async/await)
- The optional `roomkit-providers` extension handles Twilio and Telnyx messaging and signature verification

### Deployment Topology

RoomKit is a **library, not a standalone service**. It is designed to be embedded into a host application (e.g., a FastAPI or Starlette server). Typical deployment:

```mermaid
graph LR
    subgraph Host Application
        API["HTTP API (FastAPI)"]
        WS_SRV["WebSocket Server"]
        WH["Webhook Handlers"]
        RK["RoomKit Instance"]
        DB["Database"]
    end

    Client["Web/Mobile Client"] --> API
    Client --> WS_SRV
    Provider["SMS/Email/RCS Provider"] --> WH

    API --> RK
    WS_SRV --> RK
    WH --> RK
    RK --> DB
```

### Packaging

- **Build system:** Hatchling
- **Distribution:** Wheel (`py3-none-any`)
- **Package manager:** uv (with `pyproject.toml` + `uv.lock`)
- **PEP 561 compliant:** Ships with `py.typed` marker for downstream type checking
- **AI documentation:** Ships with `AGENTS.md` and `llms.txt` for LLM/AI agent consumption

---

## Scalability Considerations

### Concurrency Model

- **Room-level locking** via `RoomLockManager` ensures atomic event processing per room while allowing full concurrency across rooms. The `InMemoryLockManager` uses LRU eviction (max 1024 locks) to bound memory usage.
- **Async I/O** throughout -- no blocking calls, suitable for high-concurrency event loops.
- **Parallel broadcast** -- event delivery to multiple channels runs concurrently via `asyncio.gather()`.
- **Configurable timeouts** -- Identity resolution (default 10s) and locked processing (default 30s) both have enforced timeouts to prevent resource starvation.

### Resilience Patterns

| Pattern | Implementation | Purpose |
|---|---|---|
| **Circuit Breaker** | `CircuitBreaker` (closed/open/half-open) | Isolate failing providers; auto-recovery after timeout (default 60s, trips after 5 consecutive failures) |
| **Rate Limiting** | `TokenBucketRateLimiter` | Per-channel token bucket; configurable per-second/minute/hour limits with wait-based backpressure |
| **Retry with Backoff** | `retry_with_backoff` | Exponential backoff (`base * exponential_base^attempt`, capped at `max_delay_seconds`) for transient failures |
| **Chain Depth Limit** | `max_chain_depth` (default 5) | Prevent infinite event loops from AI reentry, streamed or buffered: an agent whose answer would reach the limit is not asked, and a BLOCKED record with an observation stands in for it |
| **Idempotency** | `idempotency_key` on events, unique per room and source channel | Prevent duplicate processing (checked inside room lock to avoid TOCTOU races); a redelivery returns the original event, blocked again when the room blocked it |
| **Process Timeout** | `process_timeout` (default 30s) | One deadline from the call's start to its decision — routing (the identity read, the router, step 2's lock waits), context build, `handle_inbound`, identity, the off-lock checks, the wait for the room lock and the gates inside it. A room step 2 creates, and the commit, sit outside it |
| **Reentry Budget** | `10 × max_chain_depth` passes per cascade | Bound what one event sets off: its answers, its hooks' injected events, and what the room's own work (a hook, a parse, a delivery, a turn) sends into the room; past it a `BLOCKED` `reentry_loop_cap` record, or a refused message |
| **Identity Timeout** | `identity_timeout` (default 10s) | Prevent slow identity resolvers from blocking the pipeline |

### Horizontal Scaling

The `ConversationStore`, `RoomLockManager`, and `RealtimeBackend` ABCs are the extension points for distributed deployments:

- Replace `InMemoryStore` with a shared backend (PostgreSQL, Redis) for persistent state across replicas
- Replace `InMemoryLockManager` with a distributed lock (Redis, Postgres advisory locks) for multi-process deployments
- Replace `InMemoryRealtime` with Redis pub/sub or NATS for distributed ephemeral events
- The `InboundRoomRouter` is also pluggable for custom routing strategies

### Backpressure

RoomKit does not enforce a global concurrency limit on `process_inbound()` calls. Each call acquires a per-room lock internally, but across different rooms, processing is fully concurrent. The host application should apply upstream concurrency control:

```python
# Semaphore-based backpressure
semaphore = asyncio.Semaphore(100)

async def handle_webhook(message: InboundMessage) -> InboundResult:
    async with semaphore:
        return await kit.process_inbound(message)
```

---

## Security Architecture

### Authentication and Authorization

RoomKit operates at the **library level** and delegates authentication to the host application. The security model within RoomKit is based on:

1. **Channel Access Control** -- Each `ChannelBinding` specifies an `Access` level:
   - `READ_WRITE` -- Full send and receive
   - `READ_ONLY` -- Observe events, cannot send
   - `WRITE_ONLY` -- Send events, does not receive broadcasts
   - `NONE` -- Channel is attached but inactive

2. **Visibility Filtering** -- Events can be scoped via the `visibility` field:
   - `"all"` -- Visible to all channels
   - `"none"` -- Visible to no channels
   - `"internal"` -- Visible to no channels, as `"none"`; marks a record the framework wrote, so only the framework writes it (refused at every door, put back after a hook's modify, a channel's answer carrying it stored `"none"`)
   - `"transport"` -- Only visible to transport channels
   - `"intelligence"` -- Only visible to intelligence channels
   - `"channel-a,channel-b"` -- Comma-separated list of specific channel IDs
   - `"channel-a"` -- Single channel ID

   A value is written back in its normal form (ids sorted, each once); an empty value, an empty item or a keyword inside a list raises `ValueError`, and `register_channel` refuses a channel id a visibility cannot name (a keyword, an id holding a comma, or one with surrounding whitespace). An event is committed with its own visibility intersected with its source binding's, and the stored value is the whole answer: a binding changed later changes no past event.

3. **Muting** -- Channels can be muted per-room, suppressing their response events without detaching. Muted channels still receive events and produce side effects (tasks, observations).

4. **Direction Control** -- A binding's direction (`INBOUND`, `OUTBOUND`, `BIDIRECTIONAL`; its channel's unless the attachment names one) decides delivery, not reception: every receiver gets `on_event()`, and only a transport whose binding sends (`OUTBOUND` or `BIDIRECTIONAL`) also gets `deliver()` and live streams. Direction never filters an intelligence channel. An event's own direction (`EventSource.direction`) is `INBOUND` or `OUTBOUND`, never both.

### Data Protection

- **SecretStr for credentials** -- All provider configurations (API keys, tokens) use Pydantic's `SecretStr` type, preventing accidental logging or serialization of secrets.
- **No credential storage** -- RoomKit does not persist credentials; they are passed at provider initialization.
- **Blocked event audit trail** -- Events blocked by hooks are stored with `status=BLOCKED`, the blocking hook name in `blocked_by`, and the reason. This provides a complete audit trail.
- **Framework events** -- All significant actions (room created, channel attached, event blocked, delivery failed, chain depth exceeded, process timeout) emit `FrameworkEvent` objects for observability.
- **Webhook signature verification** -- Providers support signature verification (Telnyx ED25519, Twilio/Sinch HMAC-SHA1).

### Hook Security

- **Sync hooks** execute sequentially in priority order, stopping on the first `block` result. This ensures deterministic, auditable content filtering.
- **Async hooks** run concurrently with configurable timeouts (default 30s), preventing runaway hook functions from blocking the pipeline.
- **Hook errors** are logged and collected as `hook_errors` in the pipeline result, then emitted as framework events, but do not crash the pipeline.
- **Per-room hooks** allow dynamic hook management scoped to specific conversations.
- **Hook filtering** -- Hooks can be filtered by `channel_types`, `channel_ids`, and `directions` to run only for specific event sources, and by `event_types` to run only for given `EventType` values. Every filter must pass; a filtered-out hook is not called at all, so it costs neither its body nor its timeout budget.

### Identity Resolution

- Pluggable `IdentityResolver` supports multi-step identification workflows with a configurable timeout (default 10s)
- Statuses: `IDENTIFIED`, `PENDING`, `AMBIGUOUS`, `UNKNOWN`, `CHALLENGE_SENT`, `REJECTED`
- Hooks (`ON_IDENTITY_UNKNOWN`, `ON_IDENTITY_AMBIGUOUS`) allow custom challenge/verification flows
- Identity hooks can resolve, challenge, or reject -- challenge hooks can inject verification messages back to the sender
- Identity hooks support the same filtering as regular hooks (`channel_types`, `channel_ids`, `directions`)
- Identity is tracked per-participant per-room for audit compliance
- Participants can be manually resolved via `resolve_participant()` after the fact
- Identity resolution can be restricted to specific channel types via `identity_channel_types` parameter
