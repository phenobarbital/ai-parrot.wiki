# parrot.integrations.core.auth.connections

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-integrations/src/parrot/integrations/core/auth/connections.py)

Channel-neutral connection commands over IntegrationsService (FEAT-776 M5).

## Class `ConnectOutcome`

Result of a connect/disconnect command (never sent by this module).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `OutcomeKind` |  |  |
| `provider_id` | `str` |  |  |
| `display_name` | `str` | `''` |  |
| `auth_url` | `Optional[str]` | `None` |  |
| `account_display_name` | `str` | `''` |  |
| `message` | `str` | `''` |  |

## Class `ConnectableProvider`

A provider a channel user may connect.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider_id` | `str` |  |  |
| `display_name` | `str` |  |  |
| `icon` | `Optional[str]` | `None` |  |

## Class `ConnectionCommandService`

Filter providers, choose server-owned scopes, and map service results to outcomes.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `'IntegrationsService'` |  |  |
| `app` | `Mapping[str, Any]` |  |  |
| `channel` | `str` |  |  |
| `allowlist` | `Optional[Sequence[str]]` | `None` |  |
| `registry` | `Optional[OAuth2ProviderRegistry]` | `None` |  |

### Method `ConnectionCommandService.connectable_providers`

Return connectable registered providers sorted by provider identifier.

`connectable_providers() -> List[ConnectableProvider]`

Returns: `List[ConnectableProvider]`

### Method `ConnectionCommandService.resolve_provider`

Resolve an alias or case-insensitive connectable provider identifier.

`resolve_provider(name: str) -> Optional[ConnectableProvider]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `Optional[ConnectableProvider]`

### Method `ConnectionCommandService.connect`

Start a connection, or return the mapped command outcome.

`connect(principal: Optional[Principal], provider_id: str, *, extra_state: Dict[str, Any], permission_context: PermissionContext, scopes: Optional[List[str]] = None) -> ConnectOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `Optional[Principal]` |  |  |
| `provider_id` | `str` |  |  |
| `extra_state` | `Dict[str, Any]` |  |  |
| `permission_context` | `PermissionContext` |  |  |
| `scopes` | `Optional[List[str]]` | `None` |  |

Returns: `ConnectOutcome`

### Method `ConnectionCommandService.disconnect`

Disconnect a provider and map service errors to command outcomes.

`disconnect(principal: Optional[Principal], provider_id: str, *, permission_context: PermissionContext) -> ConnectOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `Optional[Principal]` |  |  |
| `provider_id` | `str` |  |  |
| `permission_context` | `PermissionContext` |  |  |

Returns: `ConnectOutcome`

### Method `ConnectionCommandService.statuses`

Return statuses for connectable providers.

`statuses(principal: Optional[Principal], *, permission_context: PermissionContext) -> List[ConnectionStatusLine]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `Optional[Principal]` |  |  |
| `permission_context` | `PermissionContext` |  |  |

Returns: `List[ConnectionStatusLine]`

Raises:

- `PermissionError` — the principal may not list connections (fail closed; callers must say so, not
present the denial as an empty list).

## Class `ConnectionStatusLine`

One provider's connection status for a principal.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider_id` | `str` |  |  |
| `display_name` | `str` |  |  |
| `status` | `Literal['connected', 'disconnected', 'needs_reconnect']` |  |  |
| `account_display_name` | `str` | `''` |  |

## Attribute `OutcomeKind`
