# parrot.datacatalog.confine

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/datacatalog/confine.py)

Confine model-written requests to what one catalog entry grants.

## Alias `CatalogAccessDenied`

Re-exported from [`parrot.datacatalog.models.CatalogAccessDenied`](API-Reference-parrot.datacatalog.models).

## Function `applies_filters`

Return True when this slug definition is of a kind whose forced filters can be checked.

Raw definitions skip the parser, and other providers may ignore a condition silently. Passing
this does not prove the filter applies: use :func:`assert_filters_applied` before running.

`applies_filters(definition: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `Any` |  |  |

Returns: `bool`

## Function `assert_filters_applied`

Render the statement QuerySource would run and require every forced filter on all of its rows.

`assert_filters_applied(definition: Any, conditions: Mapping[str, Any], forced: Mapping[str, Any], *, tenant_keys: Collection[str] | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `Any` |  | The stored slug definition (or a record exposing it as ``definition``). |
| `conditions` | `Mapping[str, Any]` |  | The conditions that will be sent to QuerySource. |
| `forced` | `Mapping[str, Any]` |  | Column to value filters that must restrict the result. |
| `tenant_keys` | `Collection[str] \| None` | `None` | The tenant columns within ``forced``, when known. |

Raises:

- `CatalogAccessDenied` — The statement cannot be rendered and checked, or any forced filter is
missing, sits under ``OR``, covers only part of a set operation or was swallowed.

## Function `check_file_source_params`

Refuse model-written expressions against a catalog Delta or Iceberg dataset.

`check_file_source_params(params: Mapping[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `params` | `Mapping[str, Any]` |  |  |

Raises:

- `CatalogAccessDenied` — ``sql`` or ``filter`` was given, or ``columns`` holds more than names.

## Function `check_model_conditions`

Refuse model input that could replace a tenant filter or put SQL into the statement.

At the top level an exact tenant column is tolerated, because the forced value overwrites it.

`check_model_conditions(request: Mapping[str, Any], forced: Iterable[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `Mapping[str, Any]` |  |  |
| `forced` | `Iterable[str]` |  |  |

Raises:

- `CatalogAccessDenied` — The request uses a raw parser option, a non-column projection or
names a forced column anywhere the forced value would not overwrite it.

## Function `confine_table_sql`

Return ``sql`` only if it reads ``table`` and nothing else, with ``filters`` enforced.

`confine_table_sql(sql: str, *, table: str, driver: str, filters: Mapping[str, Any] | None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sql` | `str` |  |  |
| `table` | `str` |  |  |
| `driver` | `str` |  |  |
| `filters` | `Mapping[str, Any] \| None` |  |  |

Returns: `str`

Raises:

- `CatalogAccessDenied` — The statement reaches another relation, or a filtered table is read
through a shape where a WHERE clause would not cover every row (joins, subqueries,
CTEs, set operations).
