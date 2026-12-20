# parrot.handlers.studio.storage.services.catalog

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/handlers/studio/storage/services/catalog.py)

StudioSkillCatalogService (spec §2.5): partitioned catalogue + derived per-pod search index location.

## Attribute `SHARED_NAMESPACE_SUFFIX`

## Alias `StudioAssetInput`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAssetInput`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioAssetRecord`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAssetRecord`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioAssetService`

Re-exported from [`parrot.handlers.studio.storage.services.assets.StudioAssetService`](API-Reference-parrot.handlers.studio.storage.services.assets).

## Alias `StudioNotFound`

Re-exported from [`parrot.handlers.studio.storage.models.StudioNotFound`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioPartition`

Re-exported from [`parrot.handlers.studio.storage.models.StudioPartition`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioRepositories`

Re-exported from [`parrot.handlers.studio.storage.repositories.StudioRepositories`](API-Reference-parrot.handlers.studio.storage.repositories).

## Class `StudioSkillCatalogService`

The shared skills catalogue of a partition. Validates data; never decides access.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repos` | `StudioRepositories` |  |  |
| `assets` | `StudioAssetService` |  |  |

### Method `StudioSkillCatalogService.shared_index_location`

See the module-level :func:`shared_index_location`.

`shared_index_location(part: StudioPartition, org_id: str) -> tuple[str, Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `org_id` | `str` |  |  |

Returns: `tuple[str, Path]`

### Method `StudioSkillCatalogService.publish`

Insert a skill; ``StudioNameConflict`` when the name is taken in the partition (tenant NULL included).

`publish(part: StudioPartition, *, owner: str, name: str, description: str, body: str, category: str = 'general', triggers: Sequence[Any] = (), visibility: str = 'private', allowed_groups: Sequence[str] = ()) -> StudioSkillRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `owner` | `str` |  |  |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `body` | `str` |  |  |
| `category` | `str` | `'general'` |  |
| `triggers` | `Sequence[Any]` | `()` |  |
| `visibility` | `str` | `'private'` |  |
| `allowed_groups` | `Sequence[str]` | `()` |  |

Returns: `StudioSkillRecord`

### Method `StudioSkillCatalogService.update`

Update the given fields (``None`` = unchanged); ``StudioNotFound`` when absent from the partition.

`update(part: StudioPartition, skill_id: UUID, *, name: str | None = None, description: str | None = None, category: str | None = None, triggers: Sequence[Any] | None = None, body: str | None = None, status: str | None = None) -> StudioSkillRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `skill_id` | `UUID` |  |  |
| `name` | `str \| None` | `None` |  |
| `description` | `str \| None` | `None` |  |
| `category` | `str \| None` | `None` |  |
| `triggers` | `Sequence[Any] \| None` | `None` |  |
| `body` | `str \| None` | `None` |  |
| `status` | `str \| None` | `None` |  |

Returns: `StudioSkillRecord`

### Method `StudioSkillCatalogService.update_visibility`

Store the visibility the caller decided; the non-tenant partition is always ``private``.

`update_visibility(part: StudioPartition, skill_id: UUID, *, visibility: str, allowed_groups: Sequence[str]) -> StudioSkillRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `skill_id` | `UUID` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `Sequence[str]` |  |  |

Returns: `StudioSkillRecord`

### Method `StudioSkillCatalogService.delete`

Delete the skill; False when it does not exist in the partition.

`delete(part: StudioPartition, skill_id: UUID) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `skill_id` | `UUID` |  |  |

Returns: `bool`

### Method `StudioSkillCatalogService.mark_stale`

Flag (or clear) ``search_index_stale``; False when the skill does not exist.

`mark_stale(part: StudioPartition, skill_id: UUID, stale: bool = True) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `skill_id` | `UUID` |  |  |
| `stale` | `bool` | `True` |  |

Returns: `bool`

### Method `StudioSkillCatalogService.import_to_agent`

Write the skill as ``skills/<name>.md`` of the agent, under the agent lock, through the asset service.

`import_to_agent(part: StudioPartition, skill_id: UUID, agent_name: str, *, actor: str | None, guard: StudioWriteGuard) -> tuple[StudioAssetRecord, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `skill_id` | `UUID` |  |  |
| `agent_name` | `str` |  |  |
| `actor` | `str \| None` |  |  |
| `guard` | `StudioWriteGuard` |  |  |

Returns: `tuple[StudioAssetRecord, int]`

### Method `StudioSkillCatalogService.get`

The skill, or None.

`get(part: StudioPartition, skill_id: UUID) -> StudioSkillRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `skill_id` | `UUID` |  |  |

Returns: `StudioSkillRecord | None`

### Method `StudioSkillCatalogService.list`

Skills of the partition, ordered by name.

`list(part: StudioPartition, *, category: str | None = None, owner: str | None = None) -> list[StudioSkillRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `category` | `str \| None` | `None` |  |
| `owner` | `str \| None` | `None` |  |

Returns: `list[StudioSkillRecord]`

### Method `StudioSkillCatalogService.list_stale`

Skills whose derived search index needs a refresh.

`list_stale(part: StudioPartition) -> list[StudioSkillRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |

Returns: `list[StudioSkillRecord]`

## Alias `StudioSkillRecord`

Re-exported from [`parrot.handlers.studio.storage.models.StudioSkillRecord`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioWriteGuard`

Re-exported from [`parrot.handlers.studio.storage.models.StudioWriteGuard`](API-Reference-parrot.handlers.studio.storage.models).

## Attribute `logger`

## Function `shared_index_location`

Namespace and persistence directory of the DERIVED shared search index of a partition (spec §2.8).

The namespace is ``<tenant or org_id>/_shared``; the directory is
``STUDIO_RUNTIME_DIR/_shared/<tenant or ->/skills`` — never under ``AGENTS_DIR``.

`shared_index_location(part: StudioPartition, org_id: str) -> tuple[str, Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `org_id` | `str` |  |  |

Returns: `tuple[str, Path]`

## Alias `studio_runtime_dir`

Re-exported from [`parrot.handlers.studio.storage.services._common.studio_runtime_dir`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `studio_transaction`

Re-exported from [`parrot.handlers.studio.storage.repositories.studio_transaction`](API-Reference-parrot.handlers.studio.storage.repositories).

## Alias `validate_visibility`

Re-exported from [`parrot.handlers.studio.storage.services._common.validate_visibility`](API-Reference-parrot.handlers.studio.storage.services._common).
