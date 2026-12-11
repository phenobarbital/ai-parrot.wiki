# parrot.semantic.execution

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-semantic/src/parrot/semantic/execution.py)

Named-connection credential resolution and governed-SQL execution (spec §3 Module 9).

## Class `ConnectionResolver`

Resolve a named connection into a credentials dict from the environment only.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env` | `Mapping[str, str] \| None` | `None` |  |

### Method `ConnectionResolver.resolve`

Defaults for `driver` overlaid with PARROT_SEMANTIC_CONN_<CONNECTION>_<KEY>.

`resolve(connection: str, driver: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `connection` | `str` |  | Named connection identifier. |
| `driver` | `str` |  | Database driver name. |

Returns: `dict[str, Any]` — The credentials dict.

Raises:

- `SemanticExecutionError` — ``no_credentials`` when nothing resolves.

## Alias `DatabaseQueryToolkit`

Re-exported from [`parrot.tools.databasequery.toolkit.DatabaseQueryToolkit`](API-Reference-parrot.tools.databasequery.toolkit).

## Class `Executor`

Run governed SQL through a DatabaseQueryToolkit source.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `toolkit` | `DatabaseQueryToolkit` |  |  |
| `resolver` | `ConnectionResolver` |  |  |

### Method `Executor.run_with_columns`

Execute and also return column names (kept even for empty results).

`run_with_columns(governed: GovernedQuery, *, connection: str) -> tuple[list[dict], int, bool, int, list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `governed` | `GovernedQuery` |  |  |
| `connection` | `str` |  |  |

Returns: `tuple[list[dict], int, bool, int, list[str]]` — (rows, row_count, truncated, duration_ms, columns).

Raises:

- `SemanticExecutionError` — ``no_source``, ``no_credentials`` or ``execution_failed``.

### Method `Executor.run`

Returns (rows, row_count, truncated, duration_ms); DB errors -> SemanticExecutionError.

`run(governed: GovernedQuery, *, connection: str) -> tuple[list[dict], int, bool, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `governed` | `GovernedQuery` |  |  |
| `connection` | `str` |  |  |

Returns: `tuple[list[dict], int, bool, int]`

## Alias `GovernedQuery`

Re-exported from [`parrot.semantic.models.GovernedQuery`](API-Reference-parrot.semantic.models).

## Alias `SemanticExecutionError`

Re-exported from [`parrot.semantic.errors.SemanticExecutionError`](API-Reference-parrot.semantic.errors).

## Alias `get_default_credentials`

Re-exported from [`parrot.interfaces.database.get_default_credentials`](API-Reference-parrot.interfaces.database).
