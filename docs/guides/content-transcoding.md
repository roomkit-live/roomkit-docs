# Content Transcoding

When a room has multiple channel types (SMS, WhatsApp, Email, Voice), content must be adapted to each channel's capabilities. RoomKit handles this automatically during broadcast via the `ContentTranscoder`.

## How It Works

During broadcast, the `EventRouter`:

1. Checks if the target channel natively supports the content type (a file
   also needs a type and a size the target takes, RFC §5.8: otherwise it is
   delivered as its text form, never dropped nor sent for the provider to
   refuse; an edit delivered natively carries its new content's files the
   same way)
2. If not, calls `ContentTranscoder.transcode()` to adapt the content
3. Applies `max_length` enforcement after transcoding
4. If transcoding fails (returns `None`), the target channel is skipped

```
RichContent (buttons, cards)
  ├── WhatsApp: passes through (supports RICH)
  ├── SMS: transcoded → TextContent (plain_text fallback)
  └── Email: passes through (supports RICH)
```

## Fallback Chains

The `DefaultContentTranscoder` applies intelligent fallbacks:

| Source Content | Target Supports | Fallback |
|---------------|----------------|----------|
| `TextContent` | Always | N/A (universal) |
| `RichContent` | `RICH` in media_types | `plain_text` field or `body` as TextContent |
| `MediaContent` | `MEDIA`, and a file it takes: its type listed by a non-empty `supported_media_types` (compared without parameters, whatever the case), its known `size_bytes` within `max_media_size_bytes` | `[Media: {caption or filename or url}]`, the URL only when a link (`http`, `https`), else the media type: never a `data:` URI or a reference |
| `AudioContent` | `AUDIO` | `transcript` field, or `[Voice message: {url}]`, the URL only when a link, else the media type |
| `VideoContent` | `VIDEO` | `[Video: {url}]`, the URL only when a link, else the media type |
| `LocationContent` | `LOCATION` | `[Location: {label or address} ({lat}, {lon})]`, or `[Location: ({lat}, {lon})]` with neither; each coordinate the shortest decimal that reads back as the same number, one decimal at least, never an exponent (`45.0`, `0.00005`) |
| `CompositeContent` | varies | Recursive transcode; flatten if all parts become text |
| `TemplateContent` | `TEMPLATE` | `body` field or `[Template: {id}]` |
| `EditContent` | `supports_edit` | One text, the edit's text form: `Correction: ` followed by the text form of `new_content`, whatever the target takes of it (a file, a composite keeping a file, a rich text) |
| `DeleteContent` | `supports_delete` | `[Message deleted]` |
| `SystemContent` | Always | Pass-through, its `body` cut to `max_length` as a text is |

Of the channels RoomKit ships, `WebSocketChannel` takes edits and deletes
natively, by the event's id. `WhatsAppChannel` and `MessengerChannel` declare
neither, as their providers send neither: an edit reaches them as
`Correction: …` and a delete as `[Message deleted]`, each a new message.

### Edits and deletes by the platform's id

A platform changes a message by the id it gave it, not by RoomKit's event id
(RFC §5.13, §6.6). `TelegramChannel`, `TeamsChannel` and
`WhatsAppPersonalChannel` declare `supports_edit`, `supports_delete` and
`changes_by_provider_message_id` when their provider's
`changes_by_provider_message_id` is true: `TelegramBotProvider`,
`BotFrameworkTeams` and its SDK adapter `BotFrameworkTeamsProvider`, and `WhatsAppPersonalProvider`; the mocks declare
neither change.

Such a channel's delivery of a message keeps the platform's ids on the
event's `delivery_results`, a success included: the provider's
`provider_message_id`, or every id of a message sent as several in its
result's `metadata["sent_message_ids"]`. A change of the message reaches the
provider's `send()` natively, those ids in its `target_provider_message_ids`,
when the platform can make it:

| Change | Native when | Telegram | Teams | WhatsApp Personal |
|--------|-------------|----------|-------|-------------------|
| Edit | the message was a text sent as one message, and the new content is a text | `editMessageText` | `updateActivity` | `edit_message` |
| Delete | its delivery left at least one id, a send that failed part way through included | `deleteMessage`, `deleteMessages` | `deleteActivity` | `revoke_message` |

A change whose try timed out may have been made. When it is tried again, by
the delivery's retry or by the connector, and the platform answers that
it is already made, the change succeeds: Telegram's `message is not modified`
for an edit and `message to delete not found` for a delete of one message,
Teams' 404 `ActivityNotFoundInConversation` for a delete. Without a timeout
before it, the same answer is the refusal it says. WhatsApp answers no such
thing: its server cannot read an edit or a revoke, which it relays again.

Any other change reaches the channel as its text form: an edit of a message
sent as several, of a picture, or to a picture, and a change of a message
whose delivery kept no id (sent before the channel kept them, through another
channel, or never sent). The ids are read when the change's delivery runs, so
a change made while its message is still being sent waits for that delivery
and names its ids, on a store whose `records_delivery_results_alone` is true
(`InMemoryStore`, `SQLiteStore`, `PostgresStore`). On any other store the ids
are recorded under the room lock once that delivery is over, and a change made
right behind the message may take its text form. A channel that changes by the
event's id, as `WebSocketChannel`, is handed every change natively, without
ids.

## ChannelMediaType

Channels declare which content types they support:

```python
from roomkit.models import ChannelMediaType

# Values: TEXT, RICH, MEDIA, AUDIO, VIDEO, LOCATION, TEMPLATE
```

## ChannelCapabilities

Each channel binding declares its capabilities:

```python
from roomkit.models import ChannelCapabilities, ChannelMediaType

sms_caps = ChannelCapabilities(
    media_types=[ChannelMediaType.TEXT],       # Text only
    max_length=160,                             # SMS character limit
    supports_edit=False,
    supports_delete=False,
)

whatsapp_caps = ChannelCapabilities(
    media_types=[ChannelMediaType.TEXT, ChannelMediaType.RICH, ChannelMediaType.MEDIA,
                 ChannelMediaType.LOCATION, ChannelMediaType.TEMPLATE],
    supports_rich_text=True,
    supports_buttons=True,
    supports_quick_replies=True,
)
```

## CompositeContent Handling

`CompositeContent` (multiple parts in one message) is recursively transcoded:

```python
from __future__ import annotations

from roomkit.models import CompositeContent, LocationContent, MediaContent, TextContent

# A composite with text + image + location
message = CompositeContent(parts=[
    TextContent(body="Here's the restaurant:"),
    MediaContent(url="https://example.com/photo.jpg", mime_type="image/jpeg", caption="Restaurant entrance"),
    LocationContent(latitude=48.8566, longitude=2.3522, label="Le Petit Bistro"),
])

# Sent to SMS (TEXT only):
# → Each part is transcoded individually
# → All parts become text → flattened into single TextContent:
# "Here's the restaurant:\n[Media: Restaurant entrance]\n[Location: Le Petit Bistro (48.8566, 2.3522)]"
```

**Smart flattening**: If all parts become `TextContent` after transcoding, they are merged into a single `TextContent` joined by newlines.

## max_length Enforcement

After transcoding, the `EventRouter` enforces `max_length` from channel capabilities, counted in Unicode code points. This is applied **after** transcoding, so a rich message that falls back to text is truncated if needed. It cuts these texts: a text's and a system notice's `body` (its `code` and `data` kept), a rich text's `body` and `plain_text` (its buttons, cards and quick replies kept; the body is cut with no regard for its markup, so an HTML body may end inside a tag), a media's `caption` (to `caption_max_length` when the channel declares a smaller one, below), the new content of an edit the channel takes natively (by the same rules), and each such part of a composite the channel keeps whole. A template is never cut, alone, in a composite or in an edit: it is checked against the model approved for it. Nothing else is cut: a location the channel takes keeps its label and address whole. A cut text ends with `...` within the limit, except below four code points, where it is cut with no marker:

```
RichContent (500 chars body) → SMS (max_length=160) → TextContent: first 157 chars + "..."
CompositeContent [TextContent (300 chars), MediaContent] → max_length=200, MEDIA supported
    → TextContent: first 197 chars + "...", MediaContent unchanged
TextContent("Hello") → max_length=3 → "Hel"
SystemContent(body="Maintenance at noon", code="maintenance") → max_length=8
    → SystemContent(body="Maint...", code="maintenance")
RichContent(body="**Thank you** for calling", plain_text="Thank you for calling") → RICH, max_length=8
    → RichContent(body="**Tha...", plain_text="Thank...")
MediaContent(caption="Thank you for calling") → MEDIA, max_length=8 → caption "Thank..."
EditContent(new_content=TextContent("Thank you for calling")) → supports_edit, max_length=8
    → EditContent(new_content=TextContent("Thank..."))
```

### Caption limit

Some platforms take less of a caption than of a text: Telegram and WhatsApp take a text of 4096 characters and a caption of 1024, and refuse a longer caption. A channel declares that limit as `caption_max_length`, and a media's caption is cut to the smaller of `caption_max_length` and `max_length`, with the same marker, alone, as a composite's part or in a native edit's new content. Every other text keeps `max_length`. `None`, the default, leaves the caption to `max_length`. `TelegramChannel` and `WhatsAppChannel` declare 1024 (RFC §5.8, §6.6):

```
MediaContent(caption="Thank you for calling") → max_length=8, caption_max_length=6 → caption "Tha..."
TextContent("Thank you for calling")         → max_length=8, caption_max_length=6 → "Thank..."
MediaContent(caption="Thank you for calling") → max_length=8, caption_max_length=20 → caption "Thank..."
MediaContent(caption="Thank you for calling") → caption_max_length=3 only → caption "Tha"; a text is not cut
```

```python
from roomkit.models import ChannelCapabilities, ChannelMediaType

capabilities = ChannelCapabilities(
    media_types=[ChannelMediaType.TEXT, ChannelMediaType.MEDIA],
    max_length=4096,
    caption_max_length=1024,
)
```

## Custom Transcoder

The transcoder is not pluggable: every `RoomKit` uses
`DefaultContentTranscoder`, and no public parameter replaces it. To change
what a channel shows, adapt the content in the channel itself or in a
`BEFORE_BROADCAST` hook (which changes it for every channel).

## Practical Example: Multichannel Room

```python
from __future__ import annotations

from roomkit import RoomKit
from roomkit.channels import EmailChannel, SMSChannel, WebSocketChannel
from roomkit.models import RichContent

kit = RoomKit()
kit.register_channel(SMSChannel("sms", provider=twilio))
kit.register_channel(EmailChannel("email", provider=sendgrid))
kit.register_channel(WebSocketChannel("ws"))

# All three channels attached to the same room
await kit.attach_channel("room-1", "sms")
await kit.attach_channel("room-1", "email")
await kit.attach_channel("room-1", "ws")

# A rich message sent from WebSocket:
# RichContent(body="**Important update**", format="markdown",
#             plain_text="Important update", buttons=[...])
#
# → WebSocket: receives full RichContent (supports RICH)
# → Email: receives full RichContent (supports RICH)
# → SMS: receives TextContent(body="Important update") — plain_text fallback
```

## Content Types Reference

| Type | Key Fields | Typical Channels |
|------|-----------|-----------------|
| `TextContent` | `body`, `language` | All |
| `RichContent` | `body`, `format`, `plain_text`, `buttons`, `cards`, `quick_replies` | WhatsApp, Messenger, Teams, Email, WebSocket |
| `MediaContent` | `url`, `mime_type`, `filename`, `caption` | WhatsApp, Messenger, Email, Telegram |
| `AudioContent` | `url`, `mime_type`, `duration_seconds`, `transcript` | WhatsApp, Telegram, Voice |
| `VideoContent` | `url`, `mime_type`, `duration_seconds`, `thumbnail_url` | WhatsApp, Telegram |
| `LocationContent` | `latitude`, `longitude`, `label`, `address` | WhatsApp, Telegram, Messenger |
| `CompositeContent` | `parts[]` (max depth=5) | Varies per part |
| `TemplateContent` | `template_id`, `language`, `parameters`, `body` | WhatsApp, RCS |
| `EditContent` | `target_event_id`, `new_content` | WebSocket natively; elsewhere its text, `Correction: …` |
| `DeleteContent` | `target_event_id`, `delete_type`, `reason` | WebSocket natively; elsewhere `[Message deleted]` |
| `SystemContent` | `body`, `code`, `data` | All (internal) |
