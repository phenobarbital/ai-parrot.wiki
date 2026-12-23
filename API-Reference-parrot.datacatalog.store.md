# parrot.datacatalog.store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/datacatalog/store.py)

Async catalog persistence contracts and an isolated in-memory implementation.

## Alias `CatalogEntry`

Re-exported from [`parrot.datacatalog.models.CatalogEntry`](API-Reference-parrot.datacatalog.models).

## Alias `CatalogGrant`

Re-exported from [`parrot.datacatalog.models.CatalogGrant`](API-Reference-parrot.datacatalog.models).

## Class `CatalogStore`

Persistence boundary for curated catalog entries.

### Method `CatalogStore.get`

Return one row or None.

`get(entry_id: str) -> CatalogEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry_id` | `str` |  |  |

Returns: `CatalogEntry | None`

### Method `CatalogStore.list`

Global entries plus the entries of ``tenants`` (``None`` = every tenant, superuser
listing only), filtered by ``grant`` in the store. No clearance filtering here.

``guards_only`` keeps only rows that restrict access to other entries: query slugs and
shared rows with a tenant filter.

`list(*, tenants: Iterable[str] | None, grant: CatalogGrant | None = None, include_inactive: bool = False, guards_only: bool = False) -> list[CatalogEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenants` | `Iterable[str] \| None` |  |  |
| `grant` | `CatalogGrant \| None` | `None` |  |
| `include_inactive` | `bool` | `False` |  |
| `guards_only` | `bool` | `False` |  |

Returns: `list[CatalogEntry]`

### Method `CatalogStore.save`

Insert (``entry_id`` None) or update; bumps ``version``. Raises
``CatalogVersionConflict`` on a version mismatch, ``ValueError`` on a duplicate
``(tenant, name)``.

`save(entry: CatalogEntry, *, expected_version: int | None = None) -> CatalogEntry`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `CatalogEntry` |  |  |
| `expected_version` | `int \| None` | `None` |  |

Returns: `CatalogEntry`

### Method `CatalogStore.delete`

Delete an existing row and report whether it existed.

`delete(entry_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry_id` | `str` |  |  |

Returns: `bool`

## Class `CatalogVersionConflict`

A conditional update observed a different stored version.

## Class `InMemoryCatalogStore`

Copy-on-read/write store with the same uniqueness and version rules as Pg.

### Method `InMemoryCatalogStore.get`

Return an independent copy of the stored row, or ``None`` if absent.

`get(entry_id: str) -> CatalogEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry_id` | `str` |  |  |

Returns: `CatalogEntry | None`

### Method `InMemoryCatalogStore.list`

Apply namespace, grant, and active filters without clearance decisions.

`list(*, tenants: Iterable[str] | None, grant: CatalogGrant | None = None, include_inactive: bool = False, guards_only: bool = False) -> list[CatalogEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenants` | `Iterable[str] \| None` |  |  |
| `grant` | `CatalogGrant \| None` | `None` |  |
| `include_inactive` | `bool` | `False` |  |
| `guards_only` | `bool` | `False` |  |

Returns: `list[CatalogEntry]`

### Method `InMemoryCatalogStore.save`

Enforce uniqueness and atomic version semantics in memory.

Inserts when ``entry.entry_id`` is ``None`` (assigning a UUID and ``version=1``)
and updates an existing entry otherwise (incrementing ``version`` by 1).

`save(entry: CatalogEntry, *, expected_version: int | None = None) -> CatalogEntry`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `CatalogEntry` |  |  |
| `expected_version` | `int \| None` | `None` |  |

Returns: `CatalogEntry`

### Method `InMemoryCatalogStore.delete`

Delete exactly the requested entry and report whether it existed.

`delete(entry_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry_id` | `str` |  |  |

Returns: `bool`
