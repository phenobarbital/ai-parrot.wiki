# parrot.integrations.slack.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/integrations/slack/models.py)

Data models for Slack bot configuration.

## Alias `DevLoopIntegrationConfig`

Re-exported from [`parrot.integrations.devloop.models.DevLoopIntegrationConfig`](API-Reference-parrot.integrations.devloop.models).

## Alias `KnowledgeUploadConfig`

Re-exported from [`parrot.integrations.knowledge_upload.models.KnowledgeUploadConfig`](API-Reference-parrot.integrations.knowledge_upload.models).

## Class `SlackAgentConfig`

Configuration for a single agent exposed via Slack.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `chatbot_id` | `str` |  |  |
| `bot_token` | `Optional[str]` | `None` |  |
| `signing_secret` | `Optional[str]` | `None` |  |
| `kind` | `str` | `'slack'` |  |
| `welcome_message` | `Optional[str]` | `None` |  |
| `commands` | `Dict[str, str]` | `dict()` |  |
| `allowed_channel_ids` | `Optional[List[str]]` | `None` |  |
| `allowed_user_ids` | `Optional[List[str]]` | `None` |  |
| `knowledge_upload` | `KnowledgeUploadConfig` | `KnowledgeUploadConfig()` |  |
| `webhook_path` | `Optional[str]` | `None` |  |
| `app_token` | `Optional[str]` | `None` |  |
| `connection_mode` | `str` | `'webhook'` |  |
| `enable_assistant` | `bool` | `False` |  |
| `suggested_prompts` | `Optional[List[Dict[str, str]]]` | `None` |  |
| `max_concurrent_requests` | `int` | `10` |  |
| `jira_client_id` | `Optional[str]` | `None` |  |
| `jira_client_secret` | `Optional[str]` | `None` |  |
| `jira_redirect_uri` | `Optional[str]` | `None` |  |
| `devloop` | `Optional[DevLoopIntegrationConfig]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Unique identifier for this bot configuration. |
| `chatbot_id` | `str` |  | ID of the AI-Parrot chatbot to use. |
| `bot_token` | `Optional[str]` | `None` | Slack bot token (xoxb-...). Falls back to {NAME}_SLACK_BOT_TOKEN env var. |
| `signing_secret` | `Optional[str]` | `None` | Slack signing secret for request verification. Falls back to {NAME}_SLACK_SIGNING_SECRET env var. |
| `kind` | `str` | `'slack'` | Integration type, always "slack". |
| `welcome_message` | `Optional[str]` | `None` | Message sent when a user starts a conversation. |
| `commands` | `Dict[str, str]` | `field(default_factory=dict)` | Mapping of slash command names to descriptions. |
| `allowed_channel_ids` | `Optional[List[str]]` | `None` | If set, only respond in these channels. |
| `allowed_user_ids` | `Optional[List[str]]` | `None` |  |
| `knowledge_upload` | `KnowledgeUploadConfig` | `field(default_factory=KnowledgeUploadConfig)` |  |
| `webhook_path` | `Optional[str]` | `None` | Custom webhook path (default: /api/slack/{chatbot_id}/events). |
| `app_token` | `Optional[str]` | `None` | Slack app-level token (xapp-...) for Socket Mode. Falls back to {NAME}_SLACK_APP_TOKEN env var. |
| `connection_mode` | `str` | `'webhook'` | Connection method - "webhook" (HTTP) or "socket" (WebSocket). |
| `enable_assistant` | `bool` | `False` | Enable Slack Agents & AI Apps feature. |
| `suggested_prompts` | `Optional[List[Dict[str, str]]]` | `None` | Suggested prompts shown in assistant container. Each dict should have "title" and "message" keys. |
| `max_concurrent_requests` | `int` | `10` | Maximum concurrent agent requests (default: 10). |
| `jira_client_id` | `Optional[str]` | `None` |  |
| `jira_client_secret` | `Optional[str]` | `None` |  |
| `jira_redirect_uri` | `Optional[str]` | `None` |  |
| `devloop` | `Optional[DevLoopIntegrationConfig]` | `None` |  |

### Method `SlackAgentConfig.from_dict`

Create a SlackAgentConfig from a dictionary.

`from_dict(name: str, data: Dict[str, Any]) -> SlackAgentConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Unique identifier for this bot configuration. |
| `data` | `Dict[str, Any]` |  | Dictionary containing configuration values. |

Returns: `SlackAgentConfig` — SlackAgentConfig instance.
