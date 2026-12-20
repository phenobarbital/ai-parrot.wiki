# parrot.core.hooks.postgres

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/core/hooks/postgres.py)

PostgreSQL LISTEN/NOTIFY hook.

## Class `PostgresListenHook`

Listens to a PostgreSQL channel via LISTEN/NOTIFY and emits HookEvents.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `PostgresHookConfig` |  |  |
| `**kwargs` |  | `{}` |  |

### Method `PostgresListenHook.start`

`start() -> None`

### Method `PostgresListenHook.stop`

`stop() -> None`
