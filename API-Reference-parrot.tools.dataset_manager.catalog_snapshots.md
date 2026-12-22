# parrot.tools.dataset_manager.catalog_snapshots

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/tools/dataset_manager/catalog_snapshots.py)

Worker-local public catalog snapshots (FEAT-1034, spec §2).

One :class:`CatalogSnapshotCache` per application worker publishes verified
public ``query_slug`` frames resolved through an anonymous catalog view and
staged on a private manager. Publication never touches the live manager and
never leaves this process.

## Alias `CATALOG_NAME_PATTERN`

Re-exported from [`parrot.tools.dataset_manager.config.CATALOG_NAME_PATTERN`](API-Reference-parrot.tools.dataset_manager.config).

## Alias `CallerScope`

Re-exported from [`parrot.datacatalog.caller.CallerScope`](API-Reference-parrot.datacatalog.caller).

## Class `CatalogSnapshotCache`

Own public data within one application worker. # shortcut: process-local, revisit for cross-worker sharing.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `DatasetCachePolicy` |  |  |

### Method `CatalogSnapshotCache.refresh`

Publish verified public entries only. Retain eligible stale rows within their limit and fence revocations.

A failed resolution keeps the current records and retries after ``retry_interval``.

`refresh(manager: DatasetManager) -> frozenset[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `DatasetManager` |  |  |

Returns: `frozenset[str]`

### Method `CatalogSnapshotCache.run_due`

Re-resolve the public view when due, then coalesce due loads.

Failures are reported without exposing descriptors or caller data.

`run_due() -> None`

### Method `CatalogSnapshotCache.snapshot`

Return the current published version of ``key`` while it is within its stale limit, else None.

`snapshot(key: str) -> _SnapshotVersion | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |

Returns: `_SnapshotVersion | None`

### Method `CatalogSnapshotCache.snapshot_keys`

Return the fingerprints of every published entry.

`snapshot_keys() -> frozenset[str]`

Returns: `frozenset[str]`

### Method `CatalogSnapshotCache.close`

Cancel owned jobs, drain pending publication and invalidate remaining generations.

`close() -> None`

## Alias `Confidentiality`

Re-exported from [`parrot.datacatalog.models.Confidentiality`](API-Reference-parrot.datacatalog.models).

## Class `DatasetCachePolicy`

Validate the trusted §2 policy. Reject extra fields and invalid intervals at configuration.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `False` |  |
| `scope` | `Literal['application']` | `'application'` |  |
| `preload` | `bool` | `True` |  |
| `refresh_interval` | `int` | `3600` |  |
| `retry_interval` | `int` | `300` |  |
| `load_timeout_seconds` | `float` | `30.0` |  |
| `copy_on_write` | `bool` | `True` |  |
| `stale_if_error` | `bool` | `True` |  |
| `max_stale_seconds` | `int` | `3600` |  |
| `source_revisions` | `dict[str, str]` |  |  |
| `exclude_entries` | `frozenset[str]` |  | Catalog entry names excluded from shared snapshots; sessions fetch them lazily.  Borrowers must declare the same set as the owner. |

## Alias `DatasetManager`

Re-exported from [`parrot.tools.dataset_manager.tool.DatasetManager`](API-Reference-parrot.tools.dataset_manager.tool).
