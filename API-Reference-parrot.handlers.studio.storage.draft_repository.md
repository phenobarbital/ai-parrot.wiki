# parrot.handlers.studio.storage.draft_repository

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/handlers/studio/storage/draft_repository.py)

Agent Studio draft repository (spec §2.5): partitioned, guarded access to ``navigator.ai_agent_drafts``.

## Alias `NAVIGATOR_SCHEMA`

Re-exported from [`parrot.handlers.studio.storage.repositories.NAVIGATOR_SCHEMA`](API-Reference-parrot.handlers.studio.storage.repositories).

## Alias `StudioAgentBundle`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentBundle`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioAgentHead`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentHead`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioDraftRecord`

Re-exported from [`parrot.handlers.studio.storage.models.StudioDraftRecord`](API-Reference-parrot.handlers.studio.storage.models).

## Class `StudioDraftRepository`

Partitioned access to navigator.ai_agent_drafts; ``definition`` holds a ``StudioAgentBundle`` dump.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |

### Method `StudioDraftRepository.get`

The draft ``name`` of the partition, or None. Pass ``conn`` to read inside an open transaction.

`get(part: StudioPartition, name: str, *, conn: Any | None = None) -> StudioDraftRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `conn` | `Any \| None` | `None` |  |

Returns: `StudioDraftRecord | None`

### Method `StudioDraftRepository.list`

Every draft of the partition (optionally one owner's), ordered by name.

`list(part: StudioPartition, *, owner: str | None = None) -> list[StudioDraftRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `owner` | `str \| None` | `None` |  |

Returns: `list[StudioDraftRecord]`

### Method `StudioDraftRepository.lock`

FOR UPDATE + guard (NotFound → VersionConflict → StaleAuthorization). ``agent_id`` carries the draft id.

`lock(conn: Any, part: StudioPartition, name: str, guard: StudioWriteGuard) -> StudioAgentHead`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `guard` | `StudioWriteGuard` |  |  |

Returns: `StudioAgentHead`

### Method `StudioDraftRepository.insert`

Insert a draft; ``StudioNameConflict`` on either unique index.

`insert(conn: Any, part: StudioPartition, *, name: str, owner: str, bundle: StudioAgentBundle, visibility: str, allowed_groups: Sequence[str], validation: dict | None = None) -> StudioDraftRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `owner` | `str` |  |  |
| `bundle` | `StudioAgentBundle` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `Sequence[str]` |  |  |
| `validation` | `dict \| None` | `None` |  |

Returns: `StudioDraftRecord`

### Method `StudioDraftRepository.update_bundle`

Replace the bundle (and the validation report when given).

`update_bundle(conn: Any, part: StudioPartition, name: str, bundle: StudioAgentBundle, *, validation: dict | None = None) -> StudioDraftRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `bundle` | `StudioAgentBundle` |  |  |
| `validation` | `dict \| None` | `None` |  |

Returns: `StudioDraftRecord`

### Method `StudioDraftRepository.set_status`

Set the status; ``activated_agent_id`` is stamped when given and otherwise left unchanged.

`set_status(conn: Any, part: StudioPartition, name: str, status: str, *, activated_agent_id: UUID | None = None) -> StudioDraftRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `status` | `str` |  |  |
| `activated_agent_id` | `UUID \| None` | `None` |  |

Returns: `StudioDraftRecord`

### Method `StudioDraftRepository.update_visibility`

Replace visibility and allowed groups.

`update_visibility(conn: Any, part: StudioPartition, name: str, *, visibility: str, allowed_groups: Sequence[str]) -> StudioDraftRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `Sequence[str]` |  |  |

Returns: `StudioDraftRecord`

### Method `StudioDraftRepository.delete`

Delete the draft; True when it existed.

`delete(conn: Any, part: StudioPartition, name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |

Returns: `bool`

## Alias `StudioNotFound`

Re-exported from [`parrot.handlers.studio.storage.models.StudioNotFound`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioPartition`

Re-exported from [`parrot.handlers.studio.storage.models.StudioPartition`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioWriteGuard`

Re-exported from [`parrot.handlers.studio.storage.models.StudioWriteGuard`](API-Reference-parrot.handlers.studio.storage.models).
