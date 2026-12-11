# parrot.integrations.whatsapp.wrapper

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/whatsapp/wrapper.py)

WhatsApp Agent Wrapper.

Connects WhatsApp messages to AI-Parrot agents via Meta's Cloud API.
Uses pywa library in custom server mode with aiohttp webhook handlers.

Supports:
- Direct messages (private chats)
- Group messages with @mentions
- Text, image, and document responses
- Per-user conversation memory
- 24-hour messaging window tracking

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `MediaDownloadRefused`

Re-exported from [`parrot.integrations.media_download.MediaDownloadRefused`](API-Reference-parrot.integrations.media_download).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `ParsedResponse`

Re-exported from [`parrot.integrations.parser.ParsedResponse`](API-Reference-parrot.integrations.parser).

## Alias `WhatsAppAgentConfig`

Re-exported from [`parrot.integrations.whatsapp.models.WhatsAppAgentConfig`](API-Reference-parrot.integrations.whatsapp.models).

## Class `WhatsAppAgentWrapper`

Wraps an AI-Parrot Agent for WhatsApp integration.

Features:
- Webhook-based message reception (GET verification + POST updates)
- Per-user conversation memory via WhatsAppUserSession
- WhatsApp-compatible markdown formatting
- Message splitting for long responses
- Image and document sending
- Phone number allowlist authorization
- 24-hour messaging window tracking

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `AbstractBot` |  |  |
| `config` | `WhatsAppAgentConfig` |  |  |
| `app` | `web.Application` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `sessions` | `Dict[str, WhatsAppUserSession]` |  |

### Method `WhatsAppAgentWrapper.clear_session`

Clear a user's conversation session.

`clear_session(phone_number: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `phone_number` | `str` |  |  |

## Alias `WhatsAppUserSession`

Re-exported from [`parrot.integrations.whatsapp.handler.WhatsAppUserSession`](API-Reference-parrot.integrations.whatsapp.handler).

## Alias `allowed_media_hosts`

Re-exported from [`parrot.integrations.media_download.allowed_media_hosts`](API-Reference-parrot.integrations.media_download).

## Alias `convert_markdown_to_whatsapp`

Re-exported from [`parrot.integrations.whatsapp.utils.convert_markdown_to_whatsapp`](API-Reference-parrot.integrations.whatsapp.utils).

## Alias `parse_response`

Re-exported from [`parrot.integrations.parser.parse_response`](API-Reference-parrot.integrations.parser).

## Alias `sanitize_phone_number`

Re-exported from [`parrot.integrations.whatsapp.utils.sanitize_phone_number`](API-Reference-parrot.integrations.whatsapp.utils).

## Alias `split_message`

Re-exported from [`parrot.integrations.whatsapp.utils.split_message`](API-Reference-parrot.integrations.whatsapp.utils).

## Alias `temp_download`

Re-exported from [`parrot.integrations.media_download.temp_download`](API-Reference-parrot.integrations.media_download).
