# parrot.integrations.manager

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/manager.py)

Integration Bot Manager.

Manages lifecycle of bots (Telegram, MS Teams, WhatsApp) exposing AI-Parrot agents.
Loads configuration from {ENV_DIR}/integrations_bots.yaml (or telegram_bots.yaml fallback).

## Alias `A2AAgentConfig`

Re-exported from [`parrot.integrations.models.A2AAgentConfig`](API-Reference-parrot.integrations.models).

## Alias `AGENTS_DIR`

Re-exported from [`parrot.conf.AGENTS_DIR`](API-Reference-parrot.conf).

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `AuditLedger`

Re-exported from [`parrot.security.audit_ledger.AuditLedger`](API-Reference-parrot.security.audit_ledger).

## Alias `BotManager`

Re-exported from [`parrot.manager.BotManager`](API-Reference-parrot.manager).

## Alias `ChannelNotifierRegistry`

Re-exported from [`parrot.auth.oauth2.events.ChannelNotifierRegistry`](API-Reference-parrot.auth.oauth2.events).

## Alias `ConnectionEventPublisher`

Re-exported from [`parrot.auth.oauth2.events.ConnectionEventPublisher`](API-Reference-parrot.auth.oauth2.events).

## Attribute `ENV_DIR`

## Alias `HumanInteractionManager`

Re-exported from [`parrot.human.HumanInteractionManager`](API-Reference-parrot.human).

## Alias `IntegrationBotConfig`

Re-exported from [`parrot.integrations.models.IntegrationBotConfig`](API-Reference-parrot.integrations.models).

## Class `IntegrationBotManager`

Manages bot integrations for exposed agents.

Supports:
- Telegram
- MS Teams
- WhatsApp
- MS Agent SDK

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot_manager` | `'BotManager'` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `telegram_bots` | `Dict[str, Tuple[Bot, Dispatcher, 'TelegramAgentWrapper']]` |  |
| `msteams_bots` | `Dict[str, 'MSTeamsAgentWrapper']` |  |
| `whatsapp_bots` | `Dict[str, 'WhatsAppAgentWrapper']` |  |
| `slack_bots` | `Dict[str, 'SlackAgentWrapper']` |  |
| `msagentsdk_bots` | `Dict[str, 'MSAgentSDKWrapper']` |  |
| `a2a_bots` | `Dict[str, Any]` |  |
| `msagent_bots` | `Dict[str, Any]` |  |
| `matrix_crew` | `Optional[object]` |  |
| `human_manager` | `Optional[HumanInteractionManager]` |  |

### Method `IntegrationBotManager.load_config`

Load configuration.

`load_config() -> Optional[IntegrationBotConfig]`

Returns: `Optional[IntegrationBotConfig]`

### Method `IntegrationBotManager.startup`

Start all configured bots.

`startup(extra_config: Optional[dict] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `extra_config` | `Optional[dict]` | `None` | Optional dict with additional integration keys. Supports ``"matrix_crew"`` → path to YAML config file for ``MatrixCrewTransport`` (FEAT-044). |

### Method `IntegrationBotManager.shutdown`

Shutdown bots.

`shutdown() -> None`

## Alias `MSAgentIntegrationConfig`

Re-exported from [`parrot.integrations.models.MSAgentIntegrationConfig`](API-Reference-parrot.integrations.models).

## Alias `MSAgentSDKConfig`

Re-exported from [`parrot.integrations.models.MSAgentSDKConfig`](API-Reference-parrot.integrations.models).

## Alias `MSAgentSDKWrapper`

Re-exported from [`parrot.integrations.msagentsdk.wrapper.MSAgentSDKWrapper`](API-Reference-parrot.integrations.msagentsdk.wrapper).

## Alias `MSTeamsAgentConfig`

Re-exported from [`parrot.integrations.models.MSTeamsAgentConfig`](API-Reference-parrot.integrations.models).

## Alias `MSTeamsAgentWrapper`

Re-exported from [`parrot.integrations.msteams.wrapper.MSTeamsAgentWrapper`](API-Reference-parrot.integrations.msteams.wrapper).

## Alias `REDIS_URL`

Re-exported from [`parrot.conf.REDIS_URL`](API-Reference-parrot.conf).

## Alias `SlackAgentConfig`

Re-exported from [`parrot.integrations.models.SlackAgentConfig`](API-Reference-parrot.integrations.models).

## Alias `SlackAgentWrapper`

Re-exported from [`parrot.integrations.slack.wrapper.SlackAgentWrapper`](API-Reference-parrot.integrations.slack.wrapper).

## Alias `TelegramAgentConfig`

Re-exported from [`parrot.integrations.models.TelegramAgentConfig`](API-Reference-parrot.integrations.models).

## Alias `TelegramAgentWrapper`

Re-exported from [`parrot.integrations.telegram.wrapper.TelegramAgentWrapper`](API-Reference-parrot.integrations.telegram.wrapper).

## Alias `WhatsAppAgentConfig`

Re-exported from [`parrot.integrations.models.WhatsAppAgentConfig`](API-Reference-parrot.integrations.models).

## Alias `WhatsAppAgentWrapper`

Re-exported from [`parrot.integrations.whatsapp.wrapper.WhatsAppAgentWrapper`](API-Reference-parrot.integrations.whatsapp.wrapper).

## Function `attach_telegram_wrapper`

Bind a Telegram wrapper to the app's shared connection publisher and notifier (idempotent).

Creates the publisher/notifier on first use, attaches the bot for deliveries, and re-registers the wrapper's
session hook and staged-login coordinator, which the wrapper could not do while the notifier did not exist yet.
Both Telegram startup paths (``IntegrationBotManager`` and ``TelegramBotManager``) call this.

`attach_telegram_wrapper(app: Any, wrapper: Any, bot: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |
| `wrapper` | `Any` |  |  |
| `bot` | `Any` |  |  |

## Function `handle_a2a_directory`

GET /a2a/directory — returns JSON array of all registered AgentCards.

Lists only agents declared with ``kind: a2a`` (including the automatic
A2A companion surface of ``kind: msagent`` bots); other integration
kinds (telegram/slack/etc.) never register into
``app["a2a_discovery_registry"]``.

`handle_a2a_directory(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Alias `set_default_human_manager`

Re-exported from [`parrot.human.set_default_human_manager`](API-Reference-parrot.human).

## Alias `set_principal_resolver`

Re-exported from [`parrot.auth.principal.set_principal_resolver`](API-Reference-parrot.auth.principal).

## Alias `setup_connection_fanout`

Re-exported from [`parrot.auth.oauth2.events.setup_connection_fanout`](API-Reference-parrot.auth.oauth2.events).
