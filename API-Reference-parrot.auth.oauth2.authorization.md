# parrot.auth.oauth2.authorization

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/auth/oauth2/authorization.py)

Request-independent authorization for connection operations (FEAT-777 M2).

Core declares the contract; the server injects a navigator-auth PDP adapter.

## Class `ConnectionAuthorizer`

Decide whether a principal may perform a connection action without HTTP.

### Method `ConnectionAuthorizer.authorize`

Return ``True`` only for an explicit allow decision.

`authorize(principal: Principal, action: str, provider_id: Optional[str], scopes: List[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `Principal` |  | Resolved platform principal. |
| `action` | `str` |  | Integration action being authorized. |
| `provider_id` | `Optional[str]` |  | Provider id, or ``None`` for collection operations. |
| `scopes` | `List[str]` |  | Effective requested scopes. |

Returns: `bool`

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).
