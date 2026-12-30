# HTTP Providers

Install `roomkit-providers>=0.32.0` for outbound delivery and inbound parsing.
The SDK still supplies the channel, `HTTPProvider` and `MockHTTPProvider`.
The legacy client and parser imports now warn about their future removal.

```python
from roomkit import HTTPChannel
from roomkit_providers.http.webhook import HTTPProviderConfig, WebhookHTTP, parse_http_webhook

config = HTTPProviderConfig(webhook_url="https://api.example.com/messages")
http = HTTPChannel("webhook", provider=WebhookHTTP(config))
```

Attach the channel with `metadata={"recipient_id": "user-123"}`. Authenticate
incoming requests in your application before calling
`parse_http_webhook(payload, channel_id="webhook")`. The parser does not
authenticate the sender. The native reader preserves large integer identifiers
in metadata and the original request. Recreate the
provider after changing its endpoint or credentials.

The configuration rejects private, loopback, link-local, reserved and
multicast addresses. DNS can change after validation. To check the address
at connection time, pass the native client a trusted
`httpx2.AsyncBaseTransport`. This also works with `httpx2.MockTransport`
in tests. All requests use this transport and redirects are disabled. A transport built
on `httpx` raises `TypeError`.

```python
from roomkit_providers.http.webhook import HTTPProviderConfig, WebhookHTTP

config = HTTPProviderConfig(webhook_url="https://api.example.com/messages")
provider = WebhookHTTP(config, transport=my_transport)
```

::: roomkit.providers.http.HTTPProvider

::: roomkit.providers.http.MockHTTPProvider

::: roomkit.providers.http.WebhookHTTPProvider
