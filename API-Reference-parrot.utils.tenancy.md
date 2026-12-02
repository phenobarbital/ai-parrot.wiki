# parrot.utils.tenancy

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/utils/tenancy.py)

Neutral per-request tenant resolution shared by skills and glossary (FEAT-917).

## Attribute `RESERVED_TENANT_NAMES`

Type: `frozenset[str]`

## Function `bind_request_tenant`

Bind ``tenant`` for the current task and return its reset token.

`bind_request_tenant(tenant: Optional[str]) -> Token`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `Optional[str]` |  |  |

Returns: `Token`

## Function `current_request_tenant`

Return the tenant bound to the current asyncio task, if any.

`current_request_tenant() -> Optional[str]`

Returns: `Optional[str]`

## Alias `current_tenant`

Re-exported from [`parrot.observability.context.current_tenant`](API-Reference-parrot.observability.context).

## Function `reset_request_tenant`

Undo a prior :func:`bind_request_tenant` call.

`reset_request_tenant(token: Token) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `Token` |  |  |

## Function `resolve_request_tenant`

Select the tenant like :func:`select_request_tenant` and validate it.

`resolve_request_tenant(explicit: Optional[str] = None, ctx: Optional[Any] = None, default: Optional[str] = None) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `explicit` | `Optional[str]` | `None` |  |
| `ctx` | `Optional[Any]` | `None` |  |
| `default` | `Optional[str]` | `None` |  |

Returns: `Optional[str]` — The validated tenant id, or ``None`` when every candidate is ``None``.

Raises:

- `ValueError` — When the chosen candidate is not a valid tenant id.

## Function `select_request_tenant`

Return the first non-None of explicit, ``ctx.kwargs["tenant"]``, the bound tenant, ``default``.

No validation is applied; callers that act on the value use :func:`resolve_request_tenant`.

`select_request_tenant(explicit: Optional[str] = None, ctx: Optional[Any] = None, default: Optional[str] = None) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `explicit` | `Optional[str]` | `None` |  |
| `ctx` | `Optional[Any]` | `None` |  |
| `default` | `Optional[str]` | `None` |  |

Returns: `Optional[str]`

## Alias `validate_path_segment`

Re-exported from [`parrot.utils.paths.validate_path_segment`](API-Reference-parrot.utils.paths).

## Function `validate_tenant_id`

Return ``value`` when it is a safe, non-reserved tenant id.

`validate_tenant_id(value: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `str` |  |  |

Returns: `str`

Raises:

- `ValueError` — If ``value`` is not a safe single path segment or is reserved.
