# parrot.datacatalog.caller

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/datacatalog/caller.py)

Request-local catalog caller and fail-closed clearance.

## Class `CallerScope`

Membership set and a narrowing active tenant.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str \| None` |  |  |
| `tenants` | `frozenset[str]` |  |  |
| `active_tenant` | `str \| None` | `None` |  |
| `groups` | `frozenset[str]` | `frozenset()` |  |
| `roles` | `frozenset[str]` | `frozenset()` |  |
| `is_superuser` | `bool` | `False` |  |
| `permission_context` | `PermissionContext \| None` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str \| None` |  |  |
| `tenants` | `frozenset[str]` |  |  |
| `active_tenant` | `str \| None` | `None` |  |
| `groups` | `frozenset[str]` | `frozenset()` |  |
| `roles` | `frozenset[str]` | `frozenset()` |  |
| `is_superuser` | `bool` | `False` |  |
| `permission_context` | `PermissionContext \| None` | `field(default=None, compare=False, hash=False)` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `anonymous` | `bool` | Whether the scope has no authenticated user. |

### Method `CallerScope.effective_tenants`

Return membership narrowed by the grant or request active tenant.

`effective_tenants(grant_tenant: str | None = None) -> frozenset[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `grant_tenant` | `str \| None` | `None` |  |

Returns: `frozenset[str]`

### Method `CallerScope.from_permission_context`

Build from session programs, roles and groups; absent session is anonymous.

`from_permission_context(pctx: PermissionContext | None) -> CallerScope`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pctx` | `PermissionContext \| None` |  |  |

Returns: `CallerScope`

### Method `CallerScope.from_request_scope`

Adapt the FEAT-989 scope without importing the server at runtime.

`from_request_scope(scope: RequestScope, pctx: PermissionContext | None = None) -> CallerScope`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `RequestScope` |  |  |
| `pctx` | `PermissionContext \| None` | `None` |  |

Returns: `CallerScope`

### Method `CallerScope.anonymous_caller`

Use only configured tenant membership for an anonymous caller.

`anonymous_caller(tenants: Iterable[str] = ()) -> CallerScope`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenants` | `Iterable[str]` | `()` |  |

Returns: `CallerScope`

## Class `ClearanceResolver`

Resolve the maximum confidentiality visible to a caller.

### Method `ClearanceResolver.clearance`

Return the caller's highest allowed confidentiality level.

`clearance(caller: CallerScope) -> Confidentiality`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `caller` | `CallerScope` |  |  |

Returns: `Confidentiality`

## Alias `Confidentiality`

Re-exported from [`parrot.datacatalog.models.Confidentiality`](API-Reference-parrot.datacatalog.models).

## Class `PbacClearanceResolver`

Use the shared evaluator, returning PUBLIC on every failure.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `evaluator` | `Any` |  |  |

### Method `PbacClearanceResolver.clearance`

Check datasource catalog resources from highest clearance down.

`clearance(caller: CallerScope) -> Confidentiality`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `caller` | `CallerScope` |  |  |

Returns: `Confidentiality`

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `RequestScope`

Re-exported from [`parrot.handlers.scope.RequestScope`](API-Reference-parrot.handlers.scope).

## Attribute `UNVERIFIED_IDENTITY`

## Function `bind_caller`

Replace caller state on every tool call, including anonymous calls.

`bind_caller(pctx: PermissionContext | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pctx` | `PermissionContext \| None` |  |  |

## Function `current_caller`

Resolve bound caller, request or permission ContextVar, then configured anonymous scope.

A caller bound or derived without any permission context is a missing caller: it takes the
tenants the toolkit configuration declares.

`current_caller(anonymous_tenants: Iterable[str] = ()) -> CallerScope`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `anonymous_tenants` | `Iterable[str]` | `()` |  |

Returns: `CallerScope`

## Function `request_caller`

Scope the catalog caller to one request; nothing bound inside survives it.

``None`` keeps an enclosing request identity and only discards a previously bound caller.

`request_caller(pctx: PermissionContext | None) -> Iterator[None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pctx` | `PermissionContext \| None` |  |  |

Returns: `Iterator[None]`

## Alias `to_eval_context`

Re-exported from [`parrot.auth.permission.to_eval_context`](API-Reference-parrot.auth.permission).

## Function `with_call_caller`

Run an async method under ``request_caller``, using its ``permission_context`` argument.

`with_call_caller(method: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `Any` |  |  |

Returns: `Any`
