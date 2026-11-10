# parrot.handlers.studio.storage.backend

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/studio/storage/backend.py)

Studio storage backend selection (spec §2.2, §2.7a).

## Attribute `STUDIO_STORAGE_APP_KEY`

## Alias `StudioPartition`

Re-exported from [`parrot.handlers.studio.storage.models.StudioPartition`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioRepositories`

Re-exported from [`parrot.handlers.studio.storage.repositories.StudioRepositories`](API-Reference-parrot.handlers.studio.storage.repositories).

## Class `StudioStorage`

The resolved backend. ``reason`` is logged, never returned to clients.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `Literal['database', 'filesystem', 'unavailable']` |  |  |
| `reason` | `str \| None` | `None` |  |
| `repos` | `StudioRepositories \| None` | `None` |  |
| `app` | `Any` | `None` |  |
| `_services` | `Any` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `Literal['database', 'filesystem', 'unavailable']` |  |  |
| `reason` | `str \| None` | `None` |  |
| `repos` | `StudioRepositories \| None` | `None` |  |
| `app` | `Any` | `field(default=None, repr=False)` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `services` | `Any` | Lazily built service container (database backend only). |

### Method `StudioStorage.require_for`

Raise ``StudioStorageUnavailable`` when this partition cannot be served by the backend.

`require_for(part: StudioPartition) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |

## Class `StudioStorageMisconfigured`

A ``*_STORE=postgres`` switch is on but the Studio backend is not ``database`` (fail closed at startup).

## Alias `StudioStorageUnavailable`

Re-exported from [`parrot.handlers.studio.storage.models.StudioStorageUnavailable`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `build_studio_repositories`

Re-exported from [`parrot.handlers.studio.storage.repositories.build_studio_repositories`](API-Reference-parrot.handlers.studio.storage.repositories).

## Function `ensure_studio_storage`

Idempotent, lock-guarded, memoised on ``app[STUDIO_STORAGE_APP_KEY]``; runs the §2.2 probe once.

`ensure_studio_storage(app: web.Application) -> StudioStorage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |

Returns: `StudioStorage`

## Function `install_studio_storage_cleanup`

Install :func:`release_studio_stores` once per app. Called by ``add_studio_runtime_hooks`` (BotManager
``setup()`` / ``setup_registry_only()``) and ``setup_studio_routes``, which is also what runs the startup resolve.

`install_studio_storage_cleanup(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |

## Attribute `logger`

## Alias `migrate`

Re-exported from [`parrot.handlers.studio.storage.migrate`](API-Reference-parrot.handlers.studio.storage).

## Function `release_studio_stores`

``on_cleanup``: drop this app's process-global store registrations (only those still pointing at its stores).

`release_studio_stores(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |

## Function `resolve_studio_storage`

``on_startup`` wrapper.

`resolve_studio_storage(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |
