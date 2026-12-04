# RCS Providers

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
