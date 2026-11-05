# parrot.integrations.telegram.post_auth_jira

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/telegram/post_auth_jira.py)

Jira preset for the generic Telegram connection post-auth provider.

## Alias `ConnectionPostAuthProvider`

Re-exported from [`parrot.integrations.telegram.post_auth_connection.ConnectionPostAuthProvider`](ref:parrot.integrations.telegram.post_auth_connection).

## Alias `IntegrationsService`

Re-exported from [`parrot.auth.oauth2.service.IntegrationsService`](ref:parrot.auth.oauth2.service).

## Class `JiraPostAuthProvider`

Jira preset of :class:`ConnectionPostAuthProvider` (YAML ``provider: jira``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `'IntegrationsService'` |  |  |
| `app` | `Mapping[str, Any]` |  |  |
| `session_hook` | `Optional['SessionHook']` | `None` |  |

## Alias `SessionHook`

Re-exported from [`parrot.integrations.telegram.connection_notifier.SessionHook`](ref:parrot.integrations.telegram.connection_notifier).
