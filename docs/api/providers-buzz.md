# Buzz Provider

Install `roomkit-providers>=0.32.0` to run the [Buzz relay examples](../guides/buzz.md).
The SDK on `main` re-exports the native pair. A relay and its provider
share one identity. Use the provider for outbound messages and reactions.
The source no longer exposes a BuzzKit client.

## Relay and delivery

```python
from roomkit import BuzzChannel
from roomkit_providers.buzz.relay import Buzz, BuzzConfig, BuzzRelay

source = BuzzRelay(BuzzConfig.from_env(), "buzz", relay_channel_id=channel_uuid)
provider = Buzz(source)
kit.register_channel(BuzzChannel("buzz", provider=provider))
await kit.attach_source("buzz", source)
```

| SDK import | Operation |
|---|---|
| `roomkit.sources.BuzzRelaySource` | `BuzzRelay(config, channel_id, relay_channel_id=...)` subscribes to one relay channel. Use `on_event` for reactions and `on_owner_command` for authorized owner commands. |
| `roomkit.providers.buzz.BuzzProvider` | `Buzz(source)` signs and publishes messages. Use `send_reaction(target_event_id, emoji)` to add a reaction and `remove_reaction(reaction_event_id)` to retract it. |
| `roomkit.sources.parse_buzz_event` | `parse_buzz_event(event, channel_id, own_pubkey=...)` reads a kind-9 message. By default it drops the agent's own events when its public key is known. |

## Configuration and testing

::: roomkit_providers.buzz.relay.BuzzConfig

::: roomkit.providers.buzz.MockBuzzProvider

::: roomkit_providers.voice.huddle_announcement_parser

## Agent lifecycle

::: roomkit_providers.buzz.agent.BuzzAgent

::: roomkit_providers.buzz.agent.BuzzAgentStopCause

## Voice (huddles)

::: roomkit_providers.voice.BuzzHuddleBackend

::: roomkit_providers.voice.BuzzHuddleWatcher
