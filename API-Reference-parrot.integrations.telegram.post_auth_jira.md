# parrot.integrations.telegram.post_auth_jira

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/telegram/post_auth_jira.py)

Jira preset for the generic Telegram connection post-auth provider.

## Alias `ConnectionPostAuthProvider`

Re-exported from [`parrot.integrations.telegram.post_auth_connection.ConnectionPostAuthProvider`](API-Reference-parrot.integrations.telegram.post_auth_connection).

## Alias `IntegrationsService`

Re-exported from [`parrot.auth.oauth2.service.IntegrationsService`](API-Reference-parrot.auth.oauth2.service).

## Class `JiraPostAuthProvider`

Jira preset of :class:`ConnectionPostAuthProvider` (YAML ``provider: jira``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `'IntegrationsService'` |  |  |
| `app` | `Mapping[str, Any]` |  |  |
| `session_hook` | `Optional['SessionHook']` | `None` |  |

## Alias `SessionHook`

Re-exported from [`parrot.integrations.telegram.connection_notifier.SessionHook`](API-Reference-parrot.integrations.telegram.connection_notifier).
