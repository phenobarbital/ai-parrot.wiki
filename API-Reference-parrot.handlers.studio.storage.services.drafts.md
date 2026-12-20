# parrot.handlers.studio.storage.services.drafts

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/handlers/studio/storage/services/drafts.py)

StudioDraftService (spec §2.5, §2.5a): declarative drafts and atomic activation.

## Alias `StudioAgentBundle`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentBundle`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioAgentRecord`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentRecord`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioAgentService`

Re-exported from [`parrot.handlers.studio.storage.services.agents.StudioAgentService`](API-Reference-parrot.handlers.studio.storage.services.agents).

## Alias `StudioDraftRecord`

Re-exported from [`parrot.handlers.studio.storage.models.StudioDraftRecord`](API-Reference-parrot.handlers.studio.storage.models).

## Class `StudioDraftService`

Declarative drafts of a partition. Validates data; never decides access.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repos` | `StudioRepositories` |  |  |
| `agents` | `StudioAgentService` |  |  |
| `tooling_gate` | `StudioToolingGate` |  |  |

### Method `StudioDraftService.python_drafts_allowed`

``part.tenant is None`` and ``STUDIO_PYTHON_DRAFTS`` is true. The single decision point.

`python_drafts_allowed(part: StudioPartition) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |

Returns: `bool`

### Method `StudioDraftService.save_bundle`

Create the draft ``bundle.name`` or replace its bundle (guarded). Validated and gated (``write``) first.

`save_bundle(part: StudioPartition, *, owner: str, bundle: StudioAgentBundle, visibility: str = 'private', allowed_groups: Sequence[str] = (), guard: StudioWriteGuard = _NO_GUARD) -> StudioDraftRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `owner` | `str` |  |  |
| `bundle` | `StudioAgentBundle` |  |  |
| `visibility` | `str` | `'private'` |  |
| `allowed_groups` | `Sequence[str]` | `()` |  |
| `guard` | `StudioWriteGuard` | `_NO_GUARD` |  |

Returns: `StudioDraftRecord`

### Method `StudioDraftService.update_visibility`

Lock under the guard, then store the visibility the caller decided.

`update_visibility(part: StudioPartition, name: str, *, visibility: str, allowed_groups: Sequence[str], guard: StudioWriteGuard = _NO_GUARD) -> StudioDraftRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `Sequence[str]` |  |  |
| `guard` | `StudioWriteGuard` | `_NO_GUARD` |  |

Returns: `StudioDraftRecord`

### Method `StudioDraftService.delete`

Delete the draft under the guard; False when it does not exist.

`delete(part: StudioPartition, name: str, *, guard: StudioWriteGuard = _NO_GUARD) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `guard` | `StudioWriteGuard` | `_NO_GUARD` |  |

Returns: `bool`

### Method `StudioDraftService.activate`

One transaction over draft + agent: lock draft → validate/gate → insert or replace → mark activated.

`activate(part: StudioPartition, name: str, *, owner: str, replace: bool = False, guard: StudioWriteGuard = _NO_GUARD, target_guard: StudioWriteGuard | None = None) -> StudioAgentRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `owner` | `str` |  |  |
| `replace` | `bool` | `False` |  |
| `guard` | `StudioWriteGuard` | `_NO_GUARD` |  |
| `target_guard` | `StudioWriteGuard \| None` | `None` |  |

Returns: `StudioAgentRecord`

### Method `StudioDraftService.get`

The draft, or None.

`get(part: StudioPartition, name: str) -> StudioDraftRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |

Returns: `StudioDraftRecord | None`

### Method `StudioDraftService.list`

Drafts of the partition (optionally one owner's).

`list(part: StudioPartition, *, owner: str | None = None) -> list[StudioDraftRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `owner` | `str \| None` | `None` |  |

Returns: `list[StudioDraftRecord]`

## Alias `StudioNotFound`

Re-exported from [`parrot.handlers.studio.storage.models.StudioNotFound`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioPartition`

Re-exported from [`parrot.handlers.studio.storage.models.StudioPartition`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioRepositories`

Re-exported from [`parrot.handlers.studio.storage.repositories.StudioRepositories`](API-Reference-parrot.handlers.studio.storage.repositories).

## Alias `StudioToolingGate`

Re-exported from [`parrot.handlers.studio.storage.services._common.StudioToolingGate`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `StudioToolingRecord`

Re-exported from [`parrot.handlers.studio.storage.models.StudioToolingRecord`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioVersionConflict`

Re-exported from [`parrot.handlers.studio.storage.models.StudioVersionConflict`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioWriteGuard`

Re-exported from [`parrot.handlers.studio.storage.models.StudioWriteGuard`](API-Reference-parrot.handlers.studio.storage.models).

## Attribute `logger`

## Alias `studio_transaction`

Re-exported from [`parrot.handlers.studio.storage.repositories.studio_transaction`](API-Reference-parrot.handlers.studio.storage.repositories).

## Alias `validate_visibility`

Re-exported from [`parrot.handlers.studio.storage.services._common.validate_visibility`](API-Reference-parrot.handlers.studio.storage.services._common).
