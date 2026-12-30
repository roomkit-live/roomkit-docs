# Telegram Provider

Install `pip install "roomkit[telegram]"` or add `roomkit-providers>=0.32.0`
to an existing RoomKit installation. The SDK's `providers` and `all` extras
also include the package. The base SDK supplies `TelegramChannel`,
`TelegramProvider` and `MockTelegramProvider`. Install the package even if
you only use `TelegramConfig` or the webhook readers.

New applications can import `TelegramBot`, `TelegramBotAPI`, `TelegramConfig`
and the webhook readers from `roomkit_providers.telegram.botapi`. Existing
`roomkit.providers.telegram` imports still work. The SDK adapters delegate
delivery and parsing to the native package and return the SDK's public types.
Recreate the client after rotating its bot token.

## Markdown & Rich Messages

The native client renders Markdown as Telegram **message entities**
(bold, code, links and other formatting). It needs no Python formatter.

Set `rich_messages=True` on `TelegramConfig` to opt in to **Bot API 10.1 Rich
Messages** — native tables and headings — for text sends. Each send tries the
Rich Message path first, and falls back to entity formatting only once the
first Rich Message was answered with a refusal: any HTTP error status,
Telegram's or a gateway's, a 5xx included, which RoomKit retries as a message
not sent. A first Rich Message that timed out, lost its connection or got an
answer of success the provider cannot read ends the send with that failure, as
a later one's failure does. A timeout or a lost connection stays retryable, so
a binding's `retry_policy` may still send the text again:

```python
from roomkit_providers.telegram.botapi import TelegramConfig

config = TelegramConfig(
    bot_token="...",
    rich_messages=True,   # native tables/headings (Bot API 10.1)
)
```

## Outbound media

A `MediaContent` goes out by `sendPhoto` when its `mime_type` is an image's,
else by `sendDocument`, with its caption; a `VideoContent` by `sendVideo`, an
`AudioContent` by `sendAudio`. A `CompositeContent` sends its parts in order,
each as it is sent alone.

A media linked by an http(s) URL is fetched by Telegram. A `data:` URI is no
URL Telegram fetches: its bytes are uploaded with the message
(`multipart/form-data`) as the file of the method's field (`photo`,
`document`, `video`, `audio`), under the media's `filename` or
`attachment.<subtype>`, typed as the URI says, else as the media's
`mime_type`:

```python
from roomkit.models import MediaContent

picture = MediaContent(url="data:image/png;base64,iVBORw0KGgo...", mime_type="image/png")
await kit.send_event("room-1", "app", picture)   # sendPhoto, photo=attachment.png
```

A media Telegram cannot be sent fails the event with `invalid_media`, final,
before any message, a composite's parts before it unsent: a reference
(RFC §6.4), a `data:` URI that does not decode, and a media type holding a
control character.

## Two parsing layers

`parse_telegram_message(msg)` reads a Telegram `message` object into its parts
and attributes nothing:

```python
parts = parse_telegram_message(update["message"])   # TelegramMessageParts | None
parts.content              # TextContent (caption for media) | LocationContent
parts.metadata             # chat_id, date, and the media keys below
parts.message_id
parts.sender_id            # offered, not imposed
parts.entities             # message entities, or caption_entities for media
parts.reply_to_message_id  # what a reply answers, or None
parts.media_group_id       # the album this belongs to, or None
```

The last three are protocol facts, not attribution: they stay off the
`InboundMessage`, so `parse_telegram_webhook`'s metadata is unchanged.

`parse_telegram_webhook` is that function plus the ordinary attribution — the
sender is `message.from.id` — wrapped in an `InboundMessage`. Its `external_id`
and `idempotency_key` are `<chat_id>:<message_id>`: Telegram reuses message ids
between chats. Malformed nested objects, missing ids and invalid coordinates
are rejected with no message rather than escaping an exception from a webhook
boundary.

Reach for the lower layer when your identity model is not Telegram's. Under a
one-bot-per-user deployment a direct message belongs to the bot's *owner*, not
to the account that typed it, and the same process may apply the opposite rule
in a group. Reading a media file's `file_id` should not cost a consumer its
identity model, which is why the layer is public.

## Inbound media

`parse_telegram_webhook` handles `photo`, `voice`, `audio`, `video_note`,
`video` and `document`. Each parses to a `TextContent` whose body is the
caption — empty when there is none, which is the normal case for a voice note —
carrying the file reference in metadata:

| Key | Always | Notes |
|---|---|---|
| `file_id` | yes | pass to `get_file()` |
| `media_type` | yes | `voice`, `audio`, `video_note`, `video`, `document`, `photo` |
| `duration` | no | audio and video kinds |
| `mime_type` | no | absent on `video_note` |
| `file_name` | no | `audio`, `video`, `document` |
| `file_size` | no | bytes |

A `file_id` is only useful to whoever holds the bot token, which is the
provider — so the two resolution steps live there:

```python
file_id = inbound.metadata["file_id"]

file_path = await provider.get_file(file_id)        # getFile → path, valid ≥ 1 hour
if file_path:
    data = await provider.download_file(file_path)  # bytes
```

Both return `None` on failure. The SDK adapter also logs a warning without
the URL, which embeds the bot token. The same rule applies to every API
transport error: its safe exception class is returned, never `str(exc)` with
the token-bearing URL. Telegram caps Bot API downloads at
**20 MB** and refuses larger files at the `getFile` step, so `get_file()`
returns `None` for them; `metadata["file_size"]` lets you tell before spending
the call.

RoomKit stops at the bytes. Transcribing a voice note, or storing an
attachment, is the application's choice of engine and policy.

## The Bot API surface

`TelegramBot` and its SDK adapter `TelegramBotProvider` provide `TelegramBotAPI` plus the rendering of a `RoomEvent`.
The API half is what an application needs *around* its sends — registering a
webhook, identifying its own bot, acknowledging a button press, rewriting a
message it already sent — so it never writes a second HTTP client for a token
the provider already holds.

```python
import os

from roomkit_providers.telegram.botapi import TelegramBot, TelegramConfig

config = TelegramConfig(
    bot_token=os.environ["TELEGRAM_BOT_TOKEN"],
    # Generate this once and persist it in a secret manager.
    webhook_secret=os.environ["TELEGRAM_WEBHOOK_SECRET"],
)
provider = TelegramBot(config)

me = await provider.get_me()
if not me.success:
    ...                              # me.error, me.metadata["description"]
bot = me.metadata["result"]          # id, username, first_name

await provider.set_webhook(
    "https://example.com/hooks/telegram",
    allowed_updates=["message", "callback_query"],       # ask for what you need
)

# In the HTTP endpoint, before parsing or processing the update:
raw = await request.body()
secret_header = request.headers.get("X-Telegram-Bot-Api-Secret-Token", "")
if not provider.verify_signature(raw, secret_header):
    raise HTTPException(status_code=403)
```

`set_webhook()` uses `TelegramConfig.webhook_secret` when `secret` is omitted.
If an explicit secret is supplied to rotate it, the provider starts verifying
that value only after Telegram accepts the registration; registration and
verification therefore keep one runtime source of truth.

| Call | Bot API | Notes |
|---|---|---|
| `get_me()` | `getMe` | bot object under `metadata["result"]` |
| `get_updates(limit, offset)` | `getUpdates` | list under `metadata["result"]`; silent while a webhook is set |
| `set_webhook(url, secret, allowed_updates, drop_pending_updates)` | `setWebhook` | |
| `delete_webhook(drop_pending_updates)` | `deleteWebhook` | |
| `leave_chat(chat_id)` | `leaveChat` | the only way to stop one chat's updates |
| `send_message(chat_id, text)` | `sendMessage` | plain text, no Markdown pass |
| `send_force_reply(chat_id, text)` | `sendMessage` | `provider_message_id` matches the later reply |
| `send_chat_action(chat_id, action)` | `sendChatAction` | Telegram clears it after ~5s |
| `answer_callback_query(id, text)` | `answerCallbackQuery` | required, or the button keeps spinning |
| `edit_message_text(chat_id, message_id, text, reply_markup)` | `editMessageText` | `{"inline_keyboard": []}` drops the buttons |
| `edit_message_reply_markup(chat_id, message_id, reply_markup)` | `editMessageReplyMarkup` | keyboard only, text untouched |

Every one answers with a `ProviderResult`, so failure reads the same way
whichever call produced it: `telegram_<code>` when Telegram refused,
`http_<status>` when the refusal carried no Bot API body, `timeout` when
nothing came back, or a safe transport exception class — with Telegram's own
words under `metadata["description"]`, which is the only text precise enough to
say *why* a webhook URL was rejected. The raw transport exception is never
returned because it can contain the token-bearing request URL.

A successful envelope is also checked against the method's result contract:
`getMe` must return a bot object, `getUpdates` a list of updates with integer
ids, boolean mutations the literal `true`, and sends/edits a Message carrying
an integer `message_id`. A mismatched but otherwise valid JSON payload returns
`invalid_response` instead of leaking a wrong shape to the caller.

## Update forms

```python
update = parse_telegram_update(payload)     # TelegramUpdate | None
if update is None:
    return                                  # a form you did not ask for
if update.callback:
    press = update.callback                 # TelegramCallback
else:
    parts = parse_telegram_message(update.message)
```

`update.edited` tells a new message from an edit of one already delivered —
whether that is a new turn or something to ignore is the application's call.

`TelegramCallback` carries the query `id` to answer, the `data`, the
`sender_id`, and the message the button hangs off (`chat_id`, `message_id`,
`message_text`) so an outcome can be appended to what was already said. Note
that `callback_data` is *posted by whoever pressed the button* — any client can
send arbitrary bytes to its own bot's webhook — so whatever it names is a claim
to check against your own records, never a fact.

## Being addressed, and UTF-16

```python
if mentions_bot(msg, bot_username="luge_bot", bot_id=42):
    ...
```

True on any of the five ways Telegram lets someone reach a bot in a busy room:
a reply to the bot, an unqualified `bot_command` (or one qualified with this
bot's exact `@username`), a `mention` entity, a `text_mention` naming its id, or
the handle posted as plain text with no entity at all. A command qualified for
another bot remains false even when Telegram delivers it to this bot, and a
longer username does not match by prefix. The helper reports the fact and
decides no policy — whether a given group answers only when addressed is your
rule.

`entity_text(text, entity)` slices the stretch an entity covers. Telegram's
offsets count **UTF-16 code units** and Python indexes code points, so
`text[offset:offset + length]` is correct until a character outside the Basic
Multilingual Plane appears earlier in the message — one emoji is enough — and
silently wrong after.

::: roomkit.providers.telegram.TelegramBotProvider

::: roomkit.providers.telegram.TelegramBotAPI

::: roomkit.providers.telegram.TelegramConfig

::: roomkit.providers.telegram.MockTelegramProvider

::: roomkit.providers.telegram.parse_telegram_webhook

::: roomkit.providers.telegram.parse_telegram_message

::: roomkit.providers.telegram.TelegramMessageParts

::: roomkit.providers.telegram.parse_telegram_update

::: roomkit.providers.telegram.parse_telegram_callback

::: roomkit.providers.telegram.TelegramUpdate

::: roomkit.providers.telegram.TelegramCallback

::: roomkit.providers.telegram.mentions_bot

::: roomkit.providers.telegram.entity_text
