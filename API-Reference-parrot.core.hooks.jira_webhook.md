# parrot.core.hooks.jira_webhook

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/core/hooks/jira_webhook.py)

Jira webhook hook — receives and parses Jira issue events.

## Class `JiraWebhookHook`

Receives Jira webhook POST requests via an aiohttp route.

Validates HMAC signatures when a secret token is configured.
Parses issue events (created, updated, closed, deleted) and
emits HookEvents.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `JiraWebhookConfig` |  |  |
| `**kwargs` |  | `{}` |  |

### Method `JiraWebhookHook.start`

`start() -> None`

### Method `JiraWebhookHook.stop`

`stop() -> None`

### Method `JiraWebhookHook.setup_routes`

`setup_routes(app: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |
