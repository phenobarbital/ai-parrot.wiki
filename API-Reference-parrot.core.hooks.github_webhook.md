# parrot.core.hooks.github_webhook

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/core/hooks/github_webhook.py)

GitHub webhook hook — receives and parses GitHub pull_request events.

## Class `GitHubWebhookHook`

Receives GitHub webhook POST requests via an aiohttp route.

Validates HMAC-SHA256 signatures when a secret token is configured.
Parses ``pull_request`` events (opened, reopened, synchronize) and
emits :class:`HookEvent` instances tagged ``github.pr_<action>``.

Other event types (issues, push, …) and other ``pull_request`` actions
(closed, edited, labeled, …) are ignored with a 200 response so GitHub
does not back off the webhook delivery.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `GitHubWebhookConfig` |  |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `url` | `str` |  |

### Method `GitHubWebhookHook.start`

`start() -> None`

### Method `GitHubWebhookHook.stop`

`stop() -> None`

### Method `GitHubWebhookHook.setup_routes`

`setup_routes(app: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |
