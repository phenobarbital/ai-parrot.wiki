# parrot.handlers.studio.storage.catalog_repository

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/handlers/studio/storage/catalog_repository.py)

Agent Studio skills-catalogue repository (spec §2.5): partitioned access to ``navigator.ai_skills_catalog``.

Catalogue writes never take a client ``expected_version`` (spec §2.9). The table has no version trigger, so every
write bumps ``version`` and ``updated_at`` here.

## Alias `NAVIGATOR_SCHEMA`

Re-exported from [`parrot.handlers.studio.storage.repositories.NAVIGATOR_SCHEMA`](API-Reference-parrot.handlers.studio.storage.repositories).

## Alias `StudioPartition`

Re-exported from [`parrot.handlers.studio.storage.models.StudioPartition`](API-Reference-parrot.handlers.studio.storage.models).

## Class `StudioSkillCatalogRepository`

Partitioned CRUD over the skills catalogue (no ``StudioWriteGuard``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |

### Method `StudioSkillCatalogRepository.get`

The skill ``skill_id`` of the partition, or None.

`get(part: StudioPartition, skill_id: UUID) -> StudioSkillRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `skill_id` | `UUID` |  |  |

Returns: `StudioSkillRecord | None`

### Method `StudioSkillCatalogRepository.get_by_name`

The skill called ``name`` in the partition, or None.

`get_by_name(part: StudioPartition, name: str) -> StudioSkillRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |

Returns: `StudioSkillRecord | None`

### Method `StudioSkillCatalogRepository.list`

Skills of the partition, optionally filtered, ordered by name.

`list(part: StudioPartition, *, category: str | None = None, owner: str | None = None) -> list[StudioSkillRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `category` | `str \| None` | `None` |  |
| `owner` | `str \| None` | `None` |  |

Returns: `list[StudioSkillRecord]`

### Method `StudioSkillCatalogRepository.insert`

Insert a skill; ``StudioNameConflict`` on either unique index. ``skill_id`` defaults to a new UUID.

`insert(conn: Any, part: StudioPartition, *, owner: str, name: str, description: str, body: str, category: str = 'general', triggers: Sequence[Any] = (), visibility: str = 'private', allowed_groups: Sequence[str] = (), skill_id: UUID | None = None) -> StudioSkillRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `owner` | `str` |  |  |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `body` | `str` |  |  |
| `category` | `str` | `'general'` |  |
| `triggers` | `Sequence[Any]` | `()` |  |
| `visibility` | `str` | `'private'` |  |
| `allowed_groups` | `Sequence[str]` | `()` |  |
| `skill_id` | `UUID \| None` | `None` |  |

Returns: `StudioSkillRecord`

### Method `StudioSkillCatalogRepository.update`

Update the given fields (None = unchanged); returns the new record, or None when absent.

`update(conn: Any, part: StudioPartition, skill_id: UUID, *, name: str | None = None, description: str | None = None, category: str | None = None, triggers: Sequence[Any] | None = None, body: str | None = None, status: str | None = None) -> StudioSkillRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `skill_id` | `UUID` |  |  |
| `name` | `str \| None` | `None` |  |
| `description` | `str \| None` | `None` |  |
| `category` | `str \| None` | `None` |  |
| `triggers` | `Sequence[Any] \| None` | `None` |  |
| `body` | `str \| None` | `None` |  |
| `status` | `str \| None` | `None` |  |

Returns: `StudioSkillRecord | None`

### Method `StudioSkillCatalogRepository.update_visibility`

Replace visibility and allowed groups; None when absent.

`update_visibility(conn: Any, part: StudioPartition, skill_id: UUID, *, visibility: str, allowed_groups: Sequence[str]) -> StudioSkillRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `skill_id` | `UUID` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `Sequence[str]` |  |  |

Returns: `StudioSkillRecord | None`

### Method `StudioSkillCatalogRepository.delete`

Delete the skill; True when it existed.

`delete(conn: Any, part: StudioPartition, skill_id: UUID) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `skill_id` | `UUID` |  |  |

Returns: `bool`

### Method `StudioSkillCatalogRepository.mark_stale`

Set ``search_index_stale``; True when the skill exists. Does not bump ``version``.

`mark_stale(conn: Any, part: StudioPartition, skill_id: UUID, stale: bool = True) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `skill_id` | `UUID` |  |  |
| `stale` | `bool` | `True` |  |

Returns: `bool`

### Method `StudioSkillCatalogRepository.list_stale`

Skills of the partition whose search index needs a refresh.

`list_stale(part: StudioPartition) -> list[StudioSkillRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |

Returns: `list[StudioSkillRecord]`

## Alias `StudioSkillRecord`

Re-exported from [`parrot.handlers.studio.storage.models.StudioSkillRecord`](API-Reference-parrot.handlers.studio.storage.models).
