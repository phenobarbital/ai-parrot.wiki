# parrot.integrations.msteams.commands.connect_commands

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/msteams/commands/connect_commands.py)

Generic Teams connection commands (FEAT-775 M3): one guarded connector for commands and automatic offers.

## Attribute `AUTH_DISABLED`

## Attribute `LOGIN_FIRST`

## Alias `MSTEAMS_CHANNEL`

Re-exported from [`parrot.integrations.msteams.connections.MSTEAMS_CHANNEL`](API-Reference-parrot.integrations.msteams.connections).

## Alias `MSTeamsCommandRouter`

Re-exported from [`parrot.integrations.msteams.commands.MSTeamsCommandRouter`](API-Reference-parrot.integrations.msteams.commands).

## Alias `MSTeamsPrincipalSource`

Re-exported from [`parrot.integrations.msteams.connections.MSTeamsPrincipalSource`](API-Reference-parrot.integrations.msteams.connections).

## Alias `OAuth2ProviderRegistry`

Re-exported from [`parrot.auth.oauth2.registry.OAuth2ProviderRegistry`](API-Reference-parrot.auth.oauth2.registry).

## Attribute `PERSONAL_ONLY`

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).

## Alias `TeamsConnectState`

Re-exported from [`parrot.integrations.msteams.connections.TeamsConnectState`](API-Reference-parrot.integrations.msteams.connections).

## Class `TeamsConnector`

Principal and service calls plus cards, shared by commands and automatic needs-auth offers.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal_source` | `MSTeamsPrincipalSource` |  |  |
| `service_factory` | `Callable[[], Any]` |  |  |
| `provider_ids` | `Callable[[], List[str]]` |  |  |
| `bot_app_id` | `str` |  |  |
| `auth_enabled` | `bool` |  |  |

### Method `TeamsConnector.require_guard`

Return a personal turn's trusted principal/context, otherwise reply once.

`require_guard(turn_context: TurnContext) -> Optional[TeamsGuard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  |  |

Returns: `Optional[TeamsGuard]`

### Method `TeamsConnector.require_personal_principal`

Return only the principal after applying the shared guard.

`require_personal_principal(turn_context: TurnContext) -> Optional[Principal]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  |  |

Returns: `Optional[Principal]`

### Method `TeamsConnector.connect`

Apply the guard and start or report a provider connection.

`connect(turn_context: TurnContext, provider_id: str, *, scopes: Optional[List[str]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  |  |
| `provider_id` | `str` |  |  |
| `scopes` | `Optional[List[str]]` | `None` |  |

### Method `TeamsConnector.connect_guarded`

Report a sufficient grant or mint a Teams-state connect card.

`connect_guarded(turn_context: TurnContext, guard: TeamsGuard, provider_id: str, *, scopes: Optional[List[str]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  |  |
| `guard` | `TeamsGuard` |  |  |
| `provider_id` | `str` |  |  |
| `scopes` | `Optional[List[str]]` | `None` |  |

### Method `TeamsConnector.disconnect`

Disconnect a provider using the Teams channel identity.

`disconnect(turn_context: TurnContext, provider_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  |  |
| `provider_id` | `str` |  |  |

### Method `TeamsConnector.status`

Send a status card for one provider or every permitted provider.

`status(turn_context: TurnContext, provider_id: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  |  |
| `provider_id` | `Optional[str]` | `None` |  |

### Method `TeamsConnector.pick_provider`

Send the picker card for configured provider ids after the shared guard.

`pick_provider(turn_context: TurnContext) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_context` | `TurnContext` |  |  |

## Class `TeamsGuard`

A turn that passed the personal and live-principal guard.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `Principal` |  |  |
| `context` | `PermissionContext` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `Principal` |  |  |
| `context` | `PermissionContext` |  |  |

## Alias `build_msteams_permission_context`

Re-exported from [`parrot.integrations.msteams.connections.build_msteams_permission_context`](API-Reference-parrot.integrations.msteams.connections).

## Alias `connect_card`

Re-exported from [`parrot.integrations.msteams.connections.connect_card`](API-Reference-parrot.integrations.msteams.connections).

## Alias `connections_status_card`

Re-exported from [`parrot.integrations.msteams.connections.connections_status_card`](API-Reference-parrot.integrations.msteams.connections).

## Attribute `logger`

## Alias `provider_picker_card`

Re-exported from [`parrot.integrations.msteams.connections.provider_picker_card`](API-Reference-parrot.integrations.msteams.connections).

## Function `register_connection_commands`

Register generic Teams connection commands and legacy Jira aliases.

`register_connection_commands(router: 'MSTeamsCommandRouter', *, connector: TeamsConnector) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `'MSTeamsCommandRouter'` |  |  |
| `connector` | `TeamsConnector` |  |  |

## Alias `send_adaptive_card`

Re-exported from [`parrot.integrations.msteams.connections.send_adaptive_card`](API-Reference-parrot.integrations.msteams.connections).
