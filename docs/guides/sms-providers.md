# SMS & RCS Providers

RoomKit supports 4 SMS providers (Twilio, Telnyx, Sinch, VoiceMeUp) and 2 RCS providers (Twilio RCS, Telnyx RCS). All providers implement the `SMSProvider` or `RCSProvider` ABC and use async HTTP communication.

Install `pip install "roomkit-providers>=0.32.0"` for SMS and MMS delivery,
webhook parsing and verification. The SDK alone provides `SMSChannel`,
`SMSProvider`, `MockSMSProvider` and phone utilities. Install the package to validate vendor settings.
Twilio WhatsApp and both RCS providers use the same optional package.

See the [SMS API](../api/providers-sms.md) for existing SDK imports and the [offline examples](https://github.com/roomkit-live/roomkit-examples/tree/main/python/messaging).

## Quick Start

```python
from __future__ import annotations

from roomkit import RoomKit
from roomkit.channels import SMSChannel
from roomkit_providers.sms.twilio import TwilioConfig, TwilioSMS

provider = TwilioSMS(
    TwilioConfig(
        account_sid="ACxxxxxxxxxx",
        auth_token="your-auth-token",
        from_number="+15551234567",
    )
)

sms = SMSChannel("sms-main", provider=provider)

kit = RoomKit()
kit.register_channel(sms)

await kit.create_room(room_id="r1")
await kit.attach_channel("r1", "sms-main", metadata={"phone_number": "+15559999999"})
```

---

## Twilio

The most widely used SMS provider. Supports SMS, MMS, and Messaging Services.

```python
from __future__ import annotations

from roomkit_providers.sms.twilio import TwilioConfig, TwilioSMS

provider = TwilioSMS(
    TwilioConfig(
        account_sid="ACxxxxxxxxxx",
        auth_token="your-auth-token",
        from_number="+15551234567",
        messaging_service_sid="MGxxxxxxxxxx",    # Optional, recommended for production
        timeout=10.0,
    )
)
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `account_sid` | required | Twilio account SID |
| `auth_token` | required | Auth token (stored as `SecretStr`) |
| `from_number` | required | Default sender number (E.164) |
| `messaging_service_sid` | `None` | Messaging Service ID (better rate limits, A/B testing) |
| `timeout` | `10.0` | HTTP timeout in seconds |
| `api_base_url` | `https://api.twilio.com` | Another Twilio API host (a sandbox, a local fake under test); HTTPS, or plain HTTP to this machine only |

### Webhook Handling

Twilio sends **form-encoded** webhooks (unlike other providers which use JSON):

```python
from __future__ import annotations

from fastapi import Request, Response
from roomkit_providers.sms.twilio import parse_twilio_webhook

PUBLIC_WEBHOOK_URL = "https://example.com/webhook/twilio"
@app.post("/webhook/twilio")
async def twilio_webhook(request: Request):
    is_valid = provider.verify_signature(
        payload=await request.body(),
        signature=request.headers.get("X-Twilio-Signature", ""),
        url=PUBLIC_WEBHOOK_URL,
    )
    if not is_valid:
        return Response(status_code=403)

    payload = dict(await request.form())
    inbound = parse_twilio_webhook(payload, channel_id="sms-main")
    if inbound:
        await kit.process_inbound(inbound)

    return Response(content="<Response/>", media_type="application/xml")
```

**Signature verification**: HMAC-SHA1 based. Requires the full webhook URL.

**MMS support**: Up to 10 media URLs per message, automatically detected from webhook fields `NumMedia`, `MediaUrl0`, etc.

---

## Telnyx

Modern API with ED25519 signature verification and JSON webhooks.

```python
from __future__ import annotations

from roomkit_providers.sms.telnyx import TelnyxConfig, TelnyxSMS

provider = TelnyxSMS(
    TelnyxConfig(
        api_key="KEYxxxxxxxxxx",
        from_number="+15551234567",
        messaging_profile_id="xxxxxxxxxx",    # Optional
        timeout=10.0,
    ),
    public_key="your-public-key",              # For webhook verification
)
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `api_key` | required | Telnyx API key (Bearer token) |
| `from_number` | required | Default sender (E.164) |
| `messaging_profile_id` | `None` | Messaging profile for webhook routing |
| `public_key` | `None` | ED25519 public key for webhook verification |
| `api_base_url` | `https://api.telnyx.com` | Another Telnyx API host (a local fake under test); HTTPS, or plain HTTP to this machine only |

### Webhook Handling

```python
from __future__ import annotations

from fastapi import Request, Response
from roomkit_providers.sms import extract_sms_meta

@app.post("/webhook/telnyx")
async def telnyx_webhook(request: Request):
    # Verify ED25519 signature
    is_valid = provider.verify_signature(
        payload=await request.body(),
        signature=request.headers.get("Telnyx-Signature-ed25519", ""),
        timestamp=request.headers.get("Telnyx-Timestamp", ""),
    )
    if not is_valid:
        return Response(status_code=403)

    payload = await request.json()
    meta = extract_sms_meta("telnyx", payload)
    await kit.process_webhook(meta, channel_id="sms-main")

    return {"status": "ok"}
```

**Webhook events**: `message.received`, `message.sent`, `message.delivered`, `message.failed`

The native SMS provider verifies Ed25519 signatures using the public key passed to `TelnyxSMS`.

---

## Sinch

Regional API endpoints for compliance and low latency.

```python
from __future__ import annotations

from roomkit_providers.sms.sinch import SinchConfig, SinchSMS

provider = SinchSMS(
    SinchConfig(
        service_plan_id="your-plan-id",
        api_token="your-api-token",
        from_number="+15551234567",
        region="us",                          # us, eu, au, br, ca
        webhook_secret="your-webhook-secret",
        timeout=10.0,
    )
)
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `service_plan_id` | required | Sinch service plan ID |
| `api_token` | required | API token (Bearer) |
| `from_number` | required | Default sender (E.164) |
| `region` | `"us"` | API region: `us`, `eu`, `au`, `br`, `ca` |
| `webhook_secret` | `None` | HMAC-SHA1 webhook verification secret |
| `api_base_url` | the region's | Another XMS API host (a local fake under test); HTTPS, or plain HTTP to this machine only |

### Webhook Handling

```python
from __future__ import annotations

from fastapi import Request, Response
from roomkit_providers.sms.sinch import parse_sinch_webhook

@app.post("/webhook/sinch")
async def sinch_webhook(request: Request):
    is_valid = provider.verify_signature(
        payload=await request.body(),
        signature=request.headers.get("X-Sinch-Signature", ""),
    )
    if not is_valid:
        return Response(status_code=403)

    payload = await request.json()
    inbound = parse_sinch_webhook(payload, channel_id="sms-main")
    if inbound:
        await kit.process_inbound(inbound)

    return {"status": "ok"}
```

**Regional endpoints**: API URL is `https://{region}.sms.api.sinch.com/xms/v1/{plan_id}/batches`. Choose the region closest to your users for lower latency.

**MMS**: Supports media via `type: mt_media` with flexible single/multiple media handling.

---

## VoiceMeUp

Canadian provider with unique split-webhook MMS handling and long message auto-segmentation.

```python
from __future__ import annotations

from roomkit_providers.sms.voicemeup import VoiceMeUpConfig, VoiceMeUpSMS

provider = VoiceMeUpSMS(
    VoiceMeUpConfig(
        username="your-username",
        auth_token="your-auth-token",
        from_number="+15145551234",
        environment="production",             # or "sandbox"
        timeout=10.0,
    )
)
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `username` | required | API username |
| `auth_token` | required | Auth token |
| `from_number` | required | Default sender (E.164) |
| `environment` | `"production"` | `"production"` or `"sandbox"` for testing |
| `api_base_url` | the environment's | Another API host (a local fake under test); HTTPS, or plain HTTP to this machine only |

### MMS Aggregation

VoiceMeUp sends MMS as **two separate webhooks** — a text/metadata wrapper first, then the media attachment. RoomKit handles this automatically:

```python
from __future__ import annotations

from roomkit_providers.sms.voicemeup import VoiceMeUpConfig, VoiceMeUpSMS

provider = VoiceMeUpSMS(VoiceMeUpConfig(...))

# Configure MMS aggregation
async def on_mms_timeout(msg):
    logger.warning("MMS image never arrived")

provider.configure_mms(timeout_seconds=5.0, on_timeout=on_mms_timeout)


async def process_verified_voicemeup(payload: dict):
    """Call only after authenticating the request at your ingress."""

    # Returns None if buffering (waiting for second part)
    # Returns InboundMessage when complete
    inbound = provider.parse_inbound(payload, channel_id="sms-main")
    if inbound:
        await kit.process_inbound(inbound)

    return {"status": "ok"}
```

When using `roomkit-providers==0.2.0` directly, split MMS diagnostics can include phone numbers. Upgrade to `roomkit-providers>=0.32.0` for diagnostics that omit these numbers.

**Long messages**: Auto-segmented at 1000 characters.

**Media**: One attachment per message.

**Sandbox**: Use `environment="sandbox"` for development — routes to `dev-clients.voicemeup.com`.

---

## RCS Providers

Use the native providers for RCS text and media. See the [RCS API](../api/providers-rcs.md)
for SDK compatibility and fallback behavior.

### Twilio RCS

```python
import os

from roomkit import RCSChannel
from roomkit_providers.rcs.twilio import TwilioRCS, TwilioRCSConfig

provider = TwilioRCS(TwilioRCSConfig(
    account_sid=os.environ["TWILIO_ACCOUNT_SID"],
    auth_token=os.environ["TWILIO_AUTH_TOKEN"],
    messaging_service_sid=os.environ["TWILIO_MESSAGING_SERVICE_SID"],
))
kit.register_channel(RCSChannel("rcs-main", provider=provider, fallback=True))
```

Use an RCS-enabled Messaging Service. Pass `fallback=False` for RCS-only
delivery. Use Twilio's status callback to determine the final channel.
For incoming messages, configure the exact public webhook URL in advance
and verify the signature before parsing the form.

```python
from fastapi import Request, Response
from roomkit_providers.rcs.twilio import parse_twilio_rcs_webhook

public_url = os.environ["TWILIO_RCS_WEBHOOK_URL"]

@app.post("/webhook/twilio-rcs")
async def rcs_webhook(request: Request):
    body = await request.body()
    signature = request.headers.get("X-Twilio-Signature", "")
    if not signature or not provider.verify_signature(body, signature, url=public_url):
        return Response(status_code=403)
    payload = dict(await request.form())
    inbound = parse_twilio_rcs_webhook(payload, channel_id="rcs-main")
    await kit.process_inbound(inbound)
    return Response(content="<Response/>", media_type="application/xml")
```

### Telnyx RCS

Telnyx can check a number's capability. The current `/v2/messages` endpoint
cannot enforce `fallback=False`, even after a successful check.

```python
import os

from roomkit import RCSChannel
from roomkit_providers.rcs.telnyx import TelnyxRCS, TelnyxRCSConfig

telnyx = TelnyxRCS(
    TelnyxRCSConfig(
        api_key=os.environ["TELNYX_API_KEY"],
        agent_id=os.environ["TELNYX_AGENT_ID"],
    ),
    public_key=os.environ["TELNYX_PUBLIC_KEY"],
)
can_rcs = await telnyx.check_capability("+15559999999")
rcs = RCSChannel("rcs-telnyx", provider=telnyx)
```

### RCS Channel Capabilities

RCS channels support richer content than SMS:

```python
# SMS capabilities (for comparison)
ChannelCapabilities(
    media_types=[ChannelMediaType.TEXT, ChannelMediaType.MEDIA],
    max_length=1600,
)

# RCS capabilities
ChannelCapabilities(
    media_types=[ChannelMediaType.TEXT, ChannelMediaType.RICH, ChannelMediaType.MEDIA],
    max_length=8000,
    supports_read_receipts=True,
    supports_typing=True,
    supports_rich_text=True,
    supports_buttons=True,
    supports_quick_replies=True,
    supports_cards=True,
)
```

---

## Unified Webhook Parsing

The `extract_sms_meta()` utility normalizes webhooks across all providers:

```python
from __future__ import annotations

from roomkit_providers.sms import extract_sms_meta

meta = extract_sms_meta("twilio", payload)     # or "telnyx", "sinch", "voicemeup"

if meta.is_inbound:
    inbound = meta.to_inbound(channel_id="sms-main")
    await kit.process_inbound(inbound)
elif meta.is_status:
    status = meta.to_status()
    # Handle delivery status (sent, delivered, failed)
```

**WebhookMeta fields**: `sender`, `recipient`, `body`, `external_id`, `timestamp`, `media_urls`, `direction`, `event_type`, `raw`.

## Phone Number Utilities

The SMS, RCS and WhatsApp channels already compare and store numbers in E.164
for routing (set `default_country_code` on the channel for numbers your
provider or your users write without it; see
[Phone numbers in E.164](../features.md#phone-numbers-in-e164)). The helpers
below validate a number a person typed, with the `phonenumbers` metadata:

```python
from __future__ import annotations

from roomkit.providers.sms import is_valid_phone, normalize_phone

# Normalize to E.164 format
number = normalize_phone("418-555-1234", default_region="CA")
# → "+14185551234"

# Validate
if is_valid_phone("+15145551234"):
    print("Valid!")
```

Requires: `pip install roomkit[phonenumbers]`

---

## Provider Comparison

| Feature | Twilio | Telnyx | Sinch | VoiceMeUp |
|---------|--------|--------|-------|-----------|
| **SMS** | Yes | Yes | Yes | Yes |
| **MMS** | Up to 10 URLs | Multiple URLs | Multiple URLs | 1 attachment |
| **RCS** | Yes (via Messaging Service) | Yes (agent-based) | No | No |
| **Webhook format** | Form-encoded | JSON | JSON | JSON |
| **Signature** | HMAC-SHA1 | ED25519 | HMAC-SHA1 | N/A |
| **Regional endpoints** | No | No | us/eu/au/br/ca | No |
| **Messaging Service** | Yes | Profile-based | Plan-based | No |
| **Sandbox** | Test credentials | N/A | N/A | Yes |
| **Long message split** | Provider-side | Provider-side | Provider-side | Client-side (1000 chars) |
| **MMS aggregation** | Single webhook | Single webhook | Single webhook | Split webhook (auto-merged) |
| **Capability check** | No | RCS only | No | No |

## Testing with MockSMSProvider

```python
from __future__ import annotations

from roomkit.channels import SMSChannel
from roomkit.providers.sms import MockSMSProvider

provider = MockSMSProvider()
sms = SMSChannel("sms-test", provider=provider, from_number="+15550001111")

# ... run your test ...

# Assert messages were sent
assert len(provider.sent) == 1
assert provider.sent[0]["to"] == "+15559999999"
```
