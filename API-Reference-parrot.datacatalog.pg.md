# parrot.datacatalog.pg

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/datacatalog/pg.py)

Postgres catalog store with bound values and per-operation async connections.

## Alias `CatalogEntry`

Re-exported from [`parrot.datacatalog.models.CatalogEntry`](API-Reference-parrot.datacatalog.models).

## Alias `CatalogGrant`

Re-exported from [`parrot.datacatalog.models.CatalogGrant`](API-Reference-parrot.datacatalog.models).

## Alias `CatalogVersionConflict`

Re-exported from [`parrot.datacatalog.store.CatalogVersionConflict`](API-Reference-parrot.datacatalog.store).

## Class `PgCatalogStore`

Postgres ``CatalogStore`` over ``navigator.data_catalog``.

Uses a fresh ``AsyncDB("pg", dsn=...)`` per operation, idempotent ``ensure_schema``,
bound parameters for all values (with ``= ANY($n)`` grant predicates), and native
Python mappings for JSONB columns.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str \| None` | `None` | Postgres DSN; defaults to ``parrot.conf.default_dsn``. |

### Method `PgCatalogStore.ensure_schema`

Install the exact idempotent DDL in spec section 2.

Tolerates ``already exists`` DDL races across concurrent workers while preserving
all other database errors and marking the store ready only after success.

`ensure_schema() -> None`

### Method `PgCatalogStore.get`

Fetch one row using a bound UUID, returning a validated model or ``None``.

`get(entry_id: str) -> CatalogEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry_id` | `str` |  |  |

Returns: `CatalogEntry | None`

### Method `PgCatalogStore.list`

Select globals and allowed namespaces with bound ``ANY`` predicates.

Global entries plus entries of ``tenants`` (``None`` = every tenant, superuser
listing only), filtered by ``grant`` and ``include_inactive``. No clearance
filtering is performed here.

`list(*, tenants: Iterable[str] | None, grant: CatalogGrant | None = None, include_inactive: bool = False, guards_only: bool = False) -> list[CatalogEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenants` | `Iterable[str] \| None` |  |  |
| `grant` | `CatalogGrant \| None` | `None` |  |
| `include_inactive` | `bool` | `False` |  |
| `guards_only` | `bool` | `False` |  |

Returns: `list[CatalogEntry]`

### Method `PgCatalogStore.save`

Insert or atomically update a row, incrementing its version.

Passes native Python dicts for ``payload`` and ``metadata`` JSONB columns.
Raises ``CatalogVersionConflict`` on a version mismatch and ``ValueError`` on
a duplicate ``(tenant, name)``, duplicate global ``name``, invalid insert
``expected_version``, or missing update target.

`save(entry: CatalogEntry, *, expected_version: int | None = None) -> CatalogEntry`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `CatalogEntry` |  |  |
| `expected_version` | `int \| None` | `None` |  |

Returns: `CatalogEntry`

### Method `PgCatalogStore.delete`

Delete with ``RETURNING`` using a bound UUID and report row existence.

`delete(entry_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry_id` | `str` |  |  |

Returns: `bool`

## Alias `default_dsn`

Re-exported from [`parrot.conf.default_dsn`](API-Reference-parrot.conf).
