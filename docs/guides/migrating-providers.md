# Migrate Python providers

Install the native package alongside the Python SDK. The current RoomKit development
branch warns when an application imports a migrated provider through its old public
name. These aliases will be removed in a future release. The direct imports below
also work with the published SDK on supported platforms.

```bash
python -m pip install --upgrade roomkit "roomkit-providers>=0.6.0"
```

Upgrading the base SDK alone can leave an older provider package installed.
If a classifier uses `client=` or a webhook uses a custom transport, upgrade
both packages together. The SDK reports the installed version when these
operations require a newer binding.

Keep channels, events, interfaces and mocks in `roomkit`. In application code, move
the provider and its configuration together. Recreate clients after changing
credentials or endpoints. Offline SDK catalogs remain available without the wheel.

## Chat

Before

```python
import os
from roomkit import AIChannel
from roomkit.providers.openai import OpenAIAIProvider, OpenAIConfig

config = OpenAIConfig(api_key=os.environ["OPENAI_API_KEY"], model="gpt-6.2-sol")
channel = AIChannel("assistant", provider=OpenAIAIProvider(config))
```

After

```python
import os
from roomkit import AIChannel
from roomkit_providers.llm.openai import OpenAI, OpenAIConfig

config = OpenAIConfig(api_key=os.environ["OPENAI_API_KEY"], model="gpt-6.2-sol")
channel = AIChannel("assistant", provider=OpenAI(config))
```

Set the API key and any supported gateway URL explicitly. A vendor SDK's environment
variables may have no effect on the native client. Check the
[chat client table](../api/providers-ai.md#native-chat-clients) for each vendor.
For vLLM, replace the factory call with `VLLM(config)`.

## Delivery and inbound webhooks

Before

```python
from roomkit.providers.twilio import TwilioConfig, TwilioWhatsAppProvider
from roomkit.providers.http import HTTPProviderConfig, WebhookHTTPProvider, parse_http_webhook
```

After

```python
from roomkit_providers.whatsapp.twilio import TwilioConfig, TwilioWhatsApp
from roomkit_providers.http.webhook import HTTPProviderConfig, WebhookHTTP, parse_http_webhook
```

- Pass `TwilioWhatsApp(config)` to `WhatsAppChannel`. The SMS and WhatsApp
  clients share `TwilioConfig`. Verify the webhook signature with the public URL
  Twilio called, then use `parse_twilio_whatsapp_webhook` for WhatsApp.
- For [HTTP webhooks](../api/providers-http.md), pass a trusted
  `httpx2.AsyncBaseTransport` to `WebhookHTTP(config, transport=transport)` if
  your application controls connections. The native package is required even with
  a custom transport. Redirects are disabled. Keep the transport dedicated to this
  client. Closing the provider closes it.
- For [WhatsApp Personal](../api/providers-whatsapp.md#moving-from-neonize),
  pair the device in a new private directory and pass a `WhatsAppDevice` instead
  of `db=`. Existing Neonize databases remain untouched. Move raw client callbacks
  to the source's typed operations. A Twilio account does not need this pairing.
- For [Buzz](../api/providers-buzz.md), use the relay and its paired provider.
  Replace access to `BuzzRelaySource.client` with public relay operations.
  Voice huddles still use BuzzKit.

## Classifiers and media

Pass RoomKit question and answer types to the classifier. Use an explicit
`model="gemini-decision-1"` to retain the SDK's Gemini default when replacing
it with the new client, which defaults to `gemini-decision-2`.

```python
from roomkit_providers.classifiers.openai import OpenAIClassifier

def classify_with(existing_client):
    return OpenAIClassifier(client=existing_client)
```

OpenAI, Gemini, Jev and System One support caller-owned Python SDK clients.
Install the corresponding vendor SDK for this mode. The adapter runs on the
application's event loop and leaves the client open. Ordinary calls without
`client=` use the native implementation.

For [image generation](../api/providers-image.md) and frame analysis, pass
JSON-compatible options. Handle service failures with the provider error types
documented for that API. Keep the RoomKit frame and result types.

## Import reference

Each row lists an old public import and the replacement. Names in each column
correspond in order. Import directly from the module on the right. Migrate any
deep implementation imports through the same public names.

| Previous import | Direct import |
| --- | --- |
| `from roomkit import CerebrasAIProvider, CerebrasConfig` | `from roomkit_providers.llm.cerebras import Cerebras, CerebrasConfig` |
| `from roomkit import GeminiClassifier` | `from roomkit_providers.classifiers.gemini import GeminiClassifier` |
| `from roomkit import JevClassifier` | `from roomkit_providers.classifiers.jev import JevClassifier` |
| `from roomkit import LlamaCppClassifier` | `from roomkit_providers.classifiers.llamacpp import LlamaCppClassifier` |
| `from roomkit import OpenAIClassifier` | `from roomkit_providers.classifiers.openai import OpenAIClassifier` |
| `from roomkit import SystemOneClassifier` | `from roomkit_providers.classifiers.system_one import SystemOneClassifier` |
| `from roomkit.classifiers import GeminiClassifier` | `from roomkit_providers.classifiers.gemini import GeminiClassifier` |
| `from roomkit.classifiers import JevClassifier` | `from roomkit_providers.classifiers.jev import JevClassifier` |
| `from roomkit.classifiers import LlamaCppClassifier` | `from roomkit_providers.classifiers.llamacpp import LlamaCppClassifier` |
| `from roomkit.classifiers import OpenAIClassifier` | `from roomkit_providers.classifiers.openai import OpenAIClassifier` |
| `from roomkit.classifiers import SystemOneClassifier` | `from roomkit_providers.classifiers.system_one import SystemOneClassifier` |
| `from roomkit.providers.anthropic import AnthropicAIProvider, AnthropicConfig` | `from roomkit_providers.llm.anthropic import Anthropic, AnthropicConfig` |
| `from roomkit.providers.azure import AzureAIConfig, AzureAIProvider` | `from roomkit_providers.llm.azure import AzureAIConfig, AzureAI` |
| `from roomkit.providers.azure import AzureImageConfig, AzureImageProvider` | `from roomkit_providers.image.azure import AzureImageConfig, AzureImage` |
| `from roomkit.providers.buzz import BuzzConfig, BuzzProvider` | `from roomkit_providers.buzz.relay import BuzzConfig, Buzz` |
| `from roomkit.providers.cerebras import CerebrasAIProvider, CerebrasConfig` | `from roomkit_providers.llm.cerebras import Cerebras, CerebrasConfig` |
| `from roomkit.providers.deepseek import DeepSeekAIProvider, DeepSeekConfig` | `from roomkit_providers.llm.deepseek import DeepSeek, DeepSeekConfig` |
| `from roomkit.providers.discord import DiscordBotProvider, DiscordConfig` | `from roomkit_providers.discord.bot import DiscordBot, DiscordConfig` |
| `from roomkit.providers.elasticemail import ElasticEmailConfig, ElasticEmailProvider` | `from roomkit_providers.email.elasticemail import ElasticEmailConfig, ElasticEmail` |
| `from roomkit.providers.gemini import GeminiAIProvider, GeminiConfig` | `from roomkit_providers.llm.gemini import Gemini, GeminiConfig` |
| `from roomkit.providers.gemini import GeminiImageConfig, GeminiImageProvider` | `from roomkit_providers.image.gemini import GeminiImageConfig, GeminiImage` |
| `from roomkit.providers.gemini import GeminiVertexConfig, GeminiVertexProvider` | `from roomkit_providers.llm.vertex import GeminiVertexConfig, GeminiVertex` |
| `from roomkit.providers.http import HTTPProviderConfig, WebhookHTTPProvider` | `from roomkit_providers.http.webhook import HTTPProviderConfig, WebhookHTTP` |
| `from roomkit.providers.http import parse_http_webhook` | `from roomkit_providers.http.webhook import parse_http_webhook` |
| `from roomkit.providers.kimi import KimiAIProvider, KimiConfig` | `from roomkit_providers.llm.kimi import Kimi, KimiConfig` |
| `from roomkit.providers.litellm import LiteLLMAIProvider, LiteLLMConfig` | `from roomkit_providers.llm.litellm import LiteLLM, LiteLLMConfig` |
| `from roomkit.providers.llamacpp import LlamaCppAIProvider, LlamaCppConfig` | `from roomkit_providers.llm.llamacpp import LlamaCpp, LlamaCppConfig` |
| `from roomkit.providers.messenger import FacebookMessengerProvider, MessengerConfig` | `from roomkit_providers.messenger.facebook import FacebookMessenger, MessengerConfig` |
| `from roomkit.providers.messenger import parse_messenger_webhook` | `from roomkit_providers.messenger.facebook import parse_messenger_webhook` |
| `from roomkit.providers.meta import MetaAIProvider, MetaConfig` | `from roomkit_providers.llm.meta import Meta, MetaConfig` |
| `from roomkit.providers.meta import MetaImageConfig, MetaImageProvider` | `from roomkit_providers.image.meta import MetaImageConfig, MetaImage` |
| `from roomkit.providers.minimax import MiniMaxAIProvider, MiniMaxConfig` | `from roomkit_providers.llm.minimax import MiniMax, MiniMaxConfig` |
| `from roomkit.providers.mistral import MistralAIProvider, MistralConfig` | `from roomkit_providers.llm.mistral import Mistral, MistralConfig` |
| `from roomkit.providers.ollama import OllamaAIProvider, OllamaConfig` | `from roomkit_providers.llm.ollama import Ollama, OllamaConfig` |
| `from roomkit.providers.openai import OpenAIAIProvider, OpenAIConfig` | `from roomkit_providers.llm.openai import OpenAI, OpenAIConfig` |
| `from roomkit.providers.openai import OpenAIImageConfig, OpenAIImageProvider` | `from roomkit_providers.image.openai import OpenAIImageConfig, OpenAIImage` |
| `from roomkit.providers.openrouter import OpenRouterAIProvider, OpenRouterConfig` | `from roomkit_providers.llm.openrouter import OpenRouter, OpenRouterConfig` |
| `from roomkit.providers.openrouter import OpenRouterImageConfig, OpenRouterImageProvider` | `from roomkit_providers.image.openrouter import OpenRouterImageConfig, OpenRouterImage` |
| `from roomkit.providers.polargrid import PolarGridAIProvider, PolarGridConfig` | `from roomkit_providers.llm.polargrid import PolarGrid, PolarGridConfig` |
| `from roomkit.providers.qwen import QwenAIProvider, QwenConfig` | `from roomkit_providers.llm.qwen import Qwen, QwenConfig` |
| `from roomkit.providers.sendgrid import SendGridConfig, SendGridProvider` | `from roomkit_providers.email.sendgrid import SendGridConfig, SendGrid` |
| `from roomkit.providers.sinch import SinchConfig, SinchSMSProvider` | `from roomkit_providers.sms.sinch import SinchConfig, SinchSMS` |
| `from roomkit.providers.sinch import parse_sinch_webhook` | `from roomkit_providers.sms.sinch import parse_sinch_webhook` |
| `from roomkit.providers.sms import extract_sms_meta` | `from roomkit_providers.sms import extract_sms_meta` |
| `from roomkit.providers.teams import BotFrameworkTeamsProvider, TeamsConfig` | `from roomkit_providers.teams.botframework import BotFrameworkTeams, TeamsConfig` |
| `from roomkit.providers.teams import is_bot_added, parse_teams_activity` | `from roomkit_providers.teams.botframework import is_bot_added, parse_teams_activity` |
| `from roomkit.providers.teams import parse_teams_reactions, parse_teams_webhook` | `from roomkit_providers.teams.botframework import parse_teams_reactions, parse_teams_webhook` |
| `from roomkit.providers.telegram import TelegramBotAPI, TelegramBotProvider` | `from roomkit_providers.telegram.botapi import TelegramBotAPI, TelegramBot` |
| `from roomkit.providers.telegram import TelegramConfig, entity_text` | `from roomkit_providers.telegram.botapi import TelegramConfig, entity_text` |
| `from roomkit.providers.telegram import mentions_bot, parse_telegram_callback` | `from roomkit_providers.telegram.botapi import mentions_bot, parse_telegram_callback` |
| `from roomkit.providers.telegram import parse_telegram_message, parse_telegram_update` | `from roomkit_providers.telegram.botapi import parse_telegram_message, parse_telegram_update` |
| `from roomkit.providers.telegram import parse_telegram_webhook` | `from roomkit_providers.telegram.botapi import parse_telegram_webhook` |
| `from roomkit.providers.telegram import TelegramCallback, TelegramMessageParts` | `from roomkit_providers.telegram import TelegramCallback, TelegramMessageParts` |
| `from roomkit.providers.telegram import TelegramUpdate` | `from roomkit_providers.telegram import TelegramUpdate` |
| `from roomkit.providers.telnyx import TelnyxConfig, TelnyxSMSProvider` | `from roomkit_providers.sms.telnyx import TelnyxConfig, TelnyxSMS` |
| `from roomkit.providers.telnyx import parse_telnyx_webhook` | `from roomkit_providers.sms.telnyx import parse_telnyx_webhook` |
| `from roomkit.providers.telnyx import TelnyxRCSConfig, TelnyxRCSProvider` | `from roomkit_providers.rcs.telnyx import TelnyxRCSConfig, TelnyxRCS` |
| `from roomkit.providers.telnyx import parse_telnyx_rcs_webhook` | `from roomkit_providers.rcs.telnyx import parse_telnyx_rcs_webhook` |
| `from roomkit.providers.twilio import TwilioConfig, TwilioSMSProvider` | `from roomkit_providers.sms.twilio import TwilioConfig, TwilioSMS` |
| `from roomkit.providers.twilio import parse_twilio_webhook` | `from roomkit_providers.sms.twilio import parse_twilio_webhook` |
| `from roomkit.providers.twilio import TwilioRCSConfig, TwilioRCSProvider` | `from roomkit_providers.rcs.twilio import TwilioRCSConfig, TwilioRCS` |
| `from roomkit.providers.twilio import parse_twilio_rcs_webhook` | `from roomkit_providers.rcs.twilio import parse_twilio_rcs_webhook` |
| `from roomkit.providers.twilio import TwilioWhatsAppProvider, parse_twilio_whatsapp_webhook` | `from roomkit_providers.whatsapp.twilio import TwilioWhatsApp, parse_twilio_whatsapp_webhook` |
| `from roomkit.providers.vllm import VLLMConfig, create_vllm_provider` | `from roomkit_providers.llm.vllm import VLLMConfig, VLLM` |
| `from roomkit.providers.voicemeup import VoiceMeUpConfig, VoiceMeUpSMSProvider` | `from roomkit_providers.sms.voicemeup import VoiceMeUpConfig, VoiceMeUpSMS` |
| `from roomkit.providers.whatsapp import WhatsAppPersonalProvider` | `from roomkit_providers.whatsapp.personal import WhatsAppPersonalProvider` |
| `from roomkit.providers.xai import XAIAIProvider, XAIConfig` | `from roomkit_providers.llm.xai import XAI, XAIConfig` |
| `from roomkit.providers.xai import XAIImageConfig, XAIImageProvider` | `from roomkit_providers.image.xai import XAIImageConfig, XAIImage` |
| `from roomkit.sources import BuzzRelaySource, parse_buzz_event` | `from roomkit_providers.buzz.relay import BuzzRelay, parse_buzz_event` |
| `from roomkit.sources import DiscordGatewaySource, parse_discord_message` | `from roomkit_providers.discord.bot import DiscordGateway, parse_discord_message` |
| `from roomkit.sources import WhatsAppPersonalSourceProvider` | `from roomkit_providers.whatsapp.personal import WhatsAppPersonalSourceProvider` |
| `from roomkit.video import GeminiVisionConfig, GeminiVisionProvider` | `from roomkit_providers.vision.gemini import GeminiVisionConfig, GeminiVision` |
| `from roomkit.video import OpenAIVisionConfig, OpenAIVisionProvider` | `from roomkit_providers.vision.openai import OpenAIVisionConfig, OpenAIVision` |
| `from roomkit.video.vision import GeminiVisionConfig, GeminiVisionProvider` | `from roomkit_providers.vision.gemini import GeminiVisionConfig, GeminiVision` |
| `from roomkit.video.vision import OpenAIVisionConfig, OpenAIVisionProvider` | `from roomkit_providers.vision.openai import OpenAIVisionConfig, OpenAIVision` |

## Check an application

Run the test suite with the migration warnings treated as errors to find imports
on executed paths. Check startup, an inbound event, a reply, cancellations and
shutdown with the real application settings or a local test transport.

```bash
python -m pytest -W "error::FutureWarning"
```

A warning identifies the old name and the replacement import. Abstractions such
as `AIProvider`, `WhatsAppProvider` and `Classifier` remain in RoomKit. Keep
`MockHTTPProvider`, `MockWhatsAppProvider` and other test doubles there too.
