# parrot.semantic.execution

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-semantic/src/parrot/semantic/execution.py)

Named-connection credential resolution and governed-SQL execution (spec §3 Module 9).

## Alias `CatalogAccessDenied`

Re-exported from [`parrot.datacatalog.models.CatalogAccessDenied`](API-Reference-parrot.datacatalog.models).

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

Dispatch only the checked SQL and matching credentials. On mismatch deny before any driver call.

`run_with_columns(governed: GovernedQuery, *, connection: str, binding: SemanticBinding | None = None) -> tuple[list[dict], int, bool, int, list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `governed` | `GovernedQuery` |  | The governed query plan to execute. |
| `connection` | `str` |  | Named connection identifier for credential resolution. |
| `binding` | `SemanticBinding \| None` | `None` | Optional semantic binding for catalog-verified dispatch. |

Returns: `tuple[list[dict], int, bool, int, list[str]]` — (rows, row_count, truncated, duration_ms, columns).

Raises:

- `SemanticExecutionError` — ``no_source``, ``no_credentials`` or ``execution_failed``.
- `SemanticAccessError` — On binding mismatch or unauthorized target.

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

## Alias `SemanticAccessError`

Re-exported from [`parrot.semantic.errors.SemanticAccessError`](API-Reference-parrot.semantic.errors).

## Alias `SemanticBinding`

Re-exported from [`parrot.semantic.dataset_source.SemanticBinding`](API-Reference-parrot.semantic.dataset_source).

## Alias `SemanticExecutionError`

Re-exported from [`parrot.semantic.errors.SemanticExecutionError`](API-Reference-parrot.semantic.errors).

## Function `expect_authorized_sql`

Scope the first-check SQL a bound dispatch must reproduce; cleared on any exit.

`expect_authorized_sql(sql: str) -> Iterator[None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sql` | `str` |  |  |

Returns: `Iterator[None]`

## Alias `get_default_credentials`

Re-exported from [`parrot.interfaces.database.get_default_credentials`](API-Reference-parrot.interfaces.database).
