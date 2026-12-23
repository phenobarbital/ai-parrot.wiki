# parrot.integrations.msteams.commands.auth_commands

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-integrations/src/parrot/integrations/msteams/commands/auth_commands.py)

/login, /logout and /whoami for the MS Teams lane.

## Alias `MSTeamsAuthStrategy`

Re-exported from [`parrot.integrations.msteams.auth.MSTeamsAuthStrategy`](API-Reference-parrot.integrations.msteams.auth).

## Alias `MSTeamsCommandRouter`

Re-exported from [`parrot.integrations.msteams.commands.MSTeamsCommandRouter`](API-Reference-parrot.integrations.msteams.commands).

## Alias `REASON_BACKEND_NOT_LOADED`

Re-exported from [`parrot.auth.token_exchange.REASON_BACKEND_NOT_LOADED`](API-Reference-parrot.auth.token_exchange).

## Alias `REASON_USER_NOT_FOUND`

Re-exported from [`parrot.auth.token_exchange.REASON_USER_NOT_FOUND`](API-Reference-parrot.auth.token_exchange).

## Attribute `logger`

## Function `register_auth_commands`

Register /login, /logout and /whoami on the router.

`register_auth_commands(router: 'MSTeamsCommandRouter', strategy: 'MSTeamsAuthStrategy') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `'MSTeamsCommandRouter'` |  | Router that dispatches the MS Teams slash commands. |
| `strategy` | `'MSTeamsAuthStrategy'` |  | Strategy that manages Navigator authentication sessions. |
