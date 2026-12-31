# Teams Providers

Install `roomkit[teams]` or add `roomkit-providers>=0.33.0` to your RoomKit application.
Existing imports of `roomkit.providers.teams.BotFrameworkTeamsProvider` use the same native connector.
The SDK provides the channel, provider interface and mock. Import `TeamsMember`,
`ConversationReferenceStore` and `InMemoryConversationReferenceStore` from
`roomkit_providers.teams`. The `all` and `providers` extras include the client and configuration.
Install your HTTP framework separately for the webhook examples.
For webhook payloads, send identifiers as strings. The native reader rejects numeric values outside the finite range of a 64-bit float (for example, `10**309`) before copying the original activity. Malformed activities such as a numeric `text` field can now raise `ValueError` instead of `AttributeError`.

## Quick start

```python
from roomkit import RoomKit
from roomkit_providers.teams.botframework import (
    BotFrameworkTeams,
    TeamsConfig,
    parse_teams_webhook,
)
from roomkit.channels import TeamsChannel

config = TeamsConfig(
    app_id="YOUR_APP_ID",
    app_password="YOUR_APP_PASSWORD",
    tenant_id="YOUR_TENANT_ID",  # or "common" for multi-tenant
)
provider = BotFrameworkTeams(config)

kit = RoomKit()
kit.register_channel(TeamsChannel("teams-main", provider=provider))
```

## Configuration

Choose either a client secret or a certificate thumbprint and private key. Build a new client when rotating credentials.

```python
from roomkit_providers.teams.botframework import TeamsConfig

config = TeamsConfig(
    app_id="your-azure-app-id",          # Azure AD application (client) ID
    app_password="your-client-secret",    # Azure AD client secret
    tenant_id="common",                   # "common" for multi-tenant (default)
)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `app_id` | `str` | required | Azure AD application (client) ID |
| `app_password` | `SecretStr` | `None` | Client secret for password authentication |
| `certificate_thumbprint` | `str` | `None` | Thumbprint for certificate authentication |
| `certificate_private_key` | `SecretStr` | `None` | PEM signing key for certificate authentication |
| `certificate_public` | `str` | `None` | Optional PEM certificate for the assertion |
| `tenant_id` | `str` | `"common"` | Azure AD tenant ID (`"common"` for multi-tenant bots) |

!!! note "Single-tenant apps"
    For single-tenant Azure AD apps, you **must** set `tenant_id` to your actual tenant ID (a UUID).
    The connector requests the token for that tenant.

## Webhook integration

Bot Framework sends one Activity per HTTP POST to your messaging endpoint. Check its `Authorization` header with `verify_signature()` before reading the body, then use `parse_teams_webhook()` to convert message activities into `InboundMessage`, and `parse_teams_activity()` / `is_bot_added()` to handle lifecycle events.

`verify_signature(body, authorization)` checks a token from the Bot Framework channel or the Emulator, for your app id, signed with a key Microsoft publishes and endorses for the activity's channel. A channel's token names the `serviceUrl` its activity came from, and the body must name the same: the provider sends its replies, and its own token, to the service URL a stored conversation reference holds. The client caches signing keys and rejects legacy 1024-bit keys. Run verification off the event loop.

```python
import asyncio
import json

from aiohttp import web
from roomkit_providers.teams.botframework import (
    is_bot_added,
    parse_teams_activity,
    parse_teams_webhook,
)

async def handle_messages(request: web.Request) -> web.Response:
    body = await request.read()
    authorization = request.headers.get("Authorization", "")
    if not await asyncio.to_thread(provider.verify_signature, body, authorization):
        return web.Response(status=401)
    payload = json.loads(body)

    # Always save the conversation reference (needed for proactive sends)
    await provider.save_conversation_reference(payload)

    activity = parse_teams_activity(payload)

    # Handle bot installation
    if is_bot_added(payload):
        print(f"Bot added to {activity['conversation_type']} conversation")
        return web.Response(status=200)

    # Handle regular messages
    if activity["activity_type"] == "message":
        messages = parse_teams_webhook(payload, channel_id="teams-main")
        for inbound in messages:
            result = await kit.process_inbound(inbound)

    return web.Response(status=200)
```

**FastAPI variant:**

```python
import asyncio
import json

from fastapi import FastAPI, HTTPException, Request
from roomkit_providers.teams.botframework import (
    is_bot_added,
    parse_teams_activity,
    parse_teams_webhook,
)

app = FastAPI()

@app.post("/api/messages")
async def handle_messages(request: Request):
    body = await request.body()
    authorization = request.headers.get("Authorization", "")
    if not await asyncio.to_thread(provider.verify_signature, body, authorization):
        raise HTTPException(status_code=401)
    payload = json.loads(body)
    await provider.save_conversation_reference(payload)

    if is_bot_added(payload):
        return {"status": "bot_added"}

    activity = parse_teams_activity(payload)
    if activity["activity_type"] == "message":
        for inbound in parse_teams_webhook(payload, channel_id="teams-main"):
            await kit.process_inbound(inbound)

    return {"status": "ok"}
```

### Roster

`get_member(activity, member_id)` and `list_members(activity, max_count=...)` read the members of the conversation an activity came from: the team's roster when the activity names its team (`channelData.team`), else the conversation's. Pass the activity `verify_signature()` accepted: its `serviceUrl` receives the bot's token.

```python
member = await provider.get_member(payload, payload["from"]["id"])
members = await provider.list_members(payload, max_count=50)
print(member.email if member else None, [m.name for m in members])
```

Both return `TeamsMember` values; a failed call gives `None`, or the members read before the page that failed.

### Webhook metadata

Each parsed `InboundMessage` includes metadata extracted from the Activity:

| Key | Type | Description |
|-----|------|-------------|
| `sender_name` | `str` | Display name of the sender |
| `conversation_id` | `str` | Teams conversation ID (used as `to` for outbound) |
| `conversation_type` | `str` | `"personal"`, `"groupChat"`, or `"channel"` |
| `is_group` | `bool` | Whether the message is from a group/channel chat |
| `bot_mentioned` | `bool` | Whether the bot was `@mentioned` (always `True` in personal chats) |
| `service_url` | `str` | Bot Framework service URL for this conversation |
| `tenant_id` | `str` | Azure AD tenant ID of the sender |

### Mention stripping

In group chats and channels, users `@mention` the bot to address it. The webhook parser automatically strips `<at>BotName</at>` tags from the message text, so your hooks receive clean text:

```
Raw:    "<at>MyBot</at> what's the weather?"
Parsed: "what's the weather?"
```

### Activity parsing helpers

`parse_teams_activity()` extracts common fields from any Bot Framework Activity (not just messages). Useful for handling lifecycle events like `conversationUpdate`:

```python
from roomkit_providers.teams.botframework import parse_teams_activity

activity = parse_teams_activity(payload)
# Returns: {
#   "activity_type": "message" | "conversationUpdate" | ...,
#   "conversation_id": "19:abc123@thread.v2",
#   "conversation_type": "personal" | "groupChat" | "channel",
#   "is_group": True/False,
#   "service_url": "https://smba.trafficmanager.net/amer/",
#   "tenant_id": "your-tenant-id",
#   "sender_id": "...",
#   "sender_name": "...",
#   "bot_id": "...",
#   "members_added": [...],
#   "members_removed": [...],
# }
```

### Bot installation detection

`is_bot_added()` checks if a `conversationUpdate` Activity indicates the bot was added to a conversation:

```python
from roomkit_providers.teams.botframework import is_bot_added, parse_teams_activity

if is_bot_added(payload):
    conv_type = parse_teams_activity(payload)["conversation_type"]
    print(f"Bot installed in {conv_type} chat")
```

You can optionally pass a `bot_id` parameter. If not provided, it uses `payload["recipient"]["id"]`.

## Conversation references

Teams requires **conversation references** for proactive (bot-initiated) messaging. When a user messages the bot, you capture the reference from the inbound Activity. Later, you use that reference to send messages back.

`BotFrameworkTeams` manages this automatically with a pluggable store:

```python
# Capture reference from inbound webhook
await provider.save_conversation_reference(activity_dict)

# Later: send proactively using the conversation ID as `to`
result = await provider.send(event, to="conversation-id-here")
```

### Custom conversation store

The default `InMemoryConversationReferenceStore` lasts for one process. To share
references across workers, supply an implementation of
`ConversationReferenceStore`. It must implement `save`, `get`, `delete` and
`list_all`, plus `save_with_user_info`, `get_email_by_sender` and `get_by_email`.

```python
from roomkit_providers.teams import ConversationReferenceStore
from roomkit_providers.teams.botframework import BotFrameworkTeams, TeamsConfig

def build_bot(config: TeamsConfig, store: ConversationReferenceStore) -> BotFrameworkTeams:
    return BotFrameworkTeams(config, conversation_store=store)
```

### Proactive channel messaging

To message a Teams channel the bot has been installed in — even if no user has messaged the bot in that channel yet — use `create_channel_conversation()`:

```python
# Create a conversation in a Teams channel
conv_id = await provider.create_channel_conversation(
    service_url="https://smba.trafficmanager.net/amer/",
    channel_id="19:abc123@thread.tacv2",
    tenant_id="your-tenant-id",  # optional, falls back to config
)

# Now you can send messages using the returned conversation ID
result = await provider.send(event, to=conv_id)
```

Read `service_url` from `parse_teams_activity(payload)` after verification. Obtain the target Teams channel ID from the installation or the verified activity’s `channelData.channel.id` when present.

## Channel capabilities

| Feature | Supported |
|---------|-----------|
| Text messages | Yes |
| Rich text (HTML) | Yes |
| Threading | Yes |
| Reactions | Yes |
| Read receipts | Yes |
| Max message length | 20,000 characters (code points; Teams measures UTF-16, 80 KB) |
| Media attachments | Not yet |
| Adaptive Cards | Not yet |

## Testing with MockTeamsProvider

For unit tests, use `MockTeamsProvider` which records all sent messages:

```python
from roomkit.providers.teams import MockTeamsProvider

mock = MockTeamsProvider()
result = await mock.send(event, to="conv-123")

assert result.success
assert len(mock.sent) == 1
assert mock.sent[0]["to"] == "conv-123"
```

## API reference

::: roomkit.providers.teams.TeamsProvider

::: roomkit.providers.teams.BotFrameworkTeamsProvider

::: roomkit.providers.teams.MockTeamsProvider

::: roomkit.providers.teams.TeamsConfig

::: roomkit.providers.teams.parse_teams_webhook

::: roomkit.providers.teams.parse_teams_activity

::: roomkit.providers.teams.is_bot_added

::: roomkit.providers.teams.ConversationReferenceStore

::: roomkit.providers.teams.InMemoryConversationReferenceStore

::: roomkit.providers.teams.parse_teams_reactions
