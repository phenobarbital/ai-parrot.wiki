# parrot.knowledge.wiki.sources_backend

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/sources_backend.py)

Source manifest backend contract and registry (FEAT-540 M7).

:class:`SourceManifestBackend` is a **synchronous** contract — it is what
:class:`~parrot.knowledge.wiki.sources.SourceCollectionManager`'s sync API
talks to.  Local kinds (``sqlite``, ``json``) implement it directly, so
their I/O never touches an event loop.  Async-native kinds (``arangodb``)
implement :class:`AsyncSourceManifestBackend` and are wrapped in
:class:`AsyncSourceBackendBridge`, the only place a coroutine is bridged
into sync code.

## Class `AsyncSourceBackendBridge`

Expose an async source backend through the synchronous contract.

The ``arangodb`` connection (``asyncdb``/``arangoasync`` on ``aiohttp``)
is bound to the event loop it was created on, so:

- when the bridge was built while a loop was running (``loop`` is set —
  the CLI ``build``/``upsert`` pipelines, which then call the sync API
  via ``asyncio.to_thread``), coroutines are scheduled back onto *that*
  loop with ``run_coroutine_threadsafe``.  Calling the sync API directly
  from that same loop's thread would deadlock, so that raises instead;
- otherwise the coroutine runs in a **dedicated worker thread** with its
  own fresh loop.  The caller's thread is never handed to ``asyncio.run``,
  so its event-loop state (current loop, running loop) is left exactly as
  it was found.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `AsyncSourceManifestBackend` |  |  |

### Method `AsyncSourceBackendBridge.upsert`

`upsert(entry: SourceManifestEntry) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `SourceManifestEntry` |  |  |

### Method `AsyncSourceBackendBridge.upsert_many`

`upsert_many(entries: list[SourceManifestEntry]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entries` | `list[SourceManifestEntry]` |  |  |

### Method `AsyncSourceBackendBridge.list_sources`

`list_sources() -> list[SourceManifestEntry]`

Returns: `list[SourceManifestEntry]`

### Method `AsyncSourceBackendBridge.get_source`

`get_source(source_id: str) -> SourceManifestEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |

Returns: `SourceManifestEntry | None`

### Method `AsyncSourceBackendBridge.remove_source`

`remove_source(source_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |

Returns: `bool`

### Method `AsyncSourceBackendBridge.find_id_by_uri`

`find_id_by_uri(source_uri: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_uri` | `str` |  |  |

Returns: `str | None`

### Method `AsyncSourceBackendBridge.find_by_external_id`

`find_by_external_id(external_id: str) -> SourceManifestEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `external_id` | `str` |  |  |

Returns: `SourceManifestEntry | None`

### Method `AsyncSourceBackendBridge.find_by_uris`

`find_by_uris(uris: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uris` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `AsyncSourceBackendBridge.find_by_ids`

`find_by_ids(source_ids: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_ids` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `AsyncSourceBackendBridge.find_by_external_ids`

`find_by_external_ids(external_ids: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `external_ids` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `AsyncSourceBackendBridge.list_by_external_prefix`

`list_by_external_prefix(prefix: str) -> list[SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prefix` | `str` |  |  |

Returns: `list[SourceManifestEntry]`

## Class `AsyncSourceManifestBackend`

Asynchronous twin of :class:`SourceManifestBackend` (network backends).

### Method `AsyncSourceManifestBackend.upsert`

`upsert(entry: SourceManifestEntry) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `SourceManifestEntry` |  |  |

### Method `AsyncSourceManifestBackend.upsert_many`

`upsert_many(entries: list[SourceManifestEntry]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entries` | `list[SourceManifestEntry]` |  |  |

### Method `AsyncSourceManifestBackend.list_sources`

`list_sources() -> list[SourceManifestEntry]`

Returns: `list[SourceManifestEntry]`

### Method `AsyncSourceManifestBackend.get_source`

`get_source(source_id: str) -> SourceManifestEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |

Returns: `SourceManifestEntry | None`

### Method `AsyncSourceManifestBackend.remove_source`

`remove_source(source_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |

Returns: `bool`

### Method `AsyncSourceManifestBackend.find_id_by_uri`

`find_id_by_uri(source_uri: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_uri` | `str` |  |  |

Returns: `str | None`

### Method `AsyncSourceManifestBackend.find_by_external_id`

`find_by_external_id(external_id: str) -> SourceManifestEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `external_id` | `str` |  |  |

Returns: `SourceManifestEntry | None`

### Method `AsyncSourceManifestBackend.find_by_uris`

`find_by_uris(uris: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uris` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `AsyncSourceManifestBackend.find_by_ids`

`find_by_ids(source_ids: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_ids` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `AsyncSourceManifestBackend.find_by_external_ids`

`find_by_external_ids(external_ids: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `external_ids` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `AsyncSourceManifestBackend.list_by_external_prefix`

`list_by_external_prefix(prefix: str) -> list[SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prefix` | `str` |  |  |

Returns: `list[SourceManifestEntry]`

## Class `JsonSourceBackend`

JSON source-manifest backend (``.manifest.json`` in ``sources_dir``).

Operates on the owning manager's in-memory ``_manifest`` dict and
persists it through the manager's ``_save_manifest()``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `Any` |  |  |

### Method `JsonSourceBackend.upsert`

`upsert(entry: SourceManifestEntry) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `SourceManifestEntry` |  |  |

### Method `JsonSourceBackend.upsert_many`

`upsert_many(entries: list[SourceManifestEntry]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entries` | `list[SourceManifestEntry]` |  |  |

### Method `JsonSourceBackend.list_sources`

`list_sources() -> list[SourceManifestEntry]`

Returns: `list[SourceManifestEntry]`

### Method `JsonSourceBackend.get_source`

`get_source(source_id: str) -> SourceManifestEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |

Returns: `SourceManifestEntry | None`

### Method `JsonSourceBackend.remove_source`

`remove_source(source_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |

Returns: `bool`

### Method `JsonSourceBackend.find_id_by_uri`

`find_id_by_uri(source_uri: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_uri` | `str` |  |  |

Returns: `str | None`

### Method `JsonSourceBackend.find_by_external_id`

`find_by_external_id(external_id: str) -> SourceManifestEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `external_id` | `str` |  |  |

Returns: `SourceManifestEntry | None`

### Method `JsonSourceBackend.find_by_uris`

`find_by_uris(uris: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uris` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `JsonSourceBackend.find_by_ids`

`find_by_ids(source_ids: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_ids` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `JsonSourceBackend.find_by_external_ids`

`find_by_external_ids(external_ids: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `external_ids` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `JsonSourceBackend.list_by_external_prefix`

`list_by_external_prefix(prefix: str) -> list[SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prefix` | `str` |  |  |

Returns: `list[SourceManifestEntry]`

## Attribute `SourceBackendFactory`

## Class `SourceManifestBackend`

Synchronous persistence contract for source-manifest operations.

### Method `SourceManifestBackend.upsert`

`upsert(entry: SourceManifestEntry) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `SourceManifestEntry` |  |  |

### Method `SourceManifestBackend.upsert_many`

`upsert_many(entries: list[SourceManifestEntry]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entries` | `list[SourceManifestEntry]` |  |  |

### Method `SourceManifestBackend.list_sources`

`list_sources() -> list[SourceManifestEntry]`

Returns: `list[SourceManifestEntry]`

### Method `SourceManifestBackend.get_source`

`get_source(source_id: str) -> SourceManifestEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |

Returns: `SourceManifestEntry | None`

### Method `SourceManifestBackend.remove_source`

`remove_source(source_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |

Returns: `bool`

### Method `SourceManifestBackend.find_id_by_uri`

`find_id_by_uri(source_uri: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_uri` | `str` |  |  |

Returns: `str | None`

### Method `SourceManifestBackend.find_by_external_id`

`find_by_external_id(external_id: str) -> SourceManifestEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `external_id` | `str` |  |  |

Returns: `SourceManifestEntry | None`

### Method `SourceManifestBackend.find_by_uris`

`find_by_uris(uris: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uris` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `SourceManifestBackend.find_by_ids`

`find_by_ids(source_ids: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_ids` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `SourceManifestBackend.find_by_external_ids`

`find_by_external_ids(external_ids: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `external_ids` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `SourceManifestBackend.list_by_external_prefix`

`list_by_external_prefix(prefix: str) -> list[SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prefix` | `str` |  |  |

Returns: `list[SourceManifestEntry]`

## Alias `SourceManifestEntry`

Re-exported from [`parrot.knowledge.wiki.models.SourceManifestEntry`](API-Reference-parrot.knowledge.wiki.models).

## Class `SqliteSourceBackend`

SQLite source-manifest backend (the ``sources`` table of ``wiki.db``).

Fully synchronous: short-lived per-call ``sqlite3`` connections obtained
from the owning manager's ``_connect()`` / ``_write()`` helpers.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `Any` |  |  |

### Method `SqliteSourceBackend.upsert`

`upsert(entry: SourceManifestEntry) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `SourceManifestEntry` |  |  |

### Method `SqliteSourceBackend.upsert_many`

`upsert_many(entries: list[SourceManifestEntry]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entries` | `list[SourceManifestEntry]` |  |  |

### Method `SqliteSourceBackend.list_sources`

`list_sources() -> list[SourceManifestEntry]`

Returns: `list[SourceManifestEntry]`

### Method `SqliteSourceBackend.get_source`

`get_source(source_id: str) -> SourceManifestEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |

Returns: `SourceManifestEntry | None`

### Method `SqliteSourceBackend.remove_source`

`remove_source(source_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |

Returns: `bool`

### Method `SqliteSourceBackend.find_id_by_uri`

`find_id_by_uri(source_uri: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_uri` | `str` |  |  |

Returns: `str | None`

### Method `SqliteSourceBackend.find_by_external_id`

`find_by_external_id(external_id: str) -> SourceManifestEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `external_id` | `str` |  |  |

Returns: `SourceManifestEntry | None`

### Method `SqliteSourceBackend.find_by_uris`

`find_by_uris(uris: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uris` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `SqliteSourceBackend.find_by_ids`

`find_by_ids(source_ids: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_ids` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `SqliteSourceBackend.find_by_external_ids`

`find_by_external_ids(external_ids: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `external_ids` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `SqliteSourceBackend.list_by_external_prefix`

`list_by_external_prefix(prefix: str) -> list[SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prefix` | `str` |  |  |

Returns: `list[SourceManifestEntry]`

## Function `create_source_backend`

Create a source-manifest backend by registered name.

`create_source_backend(name: str, **options: Any) -> SourceManifestBackend`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registered backend name. |
| `**options` | `Any` | `{}` | Backend-specific construction options. |

Returns: `SourceManifestBackend` — The constructed source-manifest backend.

Raises:

- `ValueError` — If ``name`` is not registered.

## Function `register_source_backend`

Register a source-manifest backend factory.

`register_source_backend(name: str, factory: SourceBackendFactory) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Stable backend name used by configuration. |
| `factory` | `SourceBackendFactory` |  | Callable returning a *synchronous* implementation of the contract (wrap async backends in :class:`AsyncSourceBackendBridge`). |
