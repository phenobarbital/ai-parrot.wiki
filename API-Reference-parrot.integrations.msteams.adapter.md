# parrot.integrations.msteams.adapter

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/adapter.py)

## Class `Adapter`

Handler for Bot Configuration.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MSTeamsAgentConfig` |  |  |
| `logger` | `logging.Logger` |  |  |
| `conversation_state` | `ConversationState` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `config` | `MSTeamsAgentConfig` |  |
| `logger` | `logging.Logger` |  |

### Method `Adapter.on_error`

`on_error(context: TurnContext, error: Exception)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `TurnContext` |  |  |
| `error` | `Exception` |  |  |

## Alias `MSTeamsAgentConfig`

Re-exported from [`parrot.integrations.msteams.models.MSTeamsAgentConfig`](API-Reference-parrot.integrations.msteams.models).
