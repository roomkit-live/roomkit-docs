# Technical Documentation

Run Python examples from [`roomkit-examples/python/`](https://github.com/roomkit-live/roomkit-examples/tree/main/python).

## Technology Stack

| Category | Technology | Version |
|---|---|---|
| **Language** | Python | >= 3.12 |
| **Data Validation** | Pydantic | >= 2.9 |
| **Skill frontmatter** | PyYAML | >= 6 |
| **HTTP Client** | httpx2 | >= 2.17, < 3 |
| **Chat, classifiers, images, remote vision and messaging** | roomkit-providers | >= 0.6.0 (optional) |
| **Phone Validation** | phonenumbers | >= 8.13 (optional) |
| **Voice - FastRTC** | fastrtc + numpy | latest (optional) |
| **Voice - STT** | Sherpa-ONNX STT (roomkit-providers) | >= 0.11.0 with sherpa-onnx-core 2.0.4 (optional) |
| **Voice - STT** | Gradium STT (roomkit-providers) | >= 0.10.0 (optional) |
| **Voice - STT** | Deepgram STT (roomkit-providers) | >= 0.9.0 (optional) |
| **Voice - TTS** | ElevenLabs (elevenlabs SDK + websockets) | >= 2.40, < 2.72 / >= 14.2 (optional) |
| **Build System** | Hatchling | latest |
| **Package Manager** | uv | latest |
| **Test Framework** | pytest | >= 8.0 |
| **Async Testing** | pytest-asyncio | >= 0.24 |
| **Coverage** | pytest-cov | >= 5.0 |
| **Type Checker** | ty | >= 0.0.26 |
| **Linter/Formatter** | Ruff | >= 0.6 |
| **Git Hooks** | pre-commit | >= 3.8 |
| **Documentation** | MkDocs + Material | >= 1.6 / >= 9.5 |
| **API Docs** | mkdocstrings[python] | >= 0.27 |
| **CI/CD** | GitHub Actions | -- |

---

## Project Structure

The `roomkit` repository, by directory. The documentation lives in its own
repository, `roomkit-docs`.

```
roomkit/
├── .github/workflows/ci.yml       # CI: lint, type check, security scan, tests
├── src/roomkit/                   # The library
│   ├── __init__.py                # Public API (__all__)
│   ├── core/                      # Framework: RoomKit orchestrator, pipelines, routing
│   │   ├── framework.py           # RoomKit (composed from mixins/)
│   │   ├── mixins/                # Inbound pipeline, channel ops, room lifecycle, hooks API, …
│   │   ├── hooks.py               # HookEngine (sync/async pipelines)
│   │   ├── event_router.py        # EventRouter (broadcast + delivery)
│   │   ├── inbound_router.py      # InboundRoomRouter (finds the target room)
│   │   ├── transcoder.py          # DefaultContentTranscoder
│   │   ├── circuit_breaker.py     # CircuitBreaker (fault isolation)
│   │   ├── rate_limiter.py        # TokenBucketRateLimiter
│   │   ├── retry.py               # retry_with_backoff()
│   │   └── locks.py               # RoomLockManager + InMemoryLockManager
│   ├── channels/                  # Channel ABC, TransportChannel, factories (SMSChannel, …),
│   │                              # WebSocket, AI, Voice, RealtimeVoice, ACP, CLI, …
│   ├── models/                    # Pydantic models: events, rooms, bindings, hooks, identity, …
│   ├── providers/                 # Messaging and AI providers: ABCs (ai/, sms/, email/, rcs/,
│   │                              # whatsapp/, http/) and one directory per vendor
│   ├── voice/                     # Voice subsystem
│   │   ├── backends/              # Audio transports (FastRTC, RTP, SIP, local, mock, …)
│   │   ├── stt/                   # Speech-to-text providers
│   │   ├── tts/                   # Text-to-speech providers
│   │   ├── pipeline/              # Audio stages: resampler, AEC, AGC, denoiser, VAD, turn,
│   │   │                          # diarization, DTMF, recorder, …
│   │   └── realtime/              # Speech-to-speech providers and transports
│   ├── video/                     # Video transport, vision AI, avatars
│   ├── conference/                # Conference (SFU orchestration)
│   ├── orchestration/             # Multi-agent orchestration
│   ├── speaking/                  # Speaking turns: speak, offer or stay silent
│   ├── tasks/                     # Background tasks through child rooms
│   ├── tools/                     # Tool utilities (MCPToolProvider, compose_tool_handlers)
│   ├── skills/                    # Agent Skills
│   ├── classifiers/               # Typed questions answered with probabilities
│   ├── memory/                    # Memory providers for AI context
│   ├── knowledge/                 # Knowledge retrieval sources
│   ├── scoring/                   # Conversation scoring
│   ├── identity/                  # IdentityResolver ABC + mock
│   ├── store/                     # ConversationStore ABC: in-memory, SQLite, PostgreSQL
│   ├── delivery/                  # Persistent delivery backend
│   ├── realtime/                  # Ephemeral events: in-memory and Redis backends
│   ├── sources/                   # Event-driven sources (WebSocket, SSE, WhatsApp Personal, …)
│   ├── recorder/                  # Room-level media recording
│   ├── telemetry/                 # Telemetry providers
│   ├── console/                   # Terminal displays for agent development
│   ├── sandbox/                   # Sandbox execution integration
│   ├── webrtc/                    # Vendored WebRTC transport
│   └── ai_docs.py                 # get_llms_txt(), get_agents_md(), …
├── tests/                         # Test suite (unit, integration, stress)
├── examples/                      # Guide to the roomkit-examples repository
├── benchmarks/                    # Chat benchmarks
├── scripts/                       # Release, model catalog check, llms-full.txt build, …
├── docs/c7/                       # Topic pages assembled into llms-full.txt
├── AGENTS.md                      # Context for AI coding assistants
├── llms.txt                       # Documentation index for LLMs
├── llms-full.txt                  # Topic pages in one file, for LLMs
├── CHANGELOG.md                   # Release notes
├── pyproject.toml                 # Project configuration and extras
├── uv.lock                        # Dependency lock file
├── Makefile                       # Development commands (make all, make docs, …)
└── .pre-commit-config.yaml        # Pre-commit hooks
```

---

## Data Models

All models inherit from `pydantic.BaseModel` with Pydantic v2 validation.

A record's timestamps (`created_at`, `updated_at`, `closed_at`, a delivery status's `timestamp`) hold their instant in UTC: a value given with an offset is converted, one without an offset is read as UTC. Compare them with timezone-aware datetimes (`datetime.now(UTC)`); a naive `datetime` raises.

### Room

```python
class Room(BaseModel):
    id: str
    organization_id: str | None
    status: RoomStatus          # ACTIVE | PAUSED | CLOSED | ARCHIVED
    created_at: datetime
    updated_at: datetime
    paused_at: datetime | None  # when it paused; None unless PAUSED
    closed_at: datetime | None
    timers: RoomTimers
    metadata: dict[str, Any]
    event_count: int
    latest_index: int | None    # None while the room has no event
```

### RoomEvent

```python
class RoomEvent(BaseModel):
    id: str                     # UUID hex; the pipeline gives each committed event a fresh one
    room_id: str
    type: EventType             # MESSAGE, SYSTEM, TYPING, etc.
    source: EventSource
    content: EventContent       # Discriminated union (see below)
    status: EventStatus         # PENDING | DELIVERED | READ | FAILED | BLOCKED
    blocked_by: str | None
    visibility: str             # "all", "none", "internal", "transport", "intelligence" or channel ids
    index: int
    chain_depth: int            # Reentry depth for loop prevention
    parent_event_id: str | None
    correlation_id: str | None
    idempotency_key: str | None  # unique per room and source channel
    created_at: datetime        # UTC
    metadata: dict[str, Any]
    channel_data: ChannelData
    delivery_results: dict[str, Any]
```

### Content Types (Discriminated Union)

```python
EventContent = Annotated[
    TextContent          # Plain text with optional language
    | RichContent        # HTML/Markdown with buttons, cards, quick replies
    | MediaContent       # File attachment (URL, MIME type, caption)
    | LocationContent    # Lat/lng with label and address
    | AudioContent       # Audio file with optional transcript
    | VideoContent       # Video file with optional thumbnail
    | CompositeContent   # Multi-part combining multiple types (max depth 5)
    | SystemContent      # System messages with code and data
    | TemplateContent,   # Pre-approved templates (WhatsApp Business)
    Field(discriminator="type"),
]
```

### ChannelBinding

```python
class ChannelBinding(BaseModel):
    channel_id: str
    room_id: str
    channel_type: ChannelType
    category: ChannelCategory   # TRANSPORT | INTELLIGENCE
    direction: ChannelDirection  # INBOUND | OUTBOUND | BIDIRECTIONAL: whether deliver() is called
    access: Access              # READ_WRITE | READ_ONLY | WRITE_ONLY | NONE
    muted: bool
    visibility: str
    participant_id: str | None
    last_read_index: int | None
    attached_at: datetime
    capabilities: ChannelCapabilities
    rate_limit: RateLimit | None
    retry_policy: RetryPolicy | None
    metadata: dict[str, Any]
```

### ChannelCapabilities

```python
class ChannelCapabilities(BaseModel):
    media_types: list[ChannelMediaType]
    max_length: int | None
    caption_max_length: int | None
    supports_threading: bool
    supports_reactions: bool
    supports_read_receipts: bool
    supports_typing: bool
    supports_templates: bool
    supports_rich_text: bool
    supports_buttons: bool
    max_buttons: int | None
    supports_cards: bool
    supports_quick_replies: bool
    supports_media: bool
    supported_media_types: list[str]
    max_media_size_bytes: int | None
    supports_audio: bool
    supports_video: bool
```

### DeliveryStatus

```python
class DeliveryStatus(BaseModel):
    """Status update for an outbound message from a provider webhook."""
    provider: str               # e.g., "telnyx", "twilio"
    message_id: str             # Provider's unique message identifier
    status: str                 # e.g., "sent", "delivered", "failed"
    recipient: str              # Phone number/address sent to
    sender: str                 # Phone number/address sent from
    error_code: str | None      # Provider-specific error code
    error_message: str | None   # Human-readable error message
    timestamp: datetime | None  # When the status was reported (UTC)
    raw: dict[str, Any]         # Original webhook payload
```

### AI Models

```python
class AITool(BaseModel):
    """Tool definition for function calling."""
    name: str
    description: str
    parameters: dict[str, Any]

class AIToolCall(BaseModel):
    """A tool call from the AI response."""
    id: str
    name: str
    arguments: dict[str, Any]

class AIContext(BaseModel):
    """Context passed to AI provider for generation."""
    messages: list[AIMessage]
    system_prompt: str | None
    temperature: float
    max_tokens: int
    tools: list[AITool]                 # Function calling definitions
    room: RoomContext | None
    target_capabilities: ChannelCapabilities | None
    target_media_types: list[ChannelMediaType]

class AIResponse(BaseModel):
    """Response from an AI provider."""
    content: str
    finish_reason: FinishReason | None  # stop, tool_calls, length, content_filter,
                                        # refusal, malformed_call, unexpected_call, error
    usage: dict[str, int]
    tool_calls: list[AIToolCall]        # Function calls to execute
    tasks: list[Task]
    observations: list[Observation]
```

### Voice Models

```python
class VoiceSessionState(StrEnum):
    CONNECTING, ACTIVE, PAUSED, ENDED

class VoiceCapability(Flag):
    NONE = 0
    INTERRUPTION = auto()      # Can cancel audio playback
    PARTIAL_STT = auto()       # Provides partial transcription
    VAD_SILENCE = auto()       # Emits silence detection events
    VAD_AUDIO_LEVEL = auto()   # Emits audio level events
    BARGE_IN = auto()          # Detects user interrupts TTS

@dataclass
class VoiceSession:
    id: str
    room_id: str
    participant_id: str
    channel_id: str
    state: VoiceSessionState
    created_at: datetime
    metadata: dict[str, Any]       # Contains input/output sample rates

@dataclass
class AudioChunk:
    data: bytes
    sample_rate: int = 16000
    channels: int = 1
    format: str = "pcm_s16le"
    timestamp_ms: int | None = None
    is_final: bool = False

@dataclass(frozen=True)
class BargeInEvent:
    """User started speaking while TTS was playing."""
    session: VoiceSession
    interrupted_text: str
    audio_position_ms: int
    timestamp: datetime

@dataclass(frozen=True)
class TTSCancelledEvent:
    session: VoiceSession
    reason: Literal["barge_in", "explicit", "disconnect", "error"]
    text: str
    audio_position_ms: int
    timestamp: datetime
```

### Enums

| Enum | Values |
|---|---|
| `ChannelType` | `sms`, `mms`, `rcs`, `email`, `whatsapp`, `websocket`, `ai`, `voice`, `push`, `messenger`, `telegram`, `webhook`, `system` |
| `ChannelCategory` | `transport`, `intelligence` |
| `ChannelDirection` | `inbound`, `outbound`, `bidirectional` |
| `EventDirection` | `inbound`, `outbound` (an event's `source.direction`; never both ways) |
| `ChannelMediaType` | `text`, `rich`, `media`, `audio`, `video`, `location`, `template` |
| `EventType` | `message`, `system`, `typing`, `read_receipt`, `delivery_receipt`, `presence`, `reaction`, `edit`, `delete`, `participant_joined`, `participant_left`, `participant_identified`, `channel_attached`, `channel_detached`, `channel_muted`, `channel_unmuted`, `channel_updated`, `task_created`, `observation` |
| `EventStatus` | `pending`, `delivered`, `read`, `failed`, `blocked` |
| `RoomStatus` | `active`, `paused`, `closed`, `archived` |
| `Access` | `read_write`, `read_only`, `write_only`, `none` |
| `IdentificationStatus` | `identified`, `pending`, `ambiguous`, `unknown`, `challenge_sent`, `rejected` |
| `ParticipantRole` | `owner`, `agent`, `member`, `observer`, `bot` |
| `ParticipantStatus` | `active`, `inactive`, `left`, `banned` |
| `TaskStatus` | `pending`, `in_progress`, `completed`, `failed`, `cancelled` |
| `HookTrigger` | `before_broadcast`, `after_broadcast`, `on_channel_attached`, `on_channel_detached`, `on_channel_muted`, `on_channel_unmuted`, `on_room_created`, `on_room_paused`, `on_room_closed`, `on_identity_ambiguous`, `on_identity_unknown`, `on_participant_identified`, `on_task_created`, `on_error`, `on_delivery_status`, `on_speech_start`, `on_speech_end`, `on_transcription`, `before_tts`, `after_tts`, `on_barge_in`, `on_tts_cancelled`, `on_partial_transcription`, `on_vad_silence`, `on_vad_audio_level` |
| `HookExecution` | `sync`, `async` |

---

## API Design

### Channel ABC

Every channel implements this interface:

```python
class Channel(ABC):
    channel_type: ChannelType
    category: ChannelCategory
    direction: ChannelDirection

    @abstractmethod
    async def handle_inbound(self, message: InboundMessage, context: RoomContext) -> RoomEvent:
        """Convert an inbound message into a RoomEvent."""

    @abstractmethod
    async def deliver(self, event: RoomEvent, binding: ChannelBinding, context: RoomContext) -> ChannelOutput:
        """Push an event to the external system (a transport whose binding sends)."""

    async def on_event(self, event: RoomEvent, binding: ChannelBinding, context: RoomContext) -> ChannelOutput:
        """React to an event; every receiver gets it (default: no-op)."""

    def capabilities(self) -> ChannelCapabilities:
        """Declare supported media types and features."""

    async def close(self) -> None:
        """Close the channel and its provider."""
```

### Voice ABCs

```python
class VoiceBackend(ABC):
    """Audio transport: WebSocket/WebRTC connections, VAD, session management."""

    @property
    @abstractmethod
    def name(self) -> str: ...

    @property
    def capabilities(self) -> VoiceCapability: ...

    @abstractmethod
    async def connect(self, room_id, participant_id, channel_id, *, metadata=None) -> VoiceSession: ...

    @abstractmethod
    async def disconnect(self, session: VoiceSession) -> None: ...

    @abstractmethod
    def on_speech_start(self, callback: SpeechStartCallback) -> None: ...

    @abstractmethod
    def on_speech_end(self, callback: SpeechEndCallback) -> None: ...

    @abstractmethod
    async def send_audio(self, session, audio: bytes | AsyncIterator[AudioChunk]) -> None: ...

    async def send_transcription(self, session, text, role="user") -> None: ...
    async def cancel_audio(self, session) -> bool: ...
    def is_playing(self, session) -> bool: ...

    # Enhanced callbacks (opt-in via capabilities)
    def on_partial_transcription(self, callback) -> None: ...
    def on_vad_silence(self, callback) -> None: ...
    def on_vad_audio_level(self, callback) -> None: ...
    def on_barge_in(self, callback) -> None: ...


class STTProvider(ABC):
    """Speech-to-text: transcribe audio to text."""

    @abstractmethod
    async def transcribe(self, audio: AudioContent | AudioChunk) -> str: ...

    async def transcribe_stream(self, audio_stream) -> AsyncIterator[TranscriptionResult]: ...
    async def close(self) -> None: ...


class TTSProvider(ABC):
    """Text-to-speech: synthesize text to audio."""

    @abstractmethod
    async def synthesize(self, text, *, voice=None) -> AudioContent: ...

    async def synthesize_stream(self, text, *, voice=None) -> AsyncIterator[AudioChunk]: ...
    async def close(self) -> None: ...
```

### RoomKit Public API

The `RoomKit` orchestrator exposes these public methods, organized by mixin:

```python
class RoomKit(InboundMixin, ChannelOpsMixin, RoomLifecycleMixin, HelpersMixin):
    def __init__(
        self,
        store=None,                    # ConversationStore (default: InMemoryStore)
        identity_resolver=None,        # IdentityResolver
        identity_channel_types=None,   # Restrict identity resolution to channel types
        inbound_router=None,           # InboundRoomRouter
        lock_manager=None,             # RoomLockManager (default: InMemoryLockManager)
        realtime=None,                 # RealtimeBackend (default: InMemoryRealtime)
        max_chain_depth=5,             # Max AI reentry depth
        identity_timeout=10.0,         # Timeout for identity resolution (seconds)
        process_timeout=30.0,          # Timeout for locked processing (seconds)
    )

    # --- Properties ---
    @property
    def store(self) -> ConversationStore
    @property
    def hook_engine(self) -> HookEngine
    @property
    def realtime(self) -> RealtimeBackend

    # --- Inbound processing (InboundMixin) ---
    async def process_inbound(self, message: InboundMessage) -> InboundResult

    # --- Webhook handling ---
    async def process_webhook(self, meta: WebhookMeta, channel_id: str) -> None
    async def process_delivery_status(self, status: DeliveryStatus) -> None

    # --- Channel management (ChannelOpsMixin) ---
    def register_channel(self, channel: Channel) -> None
    async def attach_channel(self, room_id, channel_id, channel_type=None,
                             category=TRANSPORT, access=READ_WRITE,
                             visibility="all", **kwargs) -> ChannelBinding
    async def detach_channel(self, room_id, channel_id) -> bool
    async def mute(self, room_id, channel_id) -> ChannelBinding
    async def unmute(self, room_id, channel_id) -> ChannelBinding
    async def set_visibility(self, room_id, channel_id, visibility) -> ChannelBinding
    async def set_access(self, room_id, channel_id, access) -> ChannelBinding
    async def update_binding_metadata(self, room_id, channel_id, metadata) -> ChannelBinding
    def get_channel(self, channel_id) -> Channel | None
    def list_channels(self) -> list[Channel]
    async def get_binding(self, room_id, channel_id) -> ChannelBinding
    async def list_bindings(self, room_id) -> list[ChannelBinding]

    # --- Room lifecycle (RoomLifecycleMixin) ---
    async def create_room(self, room_id=None, metadata=None) -> Room
    async def get_room(self, room_id) -> Room
    async def close_room(self, room_id) -> Room    # CLOSED: as stored; ARCHIVED: raises
    async def archive_room(self, room_id) -> Room
    async def update_room_metadata(self, room_id, metadata) -> Room  # merges its keys
    # create_room and update_room_metadata drop a key only the framework writes
    # (roomkit:*, author_register, _speak_queue_results) with a warning, and
    # write the rest (RFC §5.1, §14.1)
    async def ensure_participant(self, room_id, channel_id, participant_id,
                                 display_name=None) -> Participant
    async def resolve_participant(self, room_id, participant_id, identity_id,
                                  resolved_by="manual") -> Participant

    # Room timers (RFC §5.1), applied by every locked operation too
    async def check_room_timers(self, room_id) -> Room
    async def check_all_timers(self) -> list[Room]

    # --- Direct send ---
    async def send_event(self, room_id, channel_id, content,
                         event_type=MESSAGE, chain_depth=0) -> RoomEvent
    # A channel the kit does not register: ChannelNotRegisteredError, even one the
    # room still binds; a registered one the room does not bind: ChannelNotFoundError

    # --- Queries ---
    async def get_timeline(self, room_id, offset=0, limit=50,
                           visibility_filter=None) -> list[RoomEvent]
    async def list_tasks(self, room_id, status=None) -> list[Task]
    async def list_observations(self, room_id) -> list[Observation]

    # --- WebSocket lifecycle (organization_id= scopes each to a tenant, RFC §17.2) ---
    async def connect_websocket(self, channel_id, connection_id, send_fn, *, room_id,
                                stream_send_fn=None, organization_id=None) -> None
    def subscribe_websocket(self, channel_id, connection_id, room_id, *,
                            organization_id=None) -> None
    def unsubscribe_websocket(self, channel_id, connection_id, room_id, *,
                              organization_id=None) -> None
    async def disconnect_websocket(self, channel_id, connection_id, *,
                                   organization_id=None) -> None

    # --- Read tracking ---
    async def mark_read(self, room_id, channel_id, event_id) -> None
    async def mark_all_read(self, room_id, channel_id) -> None

    # --- Realtime (ephemeral events) ---
    async def publish_typing(self, room_id, user_id, is_typing=True, data=None, *,
                             organization_id=None) -> None
    async def publish_presence(self, room_id, user_id, status, *,
                               organization_id=None) -> None
    async def publish_read_receipt(self, room_id, user_id, event_id, *,
                                   organization_id=None) -> None
    async def subscribe_room(self, room_id, callback, *, organization_id=None) -> str
    async def unsubscribe_room(self, subscription_id) -> bool

    # --- Hook registration ---
    def hook(self, trigger, execution=SYNC, priority=0, name="", timeout=30.0,  # name unique per scope
             channel_types=None, channel_ids=None, directions=None,
             event_types=None) -> decorator
    def on(self, event_type: str) -> decorator      # Framework event handler
    def identity_hook(self, trigger, channel_types=None, channel_ids=None,
                       directions=None) -> decorator    # Identity resolution hook
    def on_delivery_status(self, fn) -> decorator   # Delivery status handler
    async def add_room_hook(self, room_id, trigger, execution, fn, priority=0, name="", *,
                            fail_closed=False, needs_lock=True,
                            organization_id=None) -> HookRegistration
    async def remove_room_hook(self, room_id, name, *, organization_id=None) -> bool
    async def enable_room_hook(self, room_id, name, *, organization_id=None) -> None
    async def disable_room_hook(self, room_id, name, *, organization_id=None) -> bool

    # --- Session lifecycle (voice / video) ---
    async def join(self, room_id, channel_id, *, session=None,
                   participant_id=None, metadata=None) -> VoiceSession | VideoSession
    async def leave(self, session: VoiceSession | VideoSession) -> None

    # --- Voice (deprecated, use join/leave) ---
    async def connect_voice(self, room_id, participant_id, channel_id, metadata=None) -> VoiceSession
    async def disconnect_voice(self, session: VoiceSession) -> None
    async def transcribe(self, audio: AudioContent) -> str
    async def synthesize(self, text: str, voice=None) -> AudioContent

    # --- Context manager ---
    async def close(self) -> None
    async def __aenter__(self) -> RoomKit
    async def __aexit__(self, ...) -> None
```

### ConversationStore ABC

The storage interface defines 30 abstract methods across 8 categories:

| Category | Methods |
|---|---|
| **Rooms** | `create_room`, `get_room`, `update_room`, `delete_room`, `list_rooms`, `find_rooms`, `find_latest_room`, `find_room_id_by_channel`, `find_room_ids_by_channel`, `find_room_id_by_binding`, `find_room_id_by_participant` (the last three non-abstract, with a fallback) |
| **Events** | `add_event`, `get_event`, `list_events`, `check_idempotency`, `get_event_by_idempotency_key`, `get_event_count` |
| **Bindings** | `add_binding`, `get_binding`, `update_binding`, `remove_binding`, `list_bindings` |
| **Participants** | `add_participant`, `get_participant`, `update_participant`, `list_participants` |
| **Identities** | `create_identity`, `get_identity`, `resolve_identity`, `link_address`, `unlink_address` (non-abstract) |
| **Tasks** | `add_task`, `get_task`, `list_tasks`, `update_task` |
| **Observations** | `add_observation`, `list_observations` |
| **Read Tracking** | `mark_read`, `mark_all_read`, `get_unread_count` |

An idempotency key is unique per room and per source channel: `check_idempotency(room_id, key, *, channel_id)` and `get_event_by_idempotency_key(room_id, key, *, channel_id)` take the channel as a keyword-only argument, which a custom store must accept.

The routing lookups `find_room_ids_by_channel`, `find_room_id_by_binding` and `find_room_id_by_participant` take a keyword-only `organization_id` that keeps the rooms of that organization only (`None` reads every room), which a custom store overriding them must accept. An address belongs to one identity per organization and channel type: `link_address` and `create_identity` refuse an address another identity of the organization holds with `AddressLinkedError`, and `link_address` refuses an unknown identity, or one of another organization, with `IdentityNotFoundError`.

---

## Configuration Management

### Provider Configuration

All provider configs use Pydantic models with `SecretStr` for sensitive values:

```python
class AnthropicConfig(BaseModel):
    api_key: SecretStr
    model: str
    max_tokens: int = 1024

class OpenAIConfig(BaseModel):
    api_key: SecretStr
    model: str
    max_tokens: int = 1024

class GeminiConfig(BaseModel):
    api_key: SecretStr
    model: str = "gemini-3.8-flash"
    max_tokens: int = 1024
    temperature: float = 1.0

class TelnyxConfig(BaseModel):
    api_key: SecretStr
    from_number: str
    messaging_profile_id: str | None = None
    timeout: float = 10.0

class TelnyxRCSConfig(BaseModel):
    api_key: SecretStr
    agent_id: str
    messaging_profile_id: str | None = None
    timeout: float = 10.0

class TwilioConfig(BaseModel):
    account_sid: str
    auth_token: SecretStr
    from_number: str

class VoiceMeUpConfig(BaseModel):
    username: str
    auth_token: SecretStr
    from_number: str
    base_url: str = "https://api.voicemeup.com/"
    timeout: float = 10.0

class ElasticEmailConfig(BaseModel):
    api_key: SecretStr
    from_email: str
    from_name: str | None = None
```

### RoomKit Initialization

The orchestrator accepts pluggable components via constructor arguments:

```python
kit = RoomKit(
    store=InMemoryStore(),              # Default
    identity_resolver=MyResolver(),     # Optional
    identity_channel_types={ChannelType.SMS},  # Restrict identity to SMS only
    inbound_router=MyRouter(),          # Default: DefaultInboundRoomRouter
    lock_manager=InMemoryLockManager(), # Default
    realtime=InMemoryRealtime(),        # Default
    max_chain_depth=5,                  # Default
    identity_timeout=10.0,              # Default (seconds)
    process_timeout=30.0,               # Default (seconds)
)
```

#### What `process_timeout` bounds

One deadline from the call's start to its decision (RFC Section 13.6):
routing, with the sender's identity it reads, the router and step 2's waits
for the room lock (the record of a routed sender, the attach of an unbound
channel), then the context build, the channel's `handle_inbound`, identity
resolution, the off-lock checks, the wait for the room lock and the gates
inside it. It is a single deadline, not a duration re-applied per region: 30
seconds means the caller waits 30 seconds, not 30 to route and 30 after. A
router or a lock that hangs holds the caller no longer than the bound.

Two boundaries are deliberate:

- **A room step 2 creates is completed whatever the deadline.** Its creation,
  its `ON_ROOM_CREATED` hooks (each within its own timeout) and its attach are
  the room's state, not the event's: the room stays when the event times out
  next. Step 2's attach or record of a sender in a room that exists is bounded
  on its wait for the lock only; past it the message is refused, never let in
  unrecorded or unattached.
- **The commit sits outside it.** Once the gates pass, the commit and the
  delivery set it hands to the lane run to completion. A timeout landing
  mid-commit would report a committed event as blocked, which Section 13.6
  forbids.

Expiry returns `InboundResult(blocked=True, reason="process_timeout")` and
emits the `process_timeout` framework event, whose `room_id` is `None` when the
deadline passed while the message was routed. Nothing of the event has been
written: the injected events, tasks and observations of the hooks that ran are
dropped with it. `send_event()`, whose result is the committed event, has no
blocked result to return: the same expiry, its read of the room and its wait
for the room lock included, emits the event and raises `ProcessTimeoutError`.

A regeneration (`regenerate_response()`) has no commit of its own: its event
is already in the timeline. `process_timeout` bounds its wait for the room
lock and its choice of the event to replay, never the re-broadcast, which runs
in the lane like any delivery. Expiry returns the same blocked result, and the
framework event carries `operation="regenerate"`.

!!! note "Custom lock managers"
    Because the wait for the room lock is inside the budget, a
    `RoomLockManager` must release cleanly when acquisition is cancelled.
    `InMemoryLockManager` does; an implementation backed by Redis or Postgres
    advisory locks needs to, or a room that timed out once queues every later
    event behind a lock nobody holds.

### Optional Dependencies

The core depends on `pydantic`, `pyyaml` (skill frontmatter) and `httpx2` (the
HTTP client). Everything else is an optional extra, loaded lazily: a provider
imports its SDK when it is built, and names the extra to install when the SDK
is missing. There are close to a hundred extras, so the list is not repeated
here; `pyproject.toml` is the reference. The conventions:

- **One extra per vendor**, named for the vendor (`anthropic`, `gemini`,
  `deepgram`, `twilio`), or for the vendor and the surface when one vendor has
  several (`realtime-openai`, `meta-stt`, `whatsapp-personal`).
- **An SDK whose next major release broke RoomKit is capped** below it, with the
  reason in a comment beside the pin.
- **Two aggregates**: `providers` pulls in the AI and messaging providers,
  and `all` adds the voice, video, storage and protocol extras on top of it.
- **An extra emptied when its providers moved onto the core's httpx2 is
  kept** (`httpx`, `sse`, `fluxions`), so an install line naming it still
  resolves.

For [direct provider imports](guides/migrating-providers.md), install `roomkit` and `roomkit-providers>=0.6.0`. The SDK keeps the named extras for compatibility. Here is an excerpt from the development branch of `pyproject.toml`.

```toml
[project.optional-dependencies]
httpx = []
anthropic = ["roomkit-providers>=0.6.0"]
openai = ["roomkit-providers>=0.6.0", "openai>=3,<4"]
gemini = ["roomkit-providers>=0.6.0", "google-genai>=3.2,<4"]
mistral = ["roomkit-providers>=0.6.0"]
websocket = ["websockets>=14.2"]
sse = []
```

---

## Build and Deployment

### Build System

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.version]
path = "src/roomkit/_version.py"

[tool.hatch.build.targets.wheel]
packages = ["src/roomkit"]
artifacts = ["*.md", "*.txt"]

[tool.hatch.build.targets.wheel.force-include]
"AGENTS.md" = "roomkit/AGENTS.md"
"llms.txt" = "roomkit/llms.txt"
```

### Development Commands (Makefile)

| Command | Action |
|---|---|
| `make install` | `uv sync --extra dev` |
| `make lint` | `uv run ruff check src/ tests/` |
| `make format` | `uv run ruff format src/ tests/` |
| `make typecheck` | `uv run ty check src/roomkit/` |
| `make test` | `uv run pytest -n auto --dist worksteal` (one worker per core) |
| `make test-changed` | `uv run pytest -n auto --dist worksteal --testmon --testmon-forceselect` (only the tests whose code changed since the last run) |
| `make coverage` | `uv run pytest -n auto --dist worksteal --cov=roomkit --cov-report=term-missing` |
| `make all` | `lint + typecheck + test` |
| `make clean` | Remove build artifacts, caches |

### CI/CD Pipeline (GitHub Actions)

The CI pipeline runs on push to `main` and on pull requests:

```yaml
jobs:
  lint:        # Ruff check + format check (Python 3.12)
  typecheck:   # mypy strict (Python 3.12)
  test:        # pytest with coverage, one worker per core (Python 3.12 + 3.13 matrix)
```

Coverage reports are uploaded as artifacts for the Python 3.12 run.

---

## Testing Strategy

### Test Organization

| Category | Path | Scope |
|---|---|---|
| **Unit** | `tests/test_*.py` | Individual components (models, enums, hooks, store, locks, circuit breakers, retry, rate limiting, public API) |
| **Channel** | `tests/test_channels/` | Channel implementations (websocket, sms, email, messenger, whatsapp, ai, http) |
| **Provider** | `tests/test_providers/` | Provider integrations (anthropic, openai, gemini, voicemeup, twilio, telnyx, sinch, rcs, elasticemail, http, messenger) |
| **Voice** | `tests/test_voice*.py`, `tests/test_fastrtc_realtime_transport.py` | Voice subsystem: STT/TTS mocks, VoiceBackend, VoiceChannel pipeline, FastRTCVoiceBackend, mu-law encoding, FastRTCRealtimeTransport |
| **Integration** | `tests/test_integration/` | Cross-component workflows (quickstart, AI assistant, human-AI, cross-channel, dynamic channels, observer, identity resolution, AI chain depth) |

### Test Configuration

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"           # All async tests run automatically
filterwarnings = ["error"]      # All warnings treated as errors

[tool.coverage.report]
show_missing = true
fail_under = 90                 # 90% minimum coverage required
```

### Testing Patterns

- **Mock providers** ship with the library (`MockAIProvider`, `MockSMSProvider`, `MockEmailProvider`, `MockHTTPProvider`, `MockMessengerProvider`, `MockTelegramProvider`, `MockWhatsAppProvider`, `MockRCSProvider`, `MockIdentityResolver`, `MockSTTProvider`, `MockTTSProvider`, `MockVoiceBackend`)
- **Shared fixtures** in `conftest.py` provide `InMemoryStore`, pre-built rooms, and event/binding factory helpers (`make_event()`, `make_binding()`)
- **All tests are async** using `pytest-asyncio` with `asyncio_mode="auto"`
- **Integration tests** cover multi-channel flows, AI chain depth limiting, identity resolution, cross-channel delivery, and dynamic channel attachment

### Key Test Scenarios

- Room lifecycle (create, pause, close with timers)
- Hook pipelines (sync block/allow/modify, async side effects, priority ordering, timeout handling, filtering)
- Cross-channel message routing and content transcoding
- AI channel reentry with chain depth limits
- AI per-room configuration and function calling
- Identity resolution with ambiguity handling and challenge flows
- Concurrent inbound processing with per-room locks
- Circuit breaker state transitions (closed/open/half-open)
- Rate limiter token refill behavior and wait semantics
- Idempotency key deduplication (checked inside room lock)
- Muted channel behavior (events received, responses suppressed, tasks/observations preserved)
- Visibility filtering (all, none, internal, transport, intelligence, specific channel IDs)
- Framework event emission for observability
- RCS provider functionality and SMS fallback
- MMS aggregation (VoiceMeUp split webhooks)
- Delivery status webhook handling
- Voice pipeline: speech end → STT → hooks → inbound → AI → TTS → audio
- VoiceBackend session lifecycle and callback registration
- FastRTCVoiceBackend: session management, mu-law encoding, WebSocket audio send
- FastRTCRealtimeTransport: session/handler mapping, audio queueing, DataChannel messaging, disconnect cleanup
- Barge-in detection and TTS cancellation
- Voice capability flags and enhanced callbacks

---

## Code Quality Tools

### Ruff (Linter + Formatter)

```toml
[tool.ruff]
target-version = "py312"
line-length = 99
src = ["src", "tests"]

[tool.ruff.lint]
select = ["E", "F", "I", "N", "UP", "B", "SIM"]
```

Rules enabled:
- **E** -- pycodestyle errors
- **F** -- pyflakes
- **I** -- isort (import sorting)
- **N** -- pep8-naming
- **UP** -- pyupgrade
- **B** -- flake8-bugbear
- **SIM** -- flake8-simplify

### mypy (Type Checker)

```toml
[tool.mypy]
python_version = "3.12"
strict = true
warn_return_any = true
warn_unused_configs = true

[[tool.mypy.overrides]]
module = ["google", "google.genai", "google.genai.*"]
ignore_missing_imports = true
```

The library is **PEP 561 compliant** (`py.typed` marker) and fully type-safe under strict mypy checking.

### Pre-commit Hooks

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    hooks:
      - id: ruff          # Lint check with --fix
      - id: ruff-format   # Format check
  - repo: https://github.com/pre-commit/mirrors-mypy
    hooks:
      - id: mypy          # Strict type check
```

---

## Development Environment Setup

```bash
# Clone the repository
git clone https://github.com/roomkit-live/roomkit.git
cd roomkit

# Install all dev dependencies (requires uv)
make install
# or: uv sync --extra dev

# Run the full quality gate
make all
# or individually:
make lint        # Check linting
make format      # Auto-format code
make typecheck   # Strict type checking
make test        # Run test suite
make coverage    # Coverage report (90% threshold)

# Run examples
uv run --locked python -m rooms.quickstart

# Build documentation
uv run mkdocs serve    # Local dev server
uv run mkdocs build    # Build to site/
```

---

## Key Architectural Patterns

### Mixin Composition

The `RoomKit` class uses multiple inheritance to separate concerns while maintaining a single public interface:

```python
class RoomKit(InboundMixin, ChannelOpsMixin, RoomLifecycleMixin, HelpersMixin):
    """Central orchestrator tying rooms, channels, hooks, and storage."""
```

Each mixin declares the shared state it requires via class-level type annotations (e.g., `_store: ConversationStore`), and the `RoomKit.__init__` initializes all shared state.

### Data-Driven Transport Channels

Instead of subclassing `Channel` for each transport type, a single `TransportChannel` class handles all transports via configuration:

```python
def SMSChannel(channel_id, *, provider=None, from_number=None, default_country_code=None):
    return TransportChannel(
        channel_id,
        ChannelType.SMS,
        provider=provider,
        capabilities=SMS_CAPABILITIES,
        country_code=default_country_code,
        defaults={"from_": from_number},
    )

def RCSChannel(channel_id, *, provider=None, fallback=True, default_country_code=None):
    return TransportChannel(
        channel_id,
        ChannelType.RCS,
        provider=provider,
        capabilities=RCS_CAPABILITIES,
        country_code=default_country_code,
        defaults={"fallback": fallback},
    )
```

The channel type's addressing (`addressing_of`, or `addressing=` given) names the binding metadata field that holds the delivery address: `phone_number` for SMS and RCS. `defaults` with `None` values are resolved from binding metadata at delivery time.

### Discriminated Union Content

Event content uses Pydantic's discriminator pattern for type-safe polymorphism without `isinstance` checks:

```python
EventContent = Annotated[
    TextContent | RichContent | MediaContent | ...,
    Field(discriminator="type"),
]
```

Each content type has a `type` literal field (e.g., `type: Literal["text"] = "text"`).

### Side Effects Model

Hooks and intelligence channels can produce three types of side effects:

- **InjectedEvent** -- Events a `BEFORE_BROADCAST` hook adds for specific channels (e.g., challenge messages), each committed after its cause, once the cause's section has released the room lock, as a pass of its own, and delivered to its transport targets; any other trigger drops them with a warning
- **Task** -- Work items with status tracking for human follow-up
- **Observation** -- Intelligence findings with category and confidence score

All side effects are collected during the pipeline and persisted after broadcast completes.

### Per-Room AI Configuration

AI channels support per-room configuration via binding metadata:

```python
await kit.attach_channel("room-1", "ai-bot",
    category=ChannelCategory.INTELLIGENCE,
    metadata={
        "system_prompt": "You are a legal assistant.",
        "temperature": 0.3,
        "max_tokens": 2048,
        "tools": [
            {
                "name": "search_cases",
                "description": "Search legal case database",
                "parameters": {
                    "type": "object",
                    "properties": {
                        "query": {"type": "string"},
                        "jurisdiction": {"type": "string"},
                    },
                },
            },
        ],
    },
)
```

---

## Known Technical Debt and Recommendations

### Partially Implemented Providers

The following providers have implementations but may need enhancement:

- **WhatsApp** -- Mock provider only; no production WhatsApp Business API integration

### Storage Layer

- **Backend-specific migrations** -- SQLite performs guarded versioned
  migrations and PostgreSQL runs additive schema setup, but custom stores still
  own their migration tooling.

### Missing Infrastructure Patterns

- **Distributed locking is PostgreSQL-specific** -- `InMemoryLockManager` is
  single-process; RoomKit ships `PostgresAdvisoryLockManager`, while other
  shared stores need a compatible custom lock manager.
- **No distributed realtime** -- `InMemoryRealtime` is single-process only. Multi-process deployments need Redis pub/sub or similar.
- **No event bus** -- Events are broadcast in-process. Cross-service event distribution would require an external message broker integration.

### Placeholder Channel Types

- All source files stay under 500 lines, maintaining readability
- The `__init__.py` exports a large public surface -- users can also import from a subpackage whose `__all__` lists the name (e.g., `from roomkit.channels import SMSChannel`); module paths are internal (see [Public API](public-api.md))
- The `ChannelType` enum includes `push` and `system` values that have no channel implementations yet (voice is now implemented via `VoiceChannel`)
