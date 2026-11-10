# parrot.integrations.whatsapp.bridge_wrapper

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-integrations/src/parrot/integrations/whatsapp/bridge_wrapper.py)

WhatsApp Bridge Agent Wrapper.

Connects AI-Parrot agents to WhatsApp via the Go whatsmeow bridge.
The bridge POSTs incoming messages to a webhook; this wrapper processes
them through the agent and replies via the bridge's /send endpoint.

Architecture::

    WhatsApp ─► Go Bridge ─(HTTP POST)─► WhatsAppBridgeWrapper
                                               │
                                          agent.ask()
                                               │
    WhatsApp ◄─ Go Bridge ◄─(POST /send)──────┘

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `ParsedResponse`

Re-exported from [`parrot.integrations.parser.ParsedResponse`](API-Reference-parrot.integrations.parser).

## Alias `WhatsAppBridgeConfig`

Re-exported from [`parrot.integrations.whatsapp.bridge_config.WhatsAppBridgeConfig`](API-Reference-parrot.integrations.whatsapp.bridge_config).

## Class `WhatsAppBridgeWrapper`

Wraps an AI-Parrot Agent for WhatsApp Bridge integration.

Features:
- Webhook endpoint receives messages from the Go bridge
- Per-phone conversation memory (like Telegram per-chat)
- Calls agent.ask() directly — no Redis intermediary
- Replies via bridge's HTTP /send endpoint
- Phone allowlist, /clear and /help commands

Usage::

    wrapper = WhatsAppBridgeWrapper(
        agent=my_agent,
        config=WhatsAppBridgeConfig(
            name="helper",
            chatbot_id="HelperAgent",
            bridge_url="http://localhost:8765",
        ),
        app=aiohttp_app,
    )

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `AbstractBot` |  |  |
| `config` | `WhatsAppBridgeConfig` |  |  |
| `app` | `web.Application` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `sessions` | `Dict[str, WhatsAppUserSession]` |  |

### Method `WhatsAppBridgeWrapper.clear_session`

Clear a user's conversation session.

`clear_session(phone_number: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `phone_number` | `str` |  |  |

## Alias `WhatsAppUserSession`

Re-exported from [`parrot.integrations.whatsapp.handler.WhatsAppUserSession`](API-Reference-parrot.integrations.whatsapp.handler).

## Alias `convert_markdown_to_whatsapp`

Re-exported from [`parrot.integrations.whatsapp.utils.convert_markdown_to_whatsapp`](API-Reference-parrot.integrations.whatsapp.utils).

## Alias `normalize_phone_number`

Re-exported from [`parrot.integrations.whatsapp.bridge_config.normalize_phone_number`](API-Reference-parrot.integrations.whatsapp.bridge_config).

## Alias `parse_response`

Re-exported from [`parrot.integrations.parser.parse_response`](API-Reference-parrot.integrations.parser).

## Alias `split_message`

Re-exported from [`parrot.integrations.whatsapp.utils.split_message`](API-Reference-parrot.integrations.whatsapp.utils).
