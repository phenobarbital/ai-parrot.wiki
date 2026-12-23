# parrot.cli.principal

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/cli/principal.py)

Navigator principal for CLI surfaces (FEAT-774 M2): login file + GET /api/v1/connections/me.

## Attribute `CLI_CHANNELS`

## Class `CliPrincipalResolver`

Satisfies FEAT-773 ``PrincipalResolver`` for ``cli`` / ``agentd``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `LoginStore` |  |  |
| `client` | `ServerConnectionsClient` |  |  |

### Method `CliPrincipalResolver.resolve`

Resolve a CLI or agentd identity to its Navigator principal.

`resolve(channel: str, channel_user_id: str) -> Optional[Principal]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `channel_user_id` | `str` |  |  |

Returns: `Optional[Principal]`

### Method `CliPrincipalResolver.resolve_with_roles`

Return the principal and server-issued roles and scopes.

`resolve_with_roles(channel: str, channel_user_id: str) -> Optional[Tuple[Principal, frozenset[str]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `channel_user_id` | `str` |  |  |

Returns: `Optional[Tuple[Principal, frozenset[str]]]`

## Alias `LoginExpired`

Re-exported from [`parrot.cli.login.LoginExpired`](API-Reference-parrot.cli.login).

## Alias `LoginFileError`

Re-exported from [`parrot.cli.login.LoginFileError`](API-Reference-parrot.cli.login).

## Alias `LoginStore`

Re-exported from [`parrot.cli.login.LoginStore`](API-Reference-parrot.cli.login).

## Alias `NotLoggedIn`

Re-exported from [`parrot.auth.oauth2.remote_client.NotLoggedIn`](API-Reference-parrot.auth.oauth2.remote_client).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).

## Alias `ServerConnectionsClient`

Re-exported from [`parrot.auth.oauth2.remote_client.ServerConnectionsClient`](API-Reference-parrot.auth.oauth2.remote_client).

## Function `build_cli_permission_context`

Build a permission context using the server tenant rather than the principal.

`build_cli_permission_context(principal: Principal, *, roles: frozenset[str] = frozenset()) -> PermissionContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `Principal` |  |  |
| `roles` | `frozenset[str]` | `frozenset()` |  |

Returns: `PermissionContext`

## Alias `build_principal_context`

Re-exported from [`parrot.auth.permission.build_principal_context`](API-Reference-parrot.auth.permission).

## Attribute `logger`
