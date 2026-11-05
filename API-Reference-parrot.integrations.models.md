# parrot.integrations.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-integrations/src/parrot/integrations/models.py)

Shared configuration models for Bot Integrations.

## Alias `A2AAgentConfig`

Re-exported from [`parrot.integrations.a2a.models.A2AAgentConfig`](API-Reference-parrot.integrations.a2a.models).

## Class `IntegrationBotConfig`

Root configuration for all Bot Integrations.
Supersedes TelegramBotsConfig.

Loaded from {ENV_DIR}/integrations_bots.yaml.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agents` | `Dict[str, Union[TelegramAgentConfig, MSTeamsAgentConfig, WhatsAppAgentConfig, SlackAgentConfig, MSAgentSDKConfig, MSAgentIntegrationConfig, A2AAgentConfig]]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agents` | `Dict[str, Union[TelegramAgentConfig, MSTeamsAgentConfig, WhatsAppAgentConfig, SlackAgentConfig, MSAgentSDKConfig, MSAgentIntegrationConfig, A2AAgentConfig]]` | `field(default_factory=dict)` |  |

### Method `IntegrationBotConfig.from_dict`

Create config from dictionary (YAML parsed data).

`from_dict(data: Dict[str, Any]) -> IntegrationBotConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `IntegrationBotConfig`

### Method `IntegrationBotConfig.validate`

Validate configuration and return list of errors.

`validate() -> List[str]`

Returns: `List[str]`

## Alias `MSAgentIntegrationConfig`

Re-exported from [`parrot.integrations.msagentsdk.models.MSAgentIntegrationConfig`](API-Reference-parrot.integrations.msagentsdk.models).

## Alias `MSAgentSDKConfig`

Re-exported from [`parrot.integrations.msagentsdk.models.MSAgentSDKConfig`](API-Reference-parrot.integrations.msagentsdk.models).

## Alias `MSTeamsAgentConfig`

Re-exported from [`parrot.integrations.msteams.models.MSTeamsAgentConfig`](API-Reference-parrot.integrations.msteams.models).

## Alias `SlackAgentConfig`

Re-exported from [`parrot.integrations.slack.models.SlackAgentConfig`](API-Reference-parrot.integrations.slack.models).

## Alias `TelegramAgentConfig`

Re-exported from [`parrot.integrations.telegram.models.TelegramAgentConfig`](API-Reference-parrot.integrations.telegram.models).

## Alias `WhatsAppAgentConfig`

Re-exported from [`parrot.integrations.whatsapp.models.WhatsAppAgentConfig`](API-Reference-parrot.integrations.whatsapp.models).
