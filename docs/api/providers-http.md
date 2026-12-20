# HTTP Providers

Install `roomkit-providers>=0.2.0` for outbound delivery and inbound parsing.
The SDK still supplies the channel, `HTTPProvider` and `MockHTTPProvider`.
Existing imports from `roomkit.providers.http` remain available.

```python
from roomkit import HTTPChannel
from roomkit.providers.http import parse_http_webhook
from roomkit_providers.http.webhook import HTTPProviderConfig, WebhookHTTP

config = HTTPProviderConfig(webhook_url="https://api.example.com/messages")
http = HTTPChannel("webhook", provider=WebhookHTTP(config))
```

Attach the channel with `metadata={"recipient_id": "user-123"}`. Authenticate
incoming requests in your application before calling
`parse_http_webhook(payload, channel_id="webhook")`. The parser does not
authenticate the sender. Use the SDK reader with the 0.2.0 wheel to keep
large integers exact in metadata and the original request. Recreate the
provider after changing its endpoint or credentials.

The configuration rejects private, loopback, link-local, reserved and
multicast addresses. DNS can change after validation. To check the address
at connection time, keep the SDK adapter and supply your own
`httpx2.AsyncBaseTransport`. This also works with `httpx2.MockTransport`
in tests. Every POST then goes through that transport. A transport built
on `httpx` raises `TypeError`.

```python
from roomkit.providers.http import HTTPProviderConfig, WebhookHTTPProvider

config = HTTPProviderConfig(webhook_url="https://api.example.com/messages")
provider = WebhookHTTPProvider(config, transport=my_transport)
```

::: roomkit.providers.http.HTTPProvider

::: roomkit.providers.http.MockHTTPProvider

::: roomkit.providers.http.WebhookHTTPProvider
