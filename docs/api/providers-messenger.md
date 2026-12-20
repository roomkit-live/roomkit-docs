# Messenger Providers

Install `roomkit-providers>=0.2.0` alongside RoomKit for the Graph client,
signature verification and webhook parsing. The channel, configuration,
provider interface and mock work with the SDK alone. Existing imports of
`FacebookMessengerProvider` and `parse_messenger_webhook` from
`roomkit.providers.messenger` continue to work.

## Receive messages

Keep the original request bytes until the signature check succeeds.
Pass the value of the `X-Hub-Signature-256` header as `signature`.

```python
import json
import os

from roomkit import MessengerChannel
from roomkit_providers.messenger.facebook import (
    FacebookMessenger,
    MessengerConfig,
    parse_messenger_webhook,
)

provider = FacebookMessenger(MessengerConfig(
    page_access_token=os.environ["PAGE_ACCESS_TOKEN"],
    app_secret=os.environ["APP_SECRET"],
))
channel = MessengerChannel("fb", provider=provider)


def receive(body: bytes, signature: str):
    if not provider.verify_signature(body, signature):
        raise PermissionError("Invalid Messenger signature")
    return parse_messenger_webhook(json.loads(body), "fb")
```

The parser returns one inbound message per text event in order, skipping
receipts. Each message carries its own event in `raw_payload`. Use the
SDK parser with the 0.2.0 wheel if audit fields include integers beyond
64 bits. Its compatibility adapter restores their precision.

## Send messages

Set `facebook_user_id` on the room binding to the recipient's page-scoped
ID. A picture with a caption produces two requests. If the picture succeeds
and the caption fails, the provider sets `retryable=False`. Never replay
the whole event after a partial delivery. Meta can accept a part without
returning an ID. Use `result.metadata.get("sent_message_ids", [])` for
diagnostics only. Recreate the client after rotating the page
token or app secret. Close it with `await provider.close()` when using
it outside RoomKit.

## SDK interface

::: roomkit.providers.messenger.MessengerProvider

::: roomkit.providers.messenger.MockMessengerProvider
