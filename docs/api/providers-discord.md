# Discord Provider

`DiscordGateway` receives messages over a persistent WebSocket. `DiscordBot`
uses the same session to send replies and reactions over the REST API.
Install `roomkit[discord]` or add `roomkit-providers>=0.32.0` to your RoomKit application.

Recreate the gateway and bot together after changing the token or intents. Restarting the same gateway reuses its original settings.

Existing imports of `DiscordGatewaySource` and `DiscordBotProvider` remain available.
The SDK source's `client` property exposes the native gateway while active.
Migrate direct calls on `discord.Client` to `provider.send(event, to=channel_id)`
and `provider.send_reaction(channel_id, message_id, emoji)`. Custom parsers receive
a `DiscordMessage` view with the message fields the default parser uses.

::: roomkit.providers.discord.DiscordBotProvider

::: roomkit.providers.discord.DiscordConfig

::: roomkit.providers.discord.MockDiscordProvider

::: roomkit.sources.DiscordGatewaySource

::: roomkit.sources.parse_discord_message
