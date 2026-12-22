# parrot_tools.hooba.openapi

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/hooba/openapi.py)

Generated Hooba API tools: cookie-authenticated, account-scoped, drafts only (FEAT-602 M4).

## Attribute `DEFAULT_INCLUDE_TAGS`

Type: `tuple[str, ...]`

## Attribute `DRAFT_OPERATIONS`

Type: `frozenset[tuple[str, str]]`

## Alias `HoobaLoginHook`

Re-exported from [`parrot_tools.hooba.credentials.HoobaLoginHook`](API-Reference-parrot_tools.hooba.credentials).

## Class `HoobaOpenAPIToolkit`

Generated Hooba API tools, cookie-authenticated, account-scoped, drafts only.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `settings` | `HoobaSettings` |  |  |
| `login_hook` | `HoobaLoginHook` |  |  |
| `spec` | `Optional[Dict[str, Any]]` | `None` |  |
| `include_tags` | `Optional[Sequence[str]]` | `None` |  |
| `max_tools` | `int` | `MAX_TOOLS` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `HoobaOpenAPIToolkit.operation_kinds`

Map every generated operation method name to its OperationKind.

`operation_kinds() -> Dict[str, OperationKind]`

Returns: `Dict[str, OperationKind]`

## Alias `HoobaSettings`

Re-exported from [`parrot_tools.hooba.settings.HoobaSettings`](API-Reference-parrot_tools.hooba.settings).

## Attribute `LEGAL_EFFECT_PATTERNS`

Type: `tuple[str, ...]`

## Attribute `MAX_TOOLS`

## Alias `OperationKind`

Re-exported from [`parrot_tools.business_automation.models.OperationKind`](API-Reference-parrot_tools.business_automation.models).

## Attribute `READ_PATH_BLOCKLIST`

Type: `tuple[str, ...]`

## Function `classify_operation`

Classify an operation as READ, DRAFT, or default-deny SUBMIT.

`classify_operation(method: str, path: str) -> OperationKind`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `str` |  |  |
| `path` | `str` |  |  |

Returns: `OperationKind`

## Function `is_allowed`

Return whether a raw OpenAPI operation belongs to Hooba's draft-safe surface.

`is_allowed(method: str, path: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `str` |  |  |
| `path` | `str` |  |  |

Returns: `bool`

## Alias `load_pinned_spec`

Re-exported from [`parrot_tools.hooba.spec.load_pinned_spec`](API-Reference-parrot_tools.hooba.spec).
