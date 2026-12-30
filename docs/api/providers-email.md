# Email Providers

Install both delivery providers with `pip install "roomkit-providers>=0.32.0"`.
The base SDK provides `MockEmailProvider`. Install the package to validate vendor settings.
For compatibility, applications can still import `SendGridConfig` and `SendGridProvider` from
`roomkit.providers.sendgrid`, or `ElasticEmailConfig` and `ElasticEmailProvider`
from `roomkit.providers.elasticemail`. These imports are deprecated. New applications should use the direct imports below. Each provider reads its configuration once. Create a new
provider when rotating a key or changing the sender.

When calling `send()` with the direct imports below, the Python binding
serializes the whole `RoomEvent` to JSON before contacting the mail service.
For example, raw binary data in `SystemContent.data` can prevent delivery
even when the body is plain text. Keep application objects outside the event
and use a `MediaContent` data URI for an attachment. The SDK compatibility
classes above omit application metadata and content fields that the email
renderer ignores.

## Elastic Email

```python
import os

from roomkit import EmailChannel
from roomkit_providers.email.elasticemail import ElasticEmail, ElasticEmailConfig

config = ElasticEmailConfig(
    api_key=os.environ["ELASTIC_EMAIL_API_KEY"],
    from_email=os.environ["EMAIL_FROM"],
)
channel = EmailChannel("email-main", provider=ElasticEmail(config))
```

Set `email_address` and `subject` in the channel binding's metadata. The
[Elastic Email example](https://github.com/roomkit-live/roomkit-examples/blob/main/python/messaging/elasticemail.py)
checks the delivery result and prints the transaction ID. Running it sends one real email.

## SendGrid

```python
import os

from roomkit import EmailChannel
from roomkit_providers.email.sendgrid import SendGrid, SendGridConfig

config = SendGridConfig(
    api_key=os.environ["SENDGRID_API_KEY"],
    from_email=os.environ["EMAIL_FROM"],
)
channel = EmailChannel("email-main", provider=SendGrid(config))
```

The [SendGrid example](https://github.com/roomkit-live/roomkit-examples/blob/main/python/messaging/sendgrid.py)
uses the same binding metadata and sends one real email. A successful request
returns the `X-Message-Id` header as `provider_message_id` when present. Acceptance
by SendGrid does not guarantee delivery to the inbox.

## Channel contract and test provider

::: roomkit.providers.email.EmailProvider

::: roomkit.providers.email.MockEmailProvider
