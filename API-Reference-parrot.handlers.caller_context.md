# parrot.handlers.caller_context

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/caller_context.py)

Bind the authenticated HTTP user to the data-catalog gates for the length of one request.

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `RequestScope`

Re-exported from [`parrot.handlers.scope.RequestScope`](API-Reference-parrot.handlers.scope).

## Alias `UserSession`

Re-exported from [`parrot.auth.permission.UserSession`](API-Reference-parrot.auth.permission).

## Alias `get_scope_resolver`

Re-exported from [`parrot.handlers.scope.get_scope_resolver`](API-Reference-parrot.handlers.scope).

## Attribute `logger`

## Function `permission_context_for`

Build a ``PermissionContext`` from server-resolved request and session claims only.

`permission_context_for(request: web.Request, scope: RequestScope) -> PermissionContext | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |
| `scope` | `RequestScope` |  |  |

Returns: `PermissionContext | None`

## Alias `request_caller`

Re-exported from [`parrot.datacatalog.caller.request_caller`](API-Reference-parrot.datacatalog.caller).

## Function `with_request_caller`

Run a handler method as the authenticated user, as far as data-catalog access is concerned.

The identity is always the authenticated one, never a ``user_id`` sent in the request.
A request whose identity cannot be resolved runs as anonymous.

`with_request_caller(method: Callable[..., Awaitable[Any]]) -> Callable[..., Awaitable[Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `Callable[..., Awaitable[Any]]` |  |  |

Returns: `Callable[..., Awaitable[Any]]`
