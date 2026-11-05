# parrot.integrations.telegram.jira_commands

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/telegram/jira_commands.py)

Telegram Jira aliases for the generic connection commands.

## Alias `ConnectionCommandService`

Re-exported from [`parrot.integrations.core.auth.connections.ConnectionCommandService`](ref:parrot.integrations.core.auth.connections).

## Alias `ContextSource`

Re-exported from [`parrot.integrations.telegram.connection_commands.ContextSource`](ref:parrot.integrations.telegram.connection_commands).

## Alias `ExtraStateFactory`

Re-exported from [`parrot.integrations.telegram.connection_commands.ExtraStateFactory`](ref:parrot.integrations.telegram.connection_commands).

## Alias `PrincipalSource`

Re-exported from [`parrot.integrations.telegram.connection_commands.PrincipalSource`](ref:parrot.integrations.telegram.connection_commands).

## Function `register_jira_commands`

Register Jira-specific aliases of the generic connection handlers.

`register_jira_commands(router: Router, *, commands: 'ConnectionCommandService', principal_source: 'PrincipalSource', context_source: 'ContextSource', extra_state_factory: 'ExtraStateFactory', on_disconnected: Optional[Callable[[int, str], None]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `Router` |  |  |
| `commands` | `'ConnectionCommandService'` |  |  |
| `principal_source` | `'PrincipalSource'` |  |  |
| `context_source` | `'ContextSource'` |  |  |
| `extra_state_factory` | `'ExtraStateFactory'` |  |  |
| `on_disconnected` | `Optional[Callable[[int, str], None]]` | `None` |  |
