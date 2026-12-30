# WhatsApp Providers

## Twilio WhatsApp

Install `roomkit-providers>=0.32.0`. The Messages API supports sending through
a WhatsApp-enabled sender or a messaging service.

```python
from roomkit import WhatsAppChannel
from roomkit_providers.whatsapp.twilio import TwilioConfig, TwilioWhatsApp

def business_channel(config: TwilioConfig) -> WhatsAppChannel:
    return WhatsAppChannel("business", provider=TwilioWhatsApp(config))
```

Verify the inbound signature with the URL Twilio called, then use
`parse_twilio_whatsapp_webhook(payload, channel_id="business")` from the same
module. For SMS and WhatsApp on one number, select the channel by the
`whatsapp:` prefix on the verified sender.

::: roomkit.providers.whatsapp.WhatsAppProvider

::: roomkit.providers.whatsapp.MockWhatsAppProvider

## Personal account with a linked device

Use a test account. This unofficial client may trigger account restrictions.
The [Twilio WhatsApp channel](../features.md#whatsapp-channel) uses a separate transport.

Install `pip install roomkit "roomkit-providers>=0.6.0"`. The classes below
come from the native package. On the RoomKit development branch, the public
imports `roomkit.sources.WhatsAppPersonalSourceProvider` and
`roomkit.providers.whatsapp.WhatsAppPersonalProvider` resolve to the same classes and warn about their future removal.

### Moving from Neonize

1. Stop the old listener. Keep its SQLite or PostgreSQL database intact.
   The new source cannot import it and no longer accepts `db=`.
2. From [roomkit-examples/python](https://github.com/roomkit-live/roomkit-examples/tree/main/python),
   choose a new private device directory. Run the first command once. On
   your phone, open **Linked devices → Link a device** and scan the local QR.
3. Run the second command. Send a private text from a second account.
   Expect one receipt notice. The inbox sends no replies. Pass `--show-text`
   only to display message contents on a private terminal.

```bash
uv run --locked --extra whatsapp-personal python messaging/whatsapp/whatsapp_personal.py ~/.roomkit/whatsapp --pair
uv run --locked --extra whatsapp-personal python -m messaging.whatsapp_inbox ~/.roomkit/whatsapp
```

Keep the directory and QR private. Reuse the directory across restarts.
Once you have verified receipt, you can unlink the old device from the phone.
Pairing a new device leaves the old database untouched.

### Attach a linked account

With an open `RoomKit` instance named `kit`, register the channel and
attach the source to the same channel ID. The source owns the connection.

```python
from pathlib import Path

from roomkit_providers.whatsapp.personal import (
    WhatsAppDevice,
    WhatsAppPersonalProvider,
    WhatsAppPersonalSourceProvider,
)

device = WhatsAppDevice(Path.home() / ".roomkit" / "whatsapp")
source = WhatsAppPersonalSourceProvider(device, "wa-personal", live_only=True)
provider = WhatsAppPersonalProvider(source)
kit.register_channel(provider.channel())
await kit.attach_source(source.channel_id, source)
```

Close the kit when done. See [source options](sources.md#whatsapppersonalsourceprovider)
for groups, pending messages and media.

### Changes to delivery and callbacks

Use RoomKit hooks to observe incoming messages. The native source does
not expose the old Neonize client, custom parser or raw event callbacks.

* The channel sends text and rich messages with up to three reply buttons.
  It supports typing. It does not advertise general media or location sends,
  read receipts, native edits or revocations.
* For direct operations use `source.send_text`, `source.send_typing` or
  `source.send_voice_note`. To reply or react to an incoming message, use
  `reply_text`, `react_to_private` or `react_to_group` with the original
  `InboundMessage`.
* Receiving a media event does not download its contents. Authorize the
  sender and request before calling `download_private_media` or
  `download_group_media`.
