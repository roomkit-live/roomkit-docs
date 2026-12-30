# Buzz (Nostr) Channel

Run Python examples from [`roomkit-examples/python/`](https://github.com/roomkit-live/roomkit-examples/tree/main/python).

[Buzz](https://github.com/block/buzz) is a Nostr-based team workspace.
For text and reactions, use the native pair from `roomkit_providers.buzz.relay`.
`BuzzRelay` authenticates the agent, subscribes to one community channel and
passes messages to RoomKit. `Buzz(source)` signs replies with the same identity
and publishes them over the relay's HTTP bridge. RoomKit's `BuzzChannel` routes
the conversation to a room.

## Install

```bash
pip install roomkit "roomkit-providers>=0.32.0"
```

For a new key that still needs an invite, install `roomkit-providers[buzz]` for the
[`buzzkit` client](https://pypi.org/project/buzzkit/). Voice huddles also use
that extra. On the RoomKit development branch, the SDK imports
`BuzzRelaySource` and `BuzzProvider` resolve to the native `BuzzRelay`
and `Buzz` classes. Replace any access to `BuzzRelaySource.client` with
messages and reactions sent through the paired provider. Your existing
`BuzzConfig` and agent key still work.

## Join the community

Hosted Buzz communities are **closed relays**: the agent's key must be a member
before it can read or write. The membership-gate-exempt path is an **invite**:

1. A community owner/admin creates an invite in the Buzz app
   (**Community → Members → Create invite link**).
2. Claim it once for your agent key with `buzzkit`:

   ```python
   from buzzkit import BuzzClient, generate_keypair

   nsec, npub, _ = generate_keypair()   # your agent identity — store nsec securely
   client = BuzzClient("wss://your-community.communities.buzz.xyz", nsec)
   await client.claim_invite("https://your-community.communities.buzz.xyz/invite/<code>")
   ```

Then copy the target channel's UUID from the Buzz app.

## Wire it up

```python
from roomkit import BuzzChannel, RoomKit
from roomkit_providers.buzz.relay import Buzz, BuzzConfig, BuzzRelay

config = BuzzConfig(
    relay_url="wss://your-community.communities.buzz.xyz",
    private_key="nsec1...",                     # the agent's Nostr secret
)
source = BuzzRelay(config, "buzz-main", relay_channel_id="<channel-uuid>")
provider = Buzz(source)

kit = RoomKit()
kit.register_channel(BuzzChannel("buzz-main", provider=provider))
await kit.create_room(room_id="buzz-room")
await kit.attach_channel(
    "buzz-room", "buzz-main", group=True, metadata={"buzz_channel_id": "<channel-uuid>"}
)
await kit.attach_source("buzz-main", source)    # connects + subscribes
```

Register one channel per Buzz channel you want to bridge, and bind each to its
room. A Buzz channel is a group conversation, so its binding is declared
`group=True`: without it the default router gives each new member a room of
their own (RFC §10.4). The recipient key `buzz_channel_id` resolves the target Buzz channel UUID
at delivery time.

## Inbound messages

Each Nostr event is parsed by
`roomkit_providers.buzz.relay.parse_buzz_event` into a RoomKit
`InboundMessage`:

- **Text** (kind-9 stream message) → `TextContent`.
- The sender's Nostr pubkey becomes `sender_id` (resolved to a participant).
- The Nostr event id becomes `external_id` and `idempotency_key`.
- **Threads** (NIP-10): the thread ROOT event id becomes `thread_id` (flat
  two-level model, like Slack's `thread_ts`), and the immediate parent lands in
  `metadata["nostr_reply_to"]`.

The agent's own events are always dropped (no echo loop;
`BuzzConfig.ignore_own=True`). Metadata includes `nostr_event_id`, `nostr_kind`,
and `buzz_channel_id`.

The relay is not trusted: every event it hands over is checked first, and one
whose id or signature does not verify (or that does not parse as a Nostr event)
is dropped with a warning, before it can be a message, a reaction or an owner
command. Block's buzz-acp checks its events the same way.

### Reactions

Reactions live **outside the message pipeline** — the same contract as the
Discord and WhatsApp channels. Pass an `on_event` callback to the source to
receive them (this widens the subscription to kinds 9 + 7 + 5):

```python
def on_relay_event(data: dict) -> None:
    # {"action": "add", "emoji": "🔥", "user_id": <pubkey>,
    #  "target_event_id": ..., "reaction_event_id": ..., "channel_id": ...}
    # or {"action": "remove", "user_id": ..., "reaction_event_id": ..., ...}
    ...

source = BuzzRelay(config, "buzz-main",
                         relay_channel_id=CHANNEL, on_event=on_relay_event)
```

A reaction's target is its last `e` tag, as NIP-25 and Block's relay read it.
A kind-5 deletion is surfaced as `action: "remove"` with the retracted
reaction's event id (Buzz retracts reactions by deleting the reaction event, so
the emoji/target are not on the wire). The agent's own reactions are dropped
under the same `ignore_own` policy as messages.

## Outbound messages

`await provider.send(event, to=channel_uuid)` publishes the text as a signed
kind-9 message through the relay's HTTP bridge. The native sender can publish
before the WebSocket starts and while it reconnects. On success,
`result.provider_message_id` contains the Nostr event ID.

Check `result.success` before using the ID. A normal refusal sets
`result.error`, for example `empty_message` or the relay's rejection reason.
A malformed response can raise `ValueError`, and a provider failure can raise
`roomkit.providers.ai.ProviderError`. Handle each delivery independently so
that a failed reaction still allows a threaded reply. Avoid logging the
response body or exception details, which can contain message data.
To avoid logging HTTP error bodies, both examples set `roomkit.providers.buzz` to ERROR or
higher while running, report delivery failures without the response and
restore the previous level on exit.

To reply **in a thread**, set `channel_data.thread_id` to the thread-root
Nostr event id (the `thread_id` the inbound parser produced, or the message's
own `external_id` to start a thread under it) — the provider passes it as a
NIP-10 `reply_to`. A `thread_id` that is not a Nostr event id (64 hex digits)
names no message to reply to: the message is sent on its own. To react, call
`await provider.send_reaction(target_event_id, emoji)`; retract with
`await provider.remove_reaction(reaction_event_id)` using the successful
reaction result's `provider_message_id`.

## Voice: huddles

Use the provider configuration below with `roomkit-providers[buzz]` for huddle audio.

Buzz **huddles** are live voice calls: when someone starts one in a channel,
the relay creates an **ephemeral channel** and announces it on the parent
channel (Nostr kind **48100**, with the huddle's id in
`content.ephemeral_channel_id`). Audio is **48 kHz mono Opus, one frame per
20 ms**, over the relay's `/huddle/{id}/audio` WebSocket. An agent that is a
member of the parent channel is admitted to its huddles automatically.

Two pieces bridge huddles to RoomKit's realtime voice stack:

- [`BuzzHuddleBackend`][roomkit_providers.voice.BuzzHuddleBackend]
  — the `VoiceBackend` that carries huddle audio for a
  `RealtimeVoiceChannel`.
- [`BuzzHuddleWatcher`][roomkit_providers.voice.BuzzHuddleWatcher]
  — the announcement→call lifecycle: watches the parent channel for
  kind-48100 events (through a `BuzzRelaySource` with `auto_restart`, so
  relay reconnection is handled), dials each huddle, bridges it, and rejoins
  if the relay drops the call mid-huddle.

```python
from roomkit import RealtimeVoiceChannel, RoomKit
from roomkit_providers.buzz.relay import BuzzConfig
from roomkit_providers.realtime.gemini import GeminiLiveConfig, GeminiLiveProvider
from roomkit_providers.voice import BuzzHuddleBackend, BuzzHuddleWatcher

kit = RoomKit()
voice = RealtimeVoiceChannel(
    "buzz-voice",
    provider=GeminiLiveProvider(GeminiLiveConfig(api_key="...", model="gemini-3.8-live")),
    transport=BuzzHuddleBackend(),
)
kit.register_channel(voice)
await kit.create_room(room_id="huddles")
await kit.attach_channel("huddles", "buzz-voice")

watcher = BuzzHuddleWatcher(
    kit,
    voice_channel=voice,
    config=BuzzConfig(relay_url="wss://...", private_key="nsec1..."),
    parent_channel_id="<parent-channel-uuid>",
    room_id="huddles",
)
await watcher.start()          # or: await watcher.bridge("<huddle-uuid>")
```

### Buzz-specific behavior to know

- **The relay keeps a huddle alive while *any* member is connected — the
  agent included.** An agent that never hangs up leaves a zombie huddle
  behind. The backend therefore ends the session itself when the last remote
  peer leaves (`end_when_alone`, default on), with a grace period
  (`empty_huddle_grace`, 90 s) for huddles nobody has joined yet.
- **`session.metadata["buzz_end_reason"]`** tells you why a call ended:
  `"alone"` (call over) or `"connection_lost"` (relay dropped the socket).
  The watcher uses it to decide between rejoining and moving on.
- **The backend resamples internally** between the huddle's fixed 48 kHz and
  the provider's rates (defaults match Gemini Live: 16 kHz in / 24 kHz out).
  Do **not** set `transport_sample_rate` on the channel, or audio is
  resampled twice at the wrong rates.
- **Silence is streamed toward the provider** while the huddle is quiet
  (`silence_fill`, default on): huddle senders go silent between utterances
  (Opus DTX), but a realtime provider's server VAD needs to *hear* the
  post-speech silence to close the user's turn.
- **Outbound timing is owned by RoomKit's pacer.** The watcher creates
  huddle clients with `paced=False`; the backend paces frames with prebuffer
  and jitter headroom (same `OutboundAudioPacer` as the SIP backend). If you
  hand-build a `HuddleClient`, pass `paced=False` too.
- **A rejoin starts a fresh provider session** — the model does not remember
  the conversation from before the connection loss.
- **One call at a time**: announcements that arrive while a call is bridged
  are ignored.

For custom announcement handling (e.g. filtering which huddles to join),
subscribe your own source with `kinds=[KIND_HUDDLE_STARTED]` and
[`huddle_announcement_parser`][roomkit_providers.voice.huddle_announcement_parser],
and call `watcher.bridge(huddle_id)` from your own hook.

## Run it as a first-class agent

Buzz expects the same lifecycle promises from *every* agent, however it was
launched: presence that reflects reality, an owner whose `!shutdown` works,
an optional inactivity bound, and intentional stops that stay stopped.
[`BuzzAgent`][roomkit_providers.buzz.agent.BuzzAgent] packages them around your
configured `RoomKit`:

```python
import sys

from roomkit_providers.buzz.agent import BuzzAgent
from roomkit_providers.buzz.relay import BuzzConfig, BuzzRelay

config = BuzzConfig.from_env()          # BUZZ_PRIVATE_KEY / BUZZ_RELAY_URL / BUZZ_AUTH_TAG
source = BuzzRelay(config, "buzz-main", relay_channel_id="<channel-uuid>")
# ... register BuzzChannel, rooms, hooks as above (do NOT attach_source) ...

agent = BuzzAgent(kit, [source], exit_after_inactivity=7200)
cause = await agent.run()               # blocks: owner !shutdown / SIGTERM / idle
sys.exit(0)                             # clean exit — supervisors must not restart it
```

What each piece does:

- **Owner commands**. With `obey_owner_commands=True`
  (default), a kind-9 message whose trimmed content is exactly `!shutdown`,
  `!cancel` or `!rotate`, mentioning the agent, from the **proven** owner, is
  consumed before the pipeline — the AI never answers its own stop command.
  The owner is the NIP-OA auth tag's attester (Schnorr-verified against the
  agent's own pubkey), else the explicit `BuzzConfig.owner_pubkey`. No
  provable owner, or a non-owner author → the message flows normally
  (fail-closed). Replay-safe: relays replay recent history on every
  subscribe, so a command issued before the source started is stale —
  consumed without action — while one issued during a disconnection is
  honored when the reconnect replays it. Without a runner, `!shutdown`
  stops the source itself; the source's `on_owner_command` callback takes
  over the response when provided.
- **Signals.** SIGTERM/SIGINT drain through the same graceful path as
  `!shutdown` (`kit.close()` → presence `offline` → sockets closed).
- **Inactivity** (`exit_after_inactivity`, seconds, default off). No inbound
  dispatched and no broadcast for that long → the agent reaps itself. The
  reaper runs on its own timer — deliberately not tied to any other loop —
  and the knob is deliberately *not* named like the per-turn timeouts.
- **A source that ends.** A relay that closes with 1008 (the community is
  deleted) ends its source; the agent then stops through the same graceful
  path, its other sources included, rather than serve on without it.
- **Finality.** `run()` is single-shot and returns a `BuzzAgentStopCause`
  (`owner_shutdown` / `signal` / `inactivity` / `source_ended`). Exit `0` on every
  intentional path, and never deploy the process under `Restart=always`:
  restart-on-failure only, so a stop the owner meant stays stopped.

`BuzzConfig.from_env()` reads the reserved identity triplet every Buzz
launcher hands its agents (`BUZZ_PRIVATE_KEY`/`NOSTR_PRIVATE_KEY`,
`BUZZ_RELAY_URL`, optional `BUZZ_AUTH_TAG`), fail-closed — so the same
script works under a bash one-liner, a systemd unit, or a container
entrypoint.

## Capabilities & limits

`BuzzChannel` advertises text, with threading and reactions. Max message length
is 16384 characters: the relay takes 65,536 bytes of UTF-8, and a character
takes up to four, so any text the kit cuts to that length fits.

Lifecycle details: the source reconnects with a backoff of 1 s doubling to
30 s, which starts again from 1 s only after a connection that lasted 30 s: a
relay that accepts the AUTH and then closes is not retried every second. A
relay closing with code **1012** (graceful restart) is reconnected quietly at
the initial backoff — replayed events are deduped by id. A close with code
**1008** is Block's relay saying the community was deleted: the source ends in
error (`community deleted (close 1008)`) instead of reconnecting. Presence is
re-announced every 30 s (safe for both the 180 s and the older 90 s relay
TTLs), survives transient publish failures, and flips to `"offline"` on a
deliberate stop instead of lapsing by TTL. A stop that comes while the source
connects ends it at once, the auto-join's answer not waited for, and the source
reports no status after the stop; the connection is closed once the goodbye is
said. A proxy the source cannot use (named by the proxy environment variables),
a relay URL it refuses and a redirect it will not follow are named in its error
without the user and password written before their host, and `repr(BuzzConfig)`
shows the relay URL the same way. Avoid logging relay URLs with credentials.

`BuzzConfig.leave_on_stop`
opts into a NIP-29 leave (kind 9022) when the source stops — leave it off for private
channels, where an admin granted the membership and self-join cannot get it
back.

Out of scope for now: rich content and media (imeta). Each source subscribes
to a single relay channel.

## Runnable examples

Use `--extra buzz` for all three examples or `--extra providers` for text
alone. The echo examples reply only to live text in the configured channel.
A reply to a top-level message starts a thread. Further replies keep the
thread root. The bot also reacts to each live message.

See [`roomkit-examples/python/messaging/buzz_agent.py`](https://github.com/roomkit-live/roomkit-examples/blob/main/python/messaging/buzz_agent.py)
for a first-class agent (owner `!shutdown`, signals, inactivity bound, clean
exit) driven by the reserved env triplet:

```bash
BUZZ_RELAY_URL=wss://your-community.communities.buzz.xyz \
BUZZ_PRIVATE_KEY=nsec1... \
BUZZ_AUTH_TAG='["auth","<owner-pubkey>","","<sig>"]' \
BUZZ_CHANNEL_ID='<channel-uuid>' \
uv run --locked --extra providers python -m messaging.buzz_agent
```

[`roomkit-examples/python/messaging/buzz_bot.py`](https://github.com/roomkit-live/roomkit-examples/blob/main/python/messaging/buzz_bot.py)
is the minimal end-to-end echo bot:

```bash
BUZZ_RELAY_URL=wss://your-community.communities.buzz.xyz \
BUZZ_PRIVATE_KEY=nsec1... \
BUZZ_CHANNEL_ID='<channel-uuid>' \
uv run --locked --extra providers python -m messaging.buzz_bot
```

And [`roomkit-examples/python/voice/assistants/buzz_voice_agent.py`](https://github.com/roomkit-live/roomkit-examples/blob/main/python/voice/assistants/buzz_voice_agent.py)
for a speech-to-speech huddle agent (Gemini Live):

```bash
GEMINI_API_KEY=... \
BUZZ_RELAY_URL=wss://your-community.communities.buzz.xyz \
BUZZ_PRIVATE_KEY=nsec1... \
BUZZ_CHANNEL_ID='<channel-uuid>' \
uv run --locked --extra buzz --extra realtime-gemini python -m voice.assistants.buzz_voice_agent
```
