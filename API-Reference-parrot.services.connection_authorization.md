# parrot.services.connection_authorization

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/services/connection_authorization.py)

navigator-auth PDP adapter for request-independent connection operations (FEAT-777 M2, AC-14).

Implements :class:`parrot.auth.oauth2.authorization.ConnectionAuthorizer` for channels without an HTTP
request (Slack). Uses ``PDP._get_tenant_evaluator`` (private navigator-auth 0.28.9 API) exactly as
``PDP.is_allowed`` selects evaluators.

## Alias `ConnectionAuthorizer`

Re-exported from [`parrot.auth.oauth2.authorization.ConnectionAuthorizer`](API-Reference-parrot.auth.oauth2.authorization).

## Class `NavigatorConnectionAuthorizer`

Evaluate ``integration:*`` actions for a principal through the configured PDP.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Mapping[str, Any]` |  |  |

### Method `NavigatorConnectionAuthorizer.authorize`

Return ``True`` only for an explicit ALLOW; every other outcome denies.

`authorize(principal: Principal, action: str, provider_id: Optional[str], scopes: List[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `Principal` |  |  |
| `action` | `str` |  |  |
| `provider_id` | `Optional[str]` |  |  |
| `scopes` | `List[str]` |  |  |

Returns: `bool`

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).

## Alias `UserSession`

Re-exported from [`parrot.auth.permission.UserSession`](API-Reference-parrot.auth.permission).

## Alias `resolve_principal`

Re-exported from [`parrot.auth.principal.resolve_principal`](API-Reference-parrot.auth.principal).

## Alias `to_eval_context`

Re-exported from [`parrot.auth.permission.to_eval_context`](API-Reference-parrot.auth.permission).
