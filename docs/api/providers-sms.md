# SMS Providers

Install `pip install "roomkit-providers>=0.2.0"` for SMS and MMS delivery,
webhook parsing and verification. The SDK alone provides `SMSChannel`,
`SMSProvider`, `MockSMSProvider`, phone utilities and configuration validation.
RCS still uses the SDK providers. Twilio WhatsApp shares Twilio's SMS client
and needs the same optional package.

Existing imports such as `roomkit.providers.twilio.TwilioSMSProvider` and
`roomkit.providers.sms.extract_sms_meta` continue to work with the package
installed. A provider reads its settings at construction. Recreate it after
rotating credentials. The direct imports below serialize the entire event
to JSON. Keep application objects and binary metadata outside those events.

## Webhook Integration (Recommended)

Authenticate the request before decoding it. The SDK adapter protects split MMS diagnostics when using version 0.2.0 of the native package. This handler receives a verified payload. It uses the VoiceMeUp instance for split MMS and the common metadata reader for other messages.

```python
from roomkit import RoomKit
from roomkit_providers.sms import extract_sms_meta
from roomkit.providers.voicemeup import VoiceMeUpConfig, VoiceMeUpSMSProvider

kit = RoomKit()
voicemeup = VoiceMeUpSMSProvider(VoiceMeUpConfig(...))

async def handle_verified_sms(provider: str, payload: dict):
    channel_id = f"sms-{provider}"

    # VoiceMeUp needs special handling for MMS aggregation
    if provider == "voicemeup":
        message = voicemeup.parse_inbound(payload, channel_id=channel_id)
        if message is None:
            return {"ok": True, "buffered": True}  # Waiting for image part
        await kit.process_inbound(message)
        return {"ok": True}

    # All other providers: generic path
    meta = extract_sms_meta(provider, payload)

    await kit.process_webhook(meta, channel_id=channel_id)

    return {"ok": True}
```

### Delivery Status Tracking

Providers send webhooks for delivery status updates (sent, delivered, failed). Register a handler to track these:

```python
from roomkit import DeliveryStatus

@kit.on_delivery_status
async def track_delivery(status: DeliveryStatus):
    if status.status == "delivered":
        logger.info("Message %s delivered to %s", status.message_id, status.recipient)
    elif status.status == "failed":
        logger.error("Message %s failed: %s", status.message_id, status.error_message)
```

## SDK contracts and compatibility classes

::: roomkit.providers.sms.SMSProvider

::: roomkit.providers.sms.MockSMSProvider

## MMS Handling

RoomKit supports MMS (Multimedia Messaging Service) through SMS providers. When an MMS arrives, the channel type is automatically set to `mms` instead of `sms`.

### Media URL Re-hosting

**Important**: Provider media URLs (from VoiceMeUp, Twilio, etc.) should be re-hosted before forwarding to other channels. This is necessary because:

- Provider URLs may be temporary and expire
- Some providers block certain services (e.g., AI providers cannot fetch VoiceMeUp URLs)
- You maintain control over media availability

**Recommended**: Use a `BEFORE_BROADCAST` hook to automatically re-host media URLs before they reach AI channels. See [VoiceMeUp Media URL Restrictions](#voicemeup-media-url-restrictions) for a complete example.

### Provider Comparison

| Provider | MMS Support | Webhook Format | Notes |
|----------|-------------|----------------|-------|
| Twilio | Single webhook | `MediaUrl0`, `MediaUrl1`... | Up to 10 media per message |
| Sinch | Single webhook | `media[]` array | Full MMS support |
| Telnyx | Single webhook | `media_urls[]` array | Full MMS support |
| VoiceMeUp | **Split webhooks** | See below | Requires aggregation |

## Text Length

`SMSChannel` cuts a text to 1600 characters, a GSM-7 text's limit. A vendor
counts an SMS in the encoding of the text it sends: GSM-7 septets, a character
of the extension table (`€`, `[`, `]`, `{`, `}`, `|`, `~`, `^`, `\`, form feed)
taking two, or UTF-16 code units once the text holds one character outside
GSM-7 (an emoji, `ê`). Twilio and Telnyx take less than 1600 of some texts:
their provider cuts the text again, with RFC §6.6's `...`, to what its vendor
takes.

| Provider | GSM-7 text | Other text |
|----------|------------|------------|
| Twilio | 1600 septets | 1600 UTF-16 units |
| Telnyx | 1530 septets | 670 UTF-16 units |
| Sinch | the channel's 1600 | the channel's 1600 |
| VoiceMeUp | the channel's 1600 | the channel's 1600 |

A cut to the units' limit that keeps only GSM-7 characters goes out in septets,
so the text is cut to the septets' limit instead, before its first character
outside GSM-7: `"a" * 1000 + "ê"` reaches Telnyx as `"a" * 1000 + "..."`.
Twilio's API refuses a body past 1600 characters (`21617`), and
`TwilioSMS` cuts an SMS in UCS-2 to 1600 units, as the API takes it; a
carrier may still refuse a long UCS-2 SMS, which Twilio reports later
(`30019`), once the send has succeeded. Telnyx refuses an
SMS past the segments its destination takes (ten by default, up to 25 with some
aggregators) unless its messaging profile turns on `auto_chunk_long_messages`,
which splits it into several messages; `TelnyxSMS` sees neither, and
cuts to ten segments all the same.

An MMS (a message with media) is no SMS: `TwilioSMS` cuts its text to
the 1600 characters Twilio takes, unsegmented, and `TelnyxSMS` sends it
as the channel cut it, Telnyx documenting no limit for it.

## Sinch

::: roomkit.providers.sinch.SinchSMSProvider

::: roomkit.providers.sinch.SinchConfig

::: roomkit.providers.sinch.parse_sinch_webhook

## Telnyx

::: roomkit.providers.telnyx.TelnyxSMSProvider

::: roomkit.providers.telnyx.TelnyxConfig

## Twilio

::: roomkit.providers.twilio.TwilioSMSProvider

::: roomkit.providers.twilio.TwilioConfig

::: roomkit.providers.twilio.parse_twilio_webhook

## VoiceMeUp

::: roomkit.providers.voicemeup.VoiceMeUpSMSProvider

::: roomkit.providers.voicemeup.VoiceMeUpConfig

### VoiceMeUp MMS Split Webhooks

VoiceMeUp handles MMS differently from other providers. When a user sends an MMS (text + image), VoiceMeUp sends **two separate webhooks**:

1. **First webhook**: Contains the text message + a `.mms.html` metadata wrapper (not the actual image)
2. **Second webhook**: Contains the actual image (no text)

Both webhooks have **different `sms_hash` values**, making correlation non-trivial.

**Without aggregation**, you get two separate events — confusing for AI channels that receive the text question in one event and the image in another.

### Automatic MMS Aggregation

`VoiceMeUpSMSProvider.parse_inbound()` handles MMS aggregation, in a buffer of
its own per provider instance. When the first webhook arrives (text + `.mms.html`), it buffers the message and returns `None`. When the second webhook arrives (image), it merges them and returns a complete `InboundMessage`.

**Usage example**:

```python
from roomkit.providers.voicemeup import VoiceMeUpConfig, VoiceMeUpSMSProvider

voicemeup = VoiceMeUpSMSProvider(VoiceMeUpConfig(...))

# Optional: configure timeout behavior (default: 5s)
voicemeup.configure_mms(
    timeout_seconds=5.0,
    on_timeout=handle_orphaned_text,  # Called if image never arrives
)

async def handle_verified_voicemeup(payload: dict):
    """Accept only requests authenticated at your ingress."""
    message = voicemeup.parse_inbound(payload, channel_id="sms")

    if message is None:
        # First part buffered, waiting for image
        return {"ok": True, "buffered": True}

    # Complete message (SMS or merged MMS)
    await kit.process_inbound(message)
    return {"ok": True}
```

**How it works**:

| Webhook | Content | Action |
|---------|---------|--------|
| First (`.mms.html`) | Text + metadata | Buffer, return `None` |
| Second (image) | Media only | Merge with buffered text, return `InboundMessage` |
| Timeout | - | Emit text-only via `on_timeout` callback |

**Correlation key**: `source_number:destination_number:datetime_transmission`

### VoiceMeUp Media URL Restrictions

VoiceMeUp's CDN (`clients.voicemeup.com`) blocks certain services via `robots.txt`, including Anthropic's image fetcher. **Always re-host VoiceMeUp media** before sending to AI channels.

**Recommended: Use a filtered BEFORE_BROADCAST hook** to automatically re-host media URLs only for inbound MMS:

```python
import httpx2
from urllib.parse import urlparse
from roomkit import (
    ChannelType,
    EventDirection,
    HookResult,
    HookTrigger,
    RoomContext,
    RoomEvent,
    RoomKit,
    TextContent,
)
from roomkit.models import CompositeContent, MediaContent

# Domains that need re-hosting
REHOST_DOMAINS = {"clients.voicemeup.com", "dev-clients.voicemeup.com"}

def needs_rehosting(url: str) -> bool:
    return urlparse(url).netloc in REHOST_DOMAINS

async def rehost_url(url: str) -> str:
    """Download media and upload to your storage."""
    async with httpx2.AsyncClient(timeout=30.0) as client:
        response = await client.get(url)
        response.raise_for_status()
        # Upload to S3, Cloudflare R2, or local storage
        new_url = await upload_to_storage(response.content)
        return new_url

async def rehost_media_hook(event: RoomEvent, ctx: RoomContext) -> HookResult:
    """Re-host provider media URLs before broadcast to AI channels."""
    content = event.content

    if isinstance(content, MediaContent) and needs_rehosting(content.url):
        event.content = MediaContent(
            url=await rehost_url(content.url),
            mime_type=content.mime_type,
            caption=content.caption,
        )
    elif isinstance(content, CompositeContent):
        new_parts = []
        for part in content.parts:
            if isinstance(part, MediaContent) and needs_rehosting(part.url):
                new_parts.append(MediaContent(
                    url=await rehost_url(part.url),
                    mime_type=part.mime_type,
                    caption=part.caption,
                ))
            else:
                new_parts.append(part)
        event.content = CompositeContent(parts=new_parts)

    return HookResult.allow()

# Register the hook with filters — only runs for inbound SMS/MMS
kit = RoomKit()
kit.hook(
    HookTrigger.BEFORE_BROADCAST,
    name="rehost_media",
    channel_types={ChannelType.SMS, ChannelType.MMS},
    directions={EventDirection.INBOUND},
)(rehost_media_hook)
```

**Hook filtering** ensures the hook only runs for relevant events:
- `channel_types` — Only SMS and MMS events (not email, websocket, etc.)
- `directions` — Only inbound events (not AI responses going outbound)
- `channel_ids` — Optionally restrict to specific channel IDs (e.g., `{"sms-voicemeup"}`)

## Utilities

### Webhook Metadata

::: roomkit.providers.sms.WebhookMeta

::: roomkit.providers.sms.extract_sms_meta

### Delivery Status

::: roomkit.DeliveryStatus

### Phone Normalization

::: roomkit.providers.sms.normalize_phone

::: roomkit.providers.sms.is_valid_phone

### Telnyx Webhook

::: roomkit.providers.telnyx.parse_telnyx_webhook
