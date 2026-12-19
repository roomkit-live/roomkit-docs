# Discord Bot

Run Python examples from [`roomkit-examples/python/`](https://github.com/roomkit-live/roomkit-examples/tree/main/python).

RoomKit talks to Discord through a **bot** that holds a persistent
connection to the Discord **gateway**. Unlike webhook-based channels (Teams,
Telegram), a Discord bot receives messages over a long-lived WebSocket and
sends replies over the REST API — both through a single `discord.Client`.

That single connection is why Discord is wired as a **source + provider pair**
sharing one client, mirroring the WhatsApp-personal integration:

- [`DiscordGatewaySource`][roomkit.sources.discord.DiscordGatewaySource] owns
  the `discord.Client`, receives messages, and emits them into RoomKit.
- [`DiscordBotProvider`][roomkit.providers.discord.bot.DiscordBotProvider]
  reuses that client to send messages back out.

## Install

```bash
pip install roomkit[discord]
```

## Create the bot

In the [Discord Developer Portal](https://discord.com/developers/applications):

1. **New Application** → add a **Bot** → copy its **token**.
2. Under **Bot → Privileged Gateway Intents**, enable the
   **Message Content Intent**. Without it, every inbound `message.content`
   arrives empty.
3. Under **Bot**, make sure **Requires OAuth2 Code Grant** is **OFF**
   (when ON, the invite below fails with *"Integration requires code grant"*).
4. Invite the bot by opening this URL — replace `APP_ID` with your
   **Application ID** (from *General Information*). No redirect URL is needed:

   ```
   https://discord.com/api/oauth2/authorize?client_id=APP_ID&scope=bot&permissions=68672
   ```

   `permissions=68672` = View Channels + Send Messages + Read Message History +
   Add Reactions. Pick a server you manage from the **Add to Server** dropdown
   and click **Authorize**. (You can also build this URL via
   **OAuth2 → URL Generator**, scope `bot`.)

On startup the source logs the servers it joined
(`Discord gateway ready as <bot> in N server(s): ...`) — a quick way to confirm
the invite worked.

## Wire it up

```python
from roomkit import DiscordChannel, RoomKit
from roomkit.providers.discord import DiscordBotProvider, DiscordConfig
from roomkit.sources import DiscordGatewaySource

config = DiscordConfig(bot_token="YOUR_BOT_TOKEN")
source = DiscordGatewaySource(config, channel_id="discord-main")
provider = DiscordBotProvider(source)        # reuses the source's client

kit = RoomKit()
kit.register_channel(DiscordChannel("discord-main", provider=provider))
await kit.attach_source("discord-main", source)   # opens the gateway
```

The recipient key `discord_channel_id` resolves the target channel snowflake
at delivery time: set `binding.metadata["discord_channel_id"]` on the room
binding, or pass a channel id straight to `provider.send(event, to=...)`.

## Inbound messages

Each Discord message is parsed by
[`parse_discord_message`][roomkit.sources.discord.parse_discord_message] into a
RoomKit `InboundMessage`:

- **Text** → `TextContent`.
- **Attachments** → `MediaContent` (the first attachment, with the message
  text as its caption; extra attachment URLs land in
  `metadata["attachment_urls"]`).
- **Replies** → the referenced message id is carried as `thread_id`.

The bot's own messages are always dropped (no echo loop), and other bots are
dropped by default (`DiscordConfig.ignore_bots=True`). Metadata includes
`guild_id`, `channel_id`, `channel_name`, `author_name`, `author_bot`, and
`message_id`.

## Outbound messages

`provider.send(event, to=channel_id)` maps `RoomEvent.content`:

| Content        | Discord output                                             |
| -------------- | ---------------------------------------------------------- |
| `TextContent`  | plain message                                              |
| `RichContent`  | an embed (`description` = `plain_text` or body)            |
| `MediaContent` | http(s) URL in the message after its caption (auto-embedded); `data:` URIs are uploaded as a file, the caption as the text |
| `CompositeContent` | each part a message of its own, in order, as that part alone is sent |

Discord takes 2000 characters in a message's content. A media sent by its URL
puts the caption, a newline and the URL there, so the caption is cut, ending
with `...`, to what the URL leaves of the 2000 characters, and left out where
the URL leaves none. A URL that alone passes 2000 characters cannot be sent: the
result is failed, with the error `media_url_too_long`, and Discord is not asked.

A composite (a text and a picture, two pictures) is sent part by part, so each
message keeps within the 2000 characters. The result names the first message,
and a message Discord refuses ends the send with its failure, the parts before
it already sent. A composite whose media is `invalid_media` or
`media_url_too_long` fails before any of its parts is sent.

When `event.channel_data.thread_id` is set to a Discord message id, the
message (a composite's first) is sent as a **reply** to that message; a
thread that is not a Discord id (ASCII digits within 64 bits) is no reply,
and the message is sent on its own.

A send Discord cannot take is a failed `ProviderResult`, never an exception:

| `error`                   | When                                                         |
| ------------------------- | ------------------------------------------------------------ |
| `discord_not_connected`   | the source's gateway is not connected                        |
| `invalid_recipient`       | `to` is not a Discord id                                     |
| `channel_not_found`       | the bot cannot read the channel (Discord answers 404 or 403) |
| `channel_not_messageable` | the channel takes no message (a forum, a category)           |
| `invalid_media`           | a `data:` URI that does not decode                           |
| `media_url_too_long`      | a media's URL alone passes Discord's 2000 characters         |
| `empty_message`           | the event carries nothing to send                            |
| Discord's error text      | Discord refused the channel read or the message otherwise    |
| the error's text          | the request got no answer: a refused or lost connection, a timeout (`TimeoutError`) |

## Reactions

Reactions are surfaced as lifecycle events through the source's `on_event`
callback (they are **not** pushed through the message pipeline; the bot's own
reactions are dropped, as its own messages are), and sent with
`provider.send_reaction(...)`:

```python
async def on_discord_event(reaction: dict[str, str]) -> None:
    # {"action": "add"|"remove", "emoji", "user_id", "message_id", "channel_id"}
    print(reaction)

source = DiscordGatewaySource(config, channel_id="discord-main", on_event=on_discord_event)

# outbound
await provider.send_reaction(channel_id="123...", message_id="456...", emoji="🔥")
```

`send_reaction` reads its two ids as `send` reads its recipient, and raises
`ValueError` for one that is not a Discord id, before Discord is asked. A
reaction to a channel the bot cannot find, or to one that takes no message (a
forum, a category), is dropped.

## Capabilities & limits

`DiscordChannel` advertises text, rich (embeds), and media, with threading and
reactions. Max message length is 2000 characters.

Out of scope for now: interactive components (buttons/Views), slash commands,
and voice. Multiple attachments collapse to the first one (the rest are
recorded in metadata).

## Runnable example

See [`roomkit-examples/python/messaging/discord_bot.py`](https://github.com/roomkit-live/roomkit-examples/blob/main/python/messaging/discord_bot.py)
for an end-to-end echo bot:

```bash
DISCORD_BOT_TOKEN=... uv run --locked --extra discord python -m messaging.discord_bot
```
