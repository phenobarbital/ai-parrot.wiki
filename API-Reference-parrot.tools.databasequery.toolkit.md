# parrot.tools.databasequery.toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/tools/databasequery/toolkit.py)

DatabaseQueryToolkit — Multi-database tools as an AbstractToolkit.

Exposes LLM-callable tools via public async methods:

  - get_database_metadata
  - validate_query
  - execute_database_query
  - fetch_database_row
  - get_table_metadata
  - test_connection
  - save_result

Every data call is default-deny unless constructed with a ``DataCatalog``
(or grant config) or the explicit in-process ``TRUSTED_INTERNAL`` sentinel.
Under a data catalog, caller-supplied credentials and non-SQL drivers are
rejected before source resolution, SQL statements are authorized and
tenant-scoped through ``CatalogView.authorize_sql``, and metadata discovery
returns only tables visible in the caller's view. Every query method also
routes through ``parrot.security.QueryValidator`` to block DDL/DML before
reaching the underlying source.

Part of FEAT-105 — databasetoolkit-clash.
Part of FEAT-136 — database-toolkit-parity.
Part of FEAT-988 — data-catalog.

## Alias `AbstractDatabaseSource`

Re-exported from [`parrot.tools.databasequery.base.AbstractDatabaseSource`](API-Reference-parrot.tools.databasequery.base).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Alias `CatalogAccessDenied`

Re-exported from [`parrot.datacatalog.models.CatalogAccessDenied`](API-Reference-parrot.datacatalog.models).

## Alias `CatalogView`

Re-exported from [`parrot.datacatalog.catalog.CatalogView`](API-Reference-parrot.datacatalog.catalog).

## Alias `DataCatalog`

Re-exported from [`parrot.datacatalog.catalog.DataCatalog`](API-Reference-parrot.datacatalog.catalog).

## Class `DatabaseQueryToolkit`

Multi-database toolkit — discover schema, validate queries, execute.

Inherits from ``AbstractToolkit`` so public async methods are
automatically discovered and wrapped as ``AbstractTool`` instances.  Use
``get_tools()`` to retrieve them and attach them to an Agent or AgentCrew.

Tool names (with ``tool_prefix="dq"``):
  - ``dq_get_database_metadata``
  - ``dq_validate_query``
  - ``dq_execute_database_query``
  - ``dq_fetch_database_row``
  - ``dq_get_table_metadata``
  - ``dq_test_connection``
  - ``dq_save_result`` (only when ``output_dir`` is configured)

DDL/DML guard:
    Every query-executing method calls
    ``parrot.security.QueryValidator.validate_query`` BEFORE contacting the
    underlying source, ensuring that dangerous statements (``DROP``,
    ``INSERT``, ``UPDATE``, …) are rejected even if the caller skips
    ``validate_query``.

Supported drivers (canonical names):
    ``pg``, ``mysql``, ``bigquery``, ``sqlite``, ``oracle``, ``mssql``,
    ``clickhouse``, ``duckdb``, ``influx``, ``mongo``, ``atlas``,
    ``documentdb``, ``elastic`` — plus all aliases resolved by
    ``normalize_driver()``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` | Supported keyword arguments: - ``data_catalog`` (DataCatalog \| CatalogGrant \| dict \|   TRUSTED_INTERNAL \| None): Data catalog binding. Defaults to   ``None`` (default deny). Pass ``TRUSTED_INTERNAL`` only from   trusted in-process code. - ``output_dir`` (str \| Path \| None): Directory for ``save_result``   output files. When not set, ``save_result`` is excluded from the   tool list and returns an error dict if called directly. - ``static_dir`` (str \| Path \| None): Optional public URL root for   generating ``file_url`` values in ``save_result`` responses. - All other kwargs are forwarded to ``AbstractToolkit.__init__``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tool_prefix` | `Optional[str]` |  |
| `exclude_tools` | `tuple[str, ...]` |  |
| `data_catalog` | `Any` |  |

### Method `DatabaseQueryToolkit.get_source`

Return a (cached) source instance for *driver*.

Not a tool — listed in ``exclude_tools``.

`get_source(driver: str) -> AbstractDatabaseSource`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `str` |  | Raw driver name (alias or canonical). |

Returns: `AbstractDatabaseSource` — A concrete ``AbstractDatabaseSource`` instance.

### Method `DatabaseQueryToolkit.cleanup`

Close all cached source pools.

Not a tool — listed in ``exclude_tools``.  Called automatically by
``AbstractToolkit.stop()`` lifecycle if hooked.

`cleanup() -> None`

### Method `DatabaseQueryToolkit.get_database_metadata`

Discover database schema. Call this FIRST before writing queries.

Returns table names, column names, and data types for the target
database. Under a data catalog, caller-supplied credentials and non-SQL
drivers are rejected and only tables visible in the caller's catalog
view are returned.

`get_database_metadata(driver: str, credentials: Optional[dict[str, Any]] = None, tables: Optional[list[str]] = None) -> MetadataResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `str` |  | Canonical driver name (e.g. ``'pg'``, ``'mysql'``, ``'bigquery'``, ``'sqlite'``) or a supported alias (e.g. ``'postgres'``, ``'postgresql'``). Non-SQL drivers are only permitted when constructed with ``TRUSTED_INTERNAL``. |
| `credentials` | `Optional[dict[str, Any]]` | `None` | Optional connection credentials dictionary. Rejected under a data catalog; only accepted when trusted. |
| `tables` | `Optional[list[str]]` | `None` | Optional list of table or collection names to inspect. Under a data catalog, intersected with the caller's visible tables using exact name matching. |

Returns: `MetadataResult` — ``MetadataResult`` containing ``tables`` (list of ``TableMeta``) scoped to the caller's catalog view. Serialized to dict via ``_post_execute``.

Raises:

- `CatalogAccessDenied` — If no data catalog is configured, if
credentials are supplied under a catalog, or if a non-SQL
driver is requested under a catalog.

### Method `DatabaseQueryToolkit.validate_query`

Validate a query for catalog authorization, safety, and syntax.

Applies a three-layer guard:

1. **Data catalog gate** (``_gate``) — enforces default-deny, rejects
   non-SQL drivers, checks all referenced tables against the caller's
   catalog view on a single connection, and injects tenant predicates
   for global templates.
2. **DDL/DML safety check** (``parrot.security.QueryValidator``) —
   rejects ``CREATE``, ``DROP``, ``INSERT``, ``UPDATE``, ``DELETE``,
   ``TRUNCATE``, ``GRANT``, ``EXEC``, etc. Returns immediately if
   the query is unsafe, *without* contacting the underlying database.
3. **Syntactic check** (``source.validate_query`` via sqlglot) —
   only reached for authorized, safe queries; returns dialect-aware
   parse errors.

`validate_query(driver: str, query: str) -> ValidationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `str` |  | Canonical driver name or alias (see ``get_database_metadata``). |
| `query` | `str` |  | Query string to validate. |

Returns: `ValidationResult` — ``ValidationResult`` with ``valid`` (bool), optional ``error`` (str), and ``dialect`` (str).  ``valid=False`` means the query MUST NOT be executed. Serialized to dict via ``_post_execute``.

Raises:

- `CatalogAccessDenied` — If the catalog gate denies the query or driver.

### Method `DatabaseQueryToolkit.get_table_metadata`

Get detailed metadata for a specific table or collection.

Fetches schema information (column names, types, constraints) for a
single named table, view, or collection. Under a data catalog, calls
``_gate`` first to reject caller credentials, non-SQL drivers,
unauthorized tables, and multi-connection ambiguity before resolving
the source.

`get_table_metadata(driver: str, table: str, credentials: Optional[dict[str, Any]] = None) -> MetadataResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `str` |  | Canonical driver name or alias (see ``get_database_metadata``). |
| `table` | `str` |  | The exact table, view, or collection name to inspect. |
| `credentials` | `Optional[dict[str, Any]]` | `None` | Optional connection credentials dictionary. Rejected under a data catalog; only accepted when trusted. |

Returns: `MetadataResult` — ``MetadataResult`` scoped to the single requested table. Serialized to dict via ``_post_execute``.

Raises:

- `CatalogAccessDenied` — If the catalog gate denies access.

### Method `DatabaseQueryToolkit.test_connection`

Test connectivity to the target database (trusted internal only).

Denied with ``CatalogAccessDenied`` unless the toolkit was constructed
with ``data_catalog=TRUSTED_INTERNAL``. When trusted, attempts a
lightweight connection check appropriate for the driver (e.g.
``SELECT 1`` for SQL, ``ping`` for MongoDB, ``info()`` for
Elasticsearch, ``buckets()`` for InfluxDB).

`test_connection(driver: str, credentials: Optional[dict[str, Any]] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `str` |  | Canonical driver name or alias. |
| `credentials` | `Optional[dict[str, Any]]` | `None` | Optional explicit connection credentials. When omitted, the source falls back to environment-variable defaults. |

Returns: `dict[str, Any]` — ``{"status": "success"}`` on success, or ``{"status": "error", "message": "<description>"}`` on failure.

Raises:

- `CatalogAccessDenied` — Unless constructed with ``TRUSTED_INTERNAL``.

### Method `DatabaseQueryToolkit.execute_database_query`

Execute an authorized, validated query and return matching rows.

Runs ``_gate`` first to enforce the data catalog (rejecting caller
credentials, non-SQL drivers, tables outside the caller's view, and
queries spanning multiple connections, while resolving server-side
connection credentials and injecting tenant predicates for global
templates). Re-applies the ``QueryValidator`` DDL/DML guard before
contacting the source, and injects a row limit (via ``add_row_limit``)
when ``max_rows`` is positive.

`execute_database_query(driver: str, query: str, credentials: Optional[dict[str, Any]] = None, params: Optional[dict[str, Any]] = None, max_rows: int = 10000) -> Union[QueryResult, ValidationResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `str` |  | Canonical driver name or alias. |
| `query` | `str` |  | Query string to execute (must be a read-only query). |
| `credentials` | `Optional[dict[str, Any]]` | `None` | Optional explicit connection credentials. Rejected under a data catalog; only accepted when trusted. |
| `params` | `Optional[dict[str, Any]]` | `None` | Optional parameterised query values (``{":name": value, ...}`` or driver-specific format). |
| `max_rows` | `int` | `10000` | Maximum number of rows to return.  Defaults to 10000. Pass ``0`` to disable the limit. |

Returns: `Union[QueryResult, ValidationResult]` — ``QueryResult`` with a ``rows`` list and execution metadata on success. When the DDL/DML guard blocks the query, returns a ``ValidationResult`` with ``valid=False`` instead — callers that rely on type narrowing should account for both types. Serialized to dict via ``_post_execute``.

Raises:

- `CatalogAccessDenied` — If the catalog gate denies the query, driver,
or credentials.

### Method `DatabaseQueryToolkit.fetch_database_row`

Execute an authorized query and return at most one matching row.

Use this instead of ``execute_database_query`` when you expect a single
result (e.g. lookup by primary key). Runs ``_gate`` first and applies
the same ``QueryValidator`` DDL/DML guard before contacting the source.

`fetch_database_row(driver: str, query: str, credentials: Optional[dict[str, Any]] = None, params: Optional[dict[str, Any]] = None, max_rows: int = 1) -> Union[RowResult, ValidationResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `str` |  | Canonical driver name or alias. |
| `query` | `str` |  | Query string expected to return one row/document. |
| `credentials` | `Optional[dict[str, Any]]` | `None` | Optional explicit connection credentials. Rejected under a data catalog; only accepted when trusted. |
| `params` | `Optional[dict[str, Any]]` | `None` | Optional parameterised query values. |
| `max_rows` | `int` | `1` | Maximum number of rows to consider (default 1). Passed to ``add_row_limit()`` before delegating to the source. |

Returns: `Union[RowResult, ValidationResult]` — ``RowResult`` with a single ``row`` dict (or ``None``) on success. When the DDL/DML guard blocks the query, returns a ``ValidationResult`` with ``valid=False`` instead — callers that rely on type narrowing should account for both types. Serialized to dict via ``_post_execute``.

Raises:

- `CatalogAccessDenied` — If the catalog gate denies the query, driver,
or credentials.

### Method `DatabaseQueryToolkit.save_result`

Save a prior query result to a file on disk.

Converts the ``rows`` list in *result* to a DataFrame and writes it to
the configured ``output_dir`` in the requested format.  Only available
when the toolkit was constructed with a valid ``output_dir``.

`save_result(result: dict[str, Any], filename: Optional[str] = None, file_format: str = 'csv') -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `dict[str, Any]` |  | A dict with at least a ``"rows"`` key (list of dicts), as returned by ``execute_database_query`` or ``get_database_metadata``. |
| `filename` | `Optional[str]` | `None` | Base filename (without extension).  When omitted, a timestamp-based name is generated. |
| `file_format` | `str` | `'csv'` | One of ``"csv"``, ``"json"``, or ``"excel"``. Defaults to ``"csv"``. |

Returns: `dict[str, Any]` — ``{"file_path": ..., "file_url": ..., "row_count": ..., "file_format": ...}`` on success, or ``{"error": "..."}`` on failure.

## Alias `MetadataResult`

Re-exported from [`parrot.tools.databasequery.base.MetadataResult`](API-Reference-parrot.tools.databasequery.base).

## Alias `QueryLanguage`

Re-exported from [`parrot.security.QueryLanguage`](API-Reference-parrot.security).

## Alias `QueryResult`

Re-exported from [`parrot.tools.databasequery.base.QueryResult`](API-Reference-parrot.tools.databasequery.base).

## Alias `QueryValidator`

Re-exported from [`parrot.security.QueryValidator`](API-Reference-parrot.security).

## Alias `RowResult`

Re-exported from [`parrot.tools.databasequery.base.RowResult`](API-Reference-parrot.tools.databasequery.base).

## Alias `TRUSTED_INTERNAL`

Re-exported from [`parrot.datacatalog.models.TRUSTED_INTERNAL`](API-Reference-parrot.datacatalog.models).

## Alias `TableMeta`

Re-exported from [`parrot.tools.databasequery.base.TableMeta`](API-Reference-parrot.tools.databasequery.base).

## Alias `ValidationResult`

Re-exported from [`parrot.tools.databasequery.base.ValidationResult`](API-Reference-parrot.tools.databasequery.base).

## Alias `add_row_limit`

Re-exported from [`parrot.tools.databasequery.base.add_row_limit`](API-Reference-parrot.tools.databasequery.base).

## Alias `bind_caller`

Re-exported from [`parrot.datacatalog.caller.bind_caller`](API-Reference-parrot.datacatalog.caller).

## Alias `driver_to_dialect`

Re-exported from [`parrot.tools.dataset_manager.sources.dialects.driver_to_dialect`](API-Reference-parrot.tools.dataset_manager.sources.dialects).

## Alias `get_source_class`

Re-exported from [`parrot.tools.databasequery.sources.get_source_class`](API-Reference-parrot.tools.databasequery.sources).

## Alias `normalize_driver`

Re-exported from [`parrot.tools.databasequery.sources.normalize_driver`](API-Reference-parrot.tools.databasequery.sources).

## Alias `view_for_gate`

Re-exported from [`parrot.datacatalog.catalog.view_for_gate`](API-Reference-parrot.datacatalog.catalog).
