# parrot_loaders.extractors.sql_source

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-loaders/src/parrot_loaders/extractors/sql_source.py)

SQL data source for structured record extraction.

## Alias `ExtractDataSource`

Re-exported from [`parrot_loaders.extractors.base.ExtractDataSource`](API-Reference-parrot_loaders.extractors.base).

## Alias `ExtractionResult`

Re-exported from [`parrot_loaders.extractors.base.ExtractionResult`](API-Reference-parrot_loaders.extractors.base).

## Class `SQLDataSource`

Extract structured records from SQL queries.

Uses asyncpg for PostgreSQL. The query MUST be read-only (SELECT only).

### Method `SQLDataSource.extract`

Execute SQL query and return rows as records.

`extract(fields: list[str] | None = None, filters: dict[str, Any] | None = None) -> ExtractionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fields` | `list[str] \| None` | `None` | Optional field projection (applied post-query). |
| `filters` | `dict[str, Any] \| None` | `None` | Optional key-value filters (applied post-query in-memory). |

Returns: `ExtractionResult` — ExtractionResult with query rows as records.

Raises:

- `DataSourceValidationError` — If query contains mutation statements.

### Method `SQLDataSource.list_fields`

Execute query with LIMIT 0 to get column names.

`list_fields() -> list[str]`

Returns: `list[str]` — List of column names from the query result.
