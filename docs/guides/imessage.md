# iMessage Providers

`IMessageChannel` routes text by conversation. The channel tracks the chat
and the author separately. An `IMessageProvider` delivers replies through
your messaging service. You can change providers without changing how a
room handles incoming messages.

## Test a reply offline

This example creates a room from an inbound message, posts a reply and
checks the destination. It uses the in-memory mock and needs no credentials.

```python
import asyncio

from roomkit import IMessageChannel, InboundMessage, RoomKit, TextContent
from roomkit.providers.imessage import MockIMessageProvider


async def main() -> None:
    kit = RoomKit()
    provider = MockIMessageProvider()
    kit.register_channel(IMessageChannel("support", provider=provider))
    try:
        result = await kit.process_inbound(
            InboundMessage(
                channel_id="support",
                sender_id="alex@example.com",
                metadata={"chat_id": "chat-42"},
                idempotency_key="support:message-17",
                content=TextContent(body="Are you open?"),
            )
        )
        assert result.event is not None
        await kit.post(result.event.room_id, "We open at 9.")
        assert provider.sent[0]["to"] == "chat-42"
    finally:
        await kit.close()


asyncio.run(main())
```

## Connect a service

Implement [`IMessageProvider`](../api/providers-imessage.md) and pass the
instance as `provider` when you register the channel. The adapter below
takes an async function that accepts a chat ID and text, returns the service's
message ID on acceptance and raises on failure.

```python
from collections.abc import Awaitable, Callable

from roomkit import ProviderResult, RoomEvent, TextContent
from roomkit.providers.imessage import IMessageProvider


class TextProvider(IMessageProvider):
    def __init__(self, send_text: Callable[[str, str], Awaitable[str]]) -> None:
        self.send_text = send_text

    async def send(self, event: RoomEvent, to: str) -> ProviderResult:
        if not isinstance(event.content, TextContent):
            return ProviderResult(success=False, error="Only text is supported")
        message_id = await self.send_text(to, event.content.body)
        return ProviderResult(success=True, provider_message_id=message_id)
```

Replace `MockIMessageProvider()` in the first example with
`TextProvider(client.send_text)` for a client with that signature. A
successful result means the service accepted the message. Track delivery
receipts separately. If the provider owns a client, release it in
`async def close(self)`.

## Map inbound messages

Authenticate the service event before passing it to RoomKit. For signed
webhooks, implement the service's signature check over the original bytes.
The base `verify_signature` raises `NotImplementedError`.

| RoomKit field | Value from the service |
| --- | --- |
| `channel_id` | The registered channel for this account or line |
| `metadata["chat_id"]` | The opaque identifier of the conversation |
| `sender_id` | The author's phone number, Apple account email or stable alias |
| `idempotency_key` | A stable message ID scoped to the account or line |

Reject an inbound event that lacks a chat ID. Never substitute the author's
address. One author can participate in several conversations. RoomKit stores
the chat ID as `imessage_chat_id` on the binding and passes it as `to` on
replies. When attaching an existing conversation, set that binding metadata
yourself. Use a distinct channel ID per account if their chat IDs can overlap.
