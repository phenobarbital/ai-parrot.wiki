# parrot.interfaces.database

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/interfaces/database.py)

DB (asyncdb) Extension.

Async database interface for relational databases using asyncdb.
Supports PostgreSQL (pg) and BigQuery with driver-aware SQL generation,
prepared statement caching, and object serialization (datamodel / pydantic).

## Class `DBInterface`

Interface for relational database operations using AsyncDB.

Provides high-level CRUD helpers that build parameterised SQL,
handle object serialisation, and delegate execution to the asyncdb driver.

### Method `DBInterface.get_driver`

Create an AsyncDB driver instance.

`get_driver(driver: str = 'pg', dsn: str = None, params: dict = None, timeout: int = 60, **kwargs) -> AsyncDB`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `str` | `'pg'` |  |
| `dsn` | `str` | `None` |  |
| `params` | `dict` | `None` |  |
| `timeout` | `int` | `60` |  |
| `**kwargs` |  | `{}` |  |

Returns: `AsyncDB`

### Method `DBInterface.get_database`

Deprecated – use ``get_driver`` instead.

`get_database(driver: str = 'pg', dsn: str = None, params: dict = None, timeout: int = 60, **kwargs) -> AsyncDB`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `str` | `'pg'` |  |
| `dsn` | `str` | `None` |  |
| `params` | `dict` | `None` |  |
| `timeout` | `int` | `60` |  |
| `**kwargs` |  | `{}` |  |

Returns: `AsyncDB`

### Method `DBInterface.execute`

Execute a raw SQL statement via the asyncdb driver.

`execute(sentence: str, *args, driver: str = 'pg', dsn: str = None, **kwargs) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sentence` | `str` |  | SQL string to execute. |
| `*args` |  | `()` | Positional parameters for the query. |
| `driver` | `str` | `'pg'` | asyncdb driver name (default ``'pg'``). |
| `dsn` | `str` | `None` | Data-source name / connection string. |
| `**kwargs` |  | `{}` | Extra keyword arguments forwarded to the driver. |

Returns: `Any` — Whatever the underlying driver ``execute()`` returns.

### Method `DBInterface.prepared_statement`

Create a prepared statement on the underlying driver connection.

For ``driver='pg'`` this calls ``conn.prepare(sentence)`` which
returns ``(prepared_stmt, error)``.

`prepared_statement(sentence: str, driver: str = 'pg', dsn: str = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sentence` | `str` |  | SQL string to prepare. |
| `driver` | `str` | `'pg'` | asyncdb driver name. |
| `dsn` | `str` | `None` | Data-source name. |

Returns: `Any` — The prepared-statement object (or tuple) from the driver.

### Method `DBInterface.ensure_indexes`

Create an index on *fields* if it does not already exist.

For ``driver='pg'`` generates::

    CREATE INDEX IF NOT EXISTS idx_{schema}_{table}_{fields[0]}
    ON {schema}.{table} USING {index_type} (field1, field2, …)

`ensure_indexes(table: str, schema: str, fields: List[str], index_type: str = 'btree', driver: str = 'pg', dsn: str = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `str` |  | Table name. |
| `schema` | `str` |  | Schema name. |
| `fields` | `List[str]` |  | List of column names to index. |
| `index_type` | `str` | `'btree'` | Index method (default ``'btree'``). |
| `driver` | `str` | `'pg'` | asyncdb driver name. |
| `dsn` | `str` | `None` | Data-source name. |

Returns: `str` — The DDL statement that was executed.

### Method `DBInterface.insert`

Insert a single record.

Converts *obj* (pydantic model, datamodel, or dict) to a dict
and executes a parameterised ``INSERT`` statement.

If the record already exists (unique violation) a warning is
logged and ``None`` is returned.

For ``driver='bigquery'`` the asyncdb driver's ``write()`` method
is used instead of raw SQL.

`insert(table: str, schema: str, obj: Any, driver: str = 'pg', dsn: str = None, **kwargs) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `str` |  | Table name. |
| `schema` | `str` |  | Schema name. |
| `obj` | `Any` |  | Data object to insert. |
| `driver` | `str` | `'pg'` | asyncdb driver name. |
| `dsn` | `str` | `None` | Data-source name. |
| `**kwargs` |  | `{}` | Extra keyword arguments forwarded to the driver. |

Returns: `Any` — Driver result on success, ``None`` on duplicate.

### Method `DBInterface.update`

Update a record identified by *unique_fields*.

The values for the ``WHERE`` clause are extracted from *obj*
using *unique_fields*.  All remaining fields become the ``SET``
clause.

`update(table: str, schema: str, obj: Any, unique_fields: List[str], driver: str = 'pg', dsn: str = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `str` |  | Table name. |
| `schema` | `str` |  | Schema name. |
| `obj` | `Any` |  | Data object with the new values. |
| `unique_fields` | `List[str]` |  | Column names that form the uniqueness criteria. |
| `driver` | `str` | `'pg'` | asyncdb driver name. |
| `dsn` | `str` | `None` | Data-source name. |

Returns: `Any` — Driver result.

### Method `DBInterface.delete`

Delete a record identified by *unique_fields*.

The ``WHERE`` values are extracted from *obj*.

`delete(table: str, schema: str, obj: Any, unique_fields: List[str], driver: str = 'pg', dsn: str = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `str` |  | Table name. |
| `schema` | `str` |  | Schema name. |
| `obj` | `Any` |  | Data object containing the key values. |
| `unique_fields` | `List[str]` |  | Column names for the WHERE clause. |
| `driver` | `str` | `'pg'` | asyncdb driver name. |
| `dsn` | `str` | `None` | Data-source name. |

Returns: `Any` — Driver result.

### Method `DBInterface.filter`

Select rows matching *conditions*.

`filter(table: str, schema: str, conditions: Dict[str, Any], fields: Optional[List[str]] = None, driver: str = 'pg', dsn: str = None) -> Optional[List[Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `str` |  | Table name. |
| `schema` | `str` |  | Schema name. |
| `conditions` | `Dict[str, Any]` |  | ``{column: value}`` dict for the WHERE clause. |
| `fields` | `Optional[List[str]]` | `None` | Columns to return (``None`` → ``*``). |
| `driver` | `str` | `'pg'` | asyncdb driver name. |
| `dsn` | `str` | `None` | Data-source name. |

Returns: `Optional[List[Any]]` — List of rows (asyncpg Records) or ``None``.

### Method `DBInterface.get`

Fetch a single row matching *conditions*.

`get(table: str, schema: str, conditions: Dict[str, Any], fields: Optional[List[str]] = None, driver: str = 'pg', dsn: str = None) -> Optional[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `str` |  | Table name. |
| `schema` | `str` |  | Schema name. |
| `conditions` | `Dict[str, Any]` |  | ``{column: value}`` dict for the WHERE clause. |
| `fields` | `Optional[List[str]]` | `None` | Columns to return (``None`` → ``*``). |
| `driver` | `str` | `'pg'` | asyncdb driver name. |
| `dsn` | `str` | `None` | Data-source name. |

Returns: `Optional[Any]` — A single row (asyncpg Record) or ``None``.

## Function `get_default_credentials`

Return default credentials for a database driver from environment variables.

Reads from ``navconfig.config`` using the same environment variable names
as the legacy ``DatabaseQueryTool._get_default_credentials()`` (the
authoritative reference). Returns ``{}`` when no env vars are set.
Guards ``querysource.conf`` imports with ``try/except ImportError``.

This is the single source of truth for env-var-based credential resolution
across the toolkit layer (``AbstractDatabaseSource.get_default_credentials``)
and the legacy tool layer (``DatabaseQueryTool._get_default_credentials``).

`get_default_credentials(driver: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `str` |  | Database driver name or alias (e.g. ``'pg'``, ``'postgresql'``, ``'mysql'``, ``'elastic'``). |

Returns: `dict[str, Any]` — A ``dict[str, Any]`` with driver-specific credential keys. Returns ``{}`` if the driver is unknown or no environment variables are set. ``None`` values are stripped from the returned dict.

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).

## Attribute `logger`
