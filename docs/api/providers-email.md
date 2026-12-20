# Email Providers

## Elastic Email

Install the delivery package with `pip install "roomkit-providers>=0.2.0"`.
Existing code can keep importing `ElasticEmailConfig` and `ElasticEmailProvider` from
`roomkit.providers.elasticemail`. The SDK validates the configuration on its own
and loads the provider when you construct `ElasticEmailProvider`.
The provider reads the configuration once. Create a new provider when rotating
the API key or changing the sender.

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

## Channel contract and test provider

::: roomkit.providers.email.EmailProvider

::: roomkit.providers.email.MockEmailProvider
