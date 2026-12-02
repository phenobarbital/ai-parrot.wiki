# parrot.handlers.crew.definition_storage

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/handlers/crew/definition_storage.py)

Authoritative crew definition routing and migration results.

## Alias `CrewDefinition`

Re-exported from [`parrot.handlers.crew.models.CrewDefinition`](API-Reference-parrot.handlers.crew.models).

## Class `CrewDefinitionStorage`

Route crews to an immutable configured primary store.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis` | `CrewRedis` |  | Legacy Redis definition store. |
| `postgres` | `CrewPostgres \| None` | `None` | Configured authoritative store, when PostgreSQL mode is enabled. |
| `migration` | `bool` | `False` | Reserved migration feature flag. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `postgres_active` | `bool` | Return last observed Postgres health, not a routing decision. |

### Method `CrewDefinitionStorage.initialize`

Probe configured stores and log startup failures without changing routing.

`initialize() -> CrewMigrationReport | None`

Returns: `CrewMigrationReport | None`

### Method `CrewDefinitionStorage.migrate_from_redis`

Copy, verify and conditionally clean sources under one session advisory lock.

`migrate_from_redis(*, dry_run: bool = False) -> CrewMigrationReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dry_run` | `bool` | `False` |  |

Returns: `CrewMigrationReport`

### Method `CrewDefinitionStorage.resolve_for_delete`

Resolve active, deleted, or absent crews by name then ID.

`resolve_for_delete(identifier: str, tenant: str | None = None) -> CrewDeletionResolution`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `identifier` | `str` |  | Crew name or ID. |
| `tenant` | `str \| None` | `None` | Optional tenant identifier. |

Returns: `CrewDeletionResolution` — Typed deletion state and the stored definition when decodable.

### Method `CrewDefinitionStorage.tombstone_resolution`

Tombstone a resolved row whose definition cannot be decoded.

`tombstone_resolution(resolution: CrewDeletionResolution) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resolution` | `CrewDeletionResolution` |  | Active resolution carrying the stored identity but no definition. |

Returns: `bool` — ``True`` once the tombstone is committed.

Raises:

- `CrewStorageUnavailable` — If storage is unavailable or the resolution has no identity.
- `CrewStorageConflict` — If the row no longer has the resolved identity.

### Method `CrewDefinitionStorage.create_crew`

Create a crew without replacing an existing live definition.

`create_crew(crew: CrewDefinition) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `crew` | `CrewDefinition` |  | Definition to create. |

Returns: `bool` — ``True`` when created.

Raises:

- `CrewStorageConflict` — If a live crew already holds the name or the ID collides.
- `CrewStorageUnavailable` — If the configured store cannot persist it.

### Method `CrewDefinitionStorage.delete_crew`

Commit an authoritative tombstone before best-effort Redis cleanup.

`delete_crew(crew: CrewDefinition) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `crew` | `CrewDefinition` |  |  |

Returns: `bool`

### Method `CrewDefinitionStorage.ping`

Return configured primary health without substituting another backend.

`ping() -> bool`

Returns: `bool`

### Method `CrewDefinitionStorage.close`

Close both configured stores without leaking resources.

`close() -> None`

### Method `CrewDefinitionStorage.save_crew`

Write only the configured primary store.

`save_crew(crew: CrewDefinition) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `crew` | `CrewDefinition` |  |  |

Returns: `bool`

### Method `CrewDefinitionStorage.load_crew`

Load by name with both authoritative identities guarding fallback.

`load_crew(name: str, tenant: str | None = None) -> CrewDefinition | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `tenant` | `str \| None` | `None` |  |

Returns: `CrewDefinition | None`

### Method `CrewDefinitionStorage.load_crew_by_id`

Load by ID while rejecting stale aliases and tombstones.

`load_crew_by_id(crew_id: str, tenant: str | None = None) -> CrewDefinition | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `crew_id` | `str` |  |  |
| `tenant` | `str \| None` | `None` |  |

Returns: `CrewDefinition | None`

### Method `CrewDefinitionStorage.list_all_crews`

List a complete union of active Postgres and unreserved Redis crews.

`list_all_crews() -> list[dict[str, str]]`

Returns: `list[dict[str, str]]`

### Method `CrewDefinitionStorage.get_all_crews`

Return a complete union of validated crew definitions.

`get_all_crews(tenant: str | None = None) -> list[CrewDefinition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str \| None` | `None` |  |

Returns: `list[CrewDefinition]`

## Class `CrewDeletionResolution`

Tombstone-aware result used for idempotent manager removal.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `Literal['active', 'deleted', 'absent']` |  |  |
| `definition` | `CrewDefinition \| None` | `None` |  |
| `tenant` | `str \| None` | `None` |  |
| `name` | `str \| None` | `None` |  |
| `crew_id` | `str \| None` | `None` |  |

## Class `CrewMigrationReport`

Per-sweep outcomes; tenant:name keys and predicted outcomes in dry runs.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dry_run` | `bool` | `False` |  |
| `lock_acquired` | `bool` | `True` |  |
| `skipped_reason` | `str \| None` | `None` |  |
| `migrated` | `list[str]` |  |  |
| `already_present` | `list[str]` |  |  |
| `deleted_sources` | `list[str]` |  |  |
| `conflicts` | `list[str]` |  |  |
| `failed` | `dict[str, str]` |  |  |
| `redis_cleanup_failed` | `list[str]` |  |  |

## Alias `CrewPostgres`

Re-exported from [`parrot.handlers.crew.postgres_persistence.CrewPostgres`](API-Reference-parrot.handlers.crew.postgres_persistence).

## Alias `CrewRedis`

Re-exported from [`parrot.handlers.crew.redis_persistence.CrewRedis`](API-Reference-parrot.handlers.crew.redis_persistence).

## Alias `CrewRedisCleanupResult`

Re-exported from [`parrot.handlers.crew.redis_persistence.CrewRedisCleanupResult`](API-Reference-parrot.handlers.crew.redis_persistence).

## Class `CrewStorageConflict`

An authoritative identity conflicts with the requested mutation.

## Class `CrewStorageUnavailable`

A required storage operation failed without a trustworthy answer.
