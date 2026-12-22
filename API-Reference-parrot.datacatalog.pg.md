# parrot.datacatalog.pg

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/datacatalog/pg.py)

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
| `pool_size` | `int` | `0` | Maximum pooled connections; ``0`` (default) keeps one connection per call. |
| `pool_idle_seconds` | `float` | `300.0` | Idle lifetime passed to the pool as ``max_inactive_timeout``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `identity` | `tuple[str, str]` | Value identity for compatibility checks: the driver tag and the resolved DSN.  Compared, never logged, and kept out of ``repr``/``str`` because the DSN may carry credentials. |

### Method `PgCatalogStore.shared`

Return the one process-wide store for ``(cls, resolved DSN)``, creating it on first use.

Shared stores read their pool settings from ``DATA_CATALOG_POOL_SIZE``
(unset or empty gives 4; ``0`` disables the pool) and
``DATA_CATALOG_POOL_IDLE_SECONDS`` (unset or empty gives 300).

`shared(dsn: str | None = None) -> 'PgCatalogStore'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str \| None` | `None` |  |

Returns: `'PgCatalogStore'`

### Method `PgCatalogStore.aclose`

Close the pool owned by the running loop; idempotent.

Serialised with pool creation through the per-loop lock. A pool owned by
another live loop is left untouched (only its owner can close it); one whose
loop is already closed is dropped. The next operation recreates the pool.

`aclose() -> None`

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

### Method `PgCatalogStore.get_many`

Fetch many rows in one query, keyed by the caller's id strings.

Ids that do not coerce to ``UUID`` are skipped; an empty input, or one
with no valid id, returns ``{}`` without a query. Missing ids are absent
from the result.

`get_many(entry_ids: Iterable[str]) -> dict[str, CatalogEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry_ids` | `Iterable[str]` |  |  |

Returns: `dict[str, CatalogEntry]`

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

## Function `close_shared_catalog_stores`

Close the pool of every registered shared store, keeping the registry entries.

A later call on a store reopens its pool lazily. Never raises: one failing
store is logged and does not stop the others.

`close_shared_catalog_stores() -> None`

## Alias `default_dsn`

Re-exported from [`parrot.conf.default_dsn`](API-Reference-parrot.conf).

## Function `reset_shared_catalog_stores`

Empty the shared-store registry. For tests only; does no I/O.

`reset_shared_catalog_stores() -> None`
