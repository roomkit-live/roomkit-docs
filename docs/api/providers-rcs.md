# RCS Providers

Install `pip install "roomkit-providers>=0.6.0"` for delivery, webhook parsing
and signature verification. The SDK provides `RCSChannel`, `RCSProvider`,
`MockRCSProvider` and configuration validation without the native package.

Existing imports from `roomkit.providers.twilio` and `roomkit.providers.telnyx`
still work. Create a new provider when credentials change. For new code, use
`TwilioRCS` from `roomkit_providers.rcs.twilio` or `TelnyxRCS` from
`roomkit_providers.rcs.telnyx`. Each module also exports the corresponding
configuration and webhook reader. Direct clients serialize the entire event
to JSON. Keep local objects out of event metadata.

## Delivery and fallback

- Twilio uses the Messaging Service's fallback settings by default.
  Pass `fallback=False` for an RCS-only recipient (`rcs:` prefix).
  The immediate result reports RCS on acceptance. Check the status callback
  to determine the final delivery channel. Twilio has no capability lookup.
- Telnyx supports `check_capability(number)`. A refusal or connection failure
  returns `False`. Both fallback settings send the same request to
  `/v2/messages`. This endpoint cannot guarantee RCS-only delivery.
  On success, a missing `data.type` or the exact value `RCS` maps to RCS.
  Other values map to SMS with `fallback=True`.

## Base Classes

::: roomkit.providers.rcs.RCSProvider

::: roomkit.providers.rcs.RCSDeliveryResult

::: roomkit.providers.rcs.MockRCSProvider

## Text Length

`RCSChannel` cuts a text to 8000 characters. Twilio takes 1600 characters of a
body and Telnyx 3072 of a text: `TwilioRCSProvider` and `TelnyxRCSProvider` cut
a longer text to their vendor's limit, with RFC §6.6's `...`.

## Telnyx

::: roomkit.providers.telnyx.TelnyxRCSProvider

::: roomkit.providers.telnyx.TelnyxRCSConfig

::: roomkit.providers.telnyx.parse_telnyx_rcs_webhook

## Twilio

::: roomkit.providers.twilio.TwilioRCSProvider

::: roomkit.providers.twilio.TwilioRCSConfig

::: roomkit.providers.twilio.parse_twilio_rcs_webhook
