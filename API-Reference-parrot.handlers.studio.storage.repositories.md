# parrot.handlers.studio.storage.repositories

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/handlers/studio/storage/repositories.py)

Agent Studio repositories (spec §2.5/§2.5a). Raw parametrised SQL over the host asyncdb pool.

## Attribute `NAVIGATOR_SCHEMA`

## Alias `StudioAgentDefinition`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentDefinition`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioAgentHead`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentHead`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioAgentRecord`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentRecord`](API-Reference-parrot.handlers.studio.storage.models).

## Class `StudioAgentRepository`

Partitioned access to navigator.ai_agents (spec §2.5). Never encodes access policy.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |

### Method `StudioAgentRepository.get`

The agent ``name`` of the partition, or None. Pass ``conn`` to read inside an open transaction.

`get(part: StudioPartition, name: str, *, conn: Any | None = None) -> StudioAgentRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `conn` | `Any \| None` | `None` |  |

Returns: `StudioAgentRecord | None`

### Method `StudioAgentRepository.get_version`

Revalidation query (§2.6): id, version and status, no row lock.

`get_version(part: StudioPartition, name: str) -> StudioAgentHead | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |

Returns: `StudioAgentHead | None`

### Method `StudioAgentRepository.load_snapshot`

ONE statement: row + json_agg(assets incl. content) + json_agg(tooling ORDER BY kind, position).

`load_snapshot(part: StudioPartition, name: str) -> StudioAgentSnapshot | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |

Returns: `StudioAgentSnapshot | None`

### Method `StudioAgentRepository.list`

Every agent of the partition (optionally one owner's), ordered by name.

`list(part: StudioPartition, *, owner: str | None = None) -> list[StudioAgentRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `owner` | `str \| None` | `None` |  |

Returns: `list[StudioAgentRecord]`

### Method `StudioAgentRepository.lock`

SELECT … FOR UPDATE, then NotFound → VersionConflict → StaleAuthorization (§2.5a order).

`lock(conn: Any, part: StudioPartition, name: str, guard: StudioWriteGuard) -> StudioAgentHead`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `guard` | `StudioWriteGuard` |  |  |

Returns: `StudioAgentHead`

### Method `StudioAgentRepository.insert`

Insert an agent; ``StudioNameConflict`` on either unique index.

`insert(conn: Any, part: StudioPartition, *, name: str, owner: str, definition: StudioAgentDefinition, visibility: str, allowed_groups: Sequence[str]) -> StudioAgentRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `owner` | `str` |  |  |
| `definition` | `StudioAgentDefinition` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `Sequence[str]` |  |  |

Returns: `StudioAgentRecord`

### Method `StudioAgentRepository.update_definition`

Replace the stored definition.

`update_definition(conn: Any, part: StudioPartition, name: str, definition: StudioAgentDefinition) -> StudioAgentRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `definition` | `StudioAgentDefinition` |  |  |

Returns: `StudioAgentRecord`

### Method `StudioAgentRepository.update_visibility`

Replace visibility and allowed groups.

`update_visibility(conn: Any, part: StudioPartition, name: str, *, visibility: str, allowed_groups: Sequence[str]) -> StudioAgentRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `Sequence[str]` |  |  |

Returns: `StudioAgentRecord`

### Method `StudioAgentRepository.set_status`

Set ``active`` / ``disabled``.

`set_status(conn: Any, part: StudioPartition, name: str, status: str) -> StudioAgentRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `status` | `str` |  |  |

Returns: `StudioAgentRecord`

### Method `StudioAgentRepository.delete`

Delete (cascading) and return what was deleted, or None when there was no such agent.

`delete(conn: Any, part: StudioPartition, name: str) -> StudioAgentSnapshot | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |

Returns: `StudioAgentSnapshot | None`

## Alias `StudioAgentSnapshot`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentSnapshot`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioAssetInput`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAssetInput`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioAssetRecord`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAssetRecord`](API-Reference-parrot.handlers.studio.storage.models).

## Class `StudioAssetRepository`

Assets of an agent. Partitioned reads join ``ai_agents``; writes take an ``agent_id`` from ``lock()``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |

### Method `StudioAssetRepository.list`

Assets of the agent (content omitted: ``content=None``), ordered by (kind, name).

`list(part: StudioPartition, agent_name: str, kind: str | None = None) -> list[StudioAssetRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `agent_name` | `str` |  |  |
| `kind` | `str \| None` | `None` |  |

Returns: `list[StudioAssetRecord]`

### Method `StudioAssetRepository.get`

One asset including its content, or None. Pass ``conn`` to read inside an open transaction.

`get(part: StudioPartition, agent_name: str, kind: str, name: str, *, conn: Any | None = None) -> StudioAssetRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `agent_name` | `str` |  |  |
| `kind` | `str` |  |  |
| `name` | `str` |  |  |
| `conn` | `Any \| None` | `None` |  |

Returns: `StudioAssetRecord | None`

### Method `StudioAssetRepository.total_size`

Sum of the agent's asset sizes (call under the agent lock: quota).

`total_size(conn: Any, agent_id: UUID) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `agent_id` | `UUID` |  |  |

Returns: `int`

### Method `StudioAssetRepository.put`

Upsert one asset; ``size`` is computed in SQL so it always matches the CHECK.

`put(conn: Any, agent_id: UUID, asset: StudioAssetInput, *, sha256: str) -> StudioAssetRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `agent_id` | `UUID` |  |  |
| `asset` | `StudioAssetInput` |  |  |
| `sha256` | `str` |  |  |

Returns: `StudioAssetRecord`

### Method `StudioAssetRepository.delete`

Delete one asset; True when it existed.

`delete(conn: Any, agent_id: UUID, kind: str, name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `agent_id` | `UUID` |  |  |
| `kind` | `str` |  |  |
| `name` | `str` |  |  |

Returns: `bool`

### Method `StudioAssetRepository.replace_all`

Replace every asset of the agent with exactly ``assets`` (atomic within the caller's transaction).

`replace_all(conn: Any, agent_id: UUID, assets: Sequence[StudioAssetInput]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `agent_id` | `UUID` |  |  |
| `assets` | `Sequence[StudioAssetInput]` |  |  |

## Alias `StudioDraftRepository`

Re-exported from [`parrot.handlers.studio.storage.draft_repository.StudioDraftRepository`](API-Reference-parrot.handlers.studio.storage.draft_repository).

## Alias `StudioNameConflict`

Re-exported from [`parrot.handlers.studio.storage.models.StudioNameConflict`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioNotFound`

Re-exported from [`parrot.handlers.studio.storage.models.StudioNotFound`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioPartition`

Re-exported from [`parrot.handlers.studio.storage.models.StudioPartition`](API-Reference-parrot.handlers.studio.storage.models).

## Class `StudioRepositories`

The five repositories sharing one pool.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |
| `agents` | `StudioAgentRepository` |  |  |
| `assets` | `StudioAssetRepository` |  |  |
| `tooling` | `StudioToolingRepository` |  |  |
| `drafts` | `'StudioDraftRepository'` |  |  |
| `skills` | `'StudioSkillCatalogRepository'` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |
| `agents` | `StudioAgentRepository` |  |  |
| `assets` | `StudioAssetRepository` |  |  |
| `tooling` | `StudioToolingRepository` |  |  |
| `drafts` | `'StudioDraftRepository'` |  |  |
| `skills` | `'StudioSkillCatalogRepository'` |  |  |

## Alias `StudioSkillCatalogRepository`

Re-exported from [`parrot.handlers.studio.storage.catalog_repository.StudioSkillCatalogRepository`](API-Reference-parrot.handlers.studio.storage.catalog_repository).

## Alias `StudioStorageError`

Re-exported from [`parrot.handlers.studio.storage.models.StudioStorageError`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioToolingRecord`

Re-exported from [`parrot.handlers.studio.storage.models.StudioToolingRecord`](API-Reference-parrot.handlers.studio.storage.models).

## Class `StudioToolingRepository`

Tooling (toolkits and MCP servers) of an agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |

### Method `StudioToolingRepository.list`

Tooling rows of the agent ordered by (kind, position).

`list(part: StudioPartition, agent_name: str) -> list[StudioToolingRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `agent_name` | `str` |  |  |

Returns: `list[StudioToolingRecord]`

### Method `StudioToolingRepository.list_locked`

Tooling rows read inside the caller's transaction, locked in (kind, slug) order.

`list_locked(conn: Any, agent_id: UUID) -> list[StudioToolingRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `agent_id` | `UUID` |  |  |

Returns: `list[StudioToolingRecord]`

### Method `StudioToolingRepository.replace`

Replace every tooling row with exactly the given ones; ``position`` is the list index.

`replace(conn: Any, agent_id: UUID, *, toolkits: Sequence[StudioToolingRecord], mcp_servers: Sequence[StudioToolingRecord]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `agent_id` | `UUID` |  |  |
| `toolkits` | `Sequence[StudioToolingRecord]` |  |  |
| `mcp_servers` | `Sequence[StudioToolingRecord]` |  |  |

## Alias `StudioWriteGuard`

Re-exported from [`parrot.handlers.studio.storage.models.StudioWriteGuard`](API-Reference-parrot.handlers.studio.storage.models).

## Function `build_studio_repositories`

Build every repository over ``pool`` (the host's ``app["database"]``).

`build_studio_repositories(pool: Any) -> StudioRepositories`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |

Returns: `StudioRepositories`

## Attribute `logger`

## Function `studio_transaction`

The ONLY way repositories open a transaction (asyncdb pg: transaction()/commit()/rollback()).

`studio_transaction(pool: Any) -> AsyncIterator[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |

Returns: `AsyncIterator[Any]`
