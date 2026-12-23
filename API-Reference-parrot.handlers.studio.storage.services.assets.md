# parrot.handlers.studio.storage.services.assets

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/studio/storage/services/assets.py)

StudioAssetService (spec §2.5): text assets in Postgres with per-file caps and a per-agent quota.

## Alias `StudioAgentAssetsQuota`

Re-exported from [`parrot.handlers.studio.storage.services._common.StudioAgentAssetsQuota`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `StudioAssetInput`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAssetInput`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioAssetRecord`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAssetRecord`](API-Reference-parrot.handlers.studio.storage.models).

## Class `StudioAssetService`

Asset files of a Studio agent. Every write: lock → gate(current tooling) → quota under the lock → write.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repos` | `StudioRepositories` |  |  |
| `limits` | `StudioLimits` |  |  |
| `tooling_gate` | `StudioToolingGate` |  |  |

### Method `StudioAssetService.put`

Validate, then write one asset; returns the stored record and the agent's post-write version.

`put(part: StudioPartition, agent_name: str, asset: StudioAssetInput, *, actor: str | None, guard: StudioWriteGuard) -> tuple[StudioAssetRecord, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `agent_name` | `str` |  |  |
| `asset` | `StudioAssetInput` |  |  |
| `actor` | `str \| None` |  |  |
| `guard` | `StudioWriteGuard` |  |  |

Returns: `tuple[StudioAssetRecord, int]`

### Method `StudioAssetService.delete`

Delete one asset; returns (existed, post-write version).

`delete(part: StudioPartition, agent_name: str, kind: str, name: str, *, actor: str | None, guard: StudioWriteGuard) -> tuple[bool, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `agent_name` | `str` |  |  |
| `kind` | `str` |  |  |
| `name` | `str` |  |  |
| `actor` | `str \| None` |  |  |
| `guard` | `StudioWriteGuard` |  |  |

Returns: `tuple[bool, int]`

### Method `StudioAssetService.get`

One asset including its content, or None.

`get(part: StudioPartition, agent_name: str, kind: str, name: str) -> StudioAssetRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `agent_name` | `str` |  |  |
| `kind` | `str` |  |  |
| `name` | `str` |  |  |

Returns: `StudioAssetRecord | None`

### Method `StudioAssetService.list`

Assets of the agent (content omitted), ordered by (kind, name).

`list(part: StudioPartition, agent_name: str, kind: str | None = None) -> list[StudioAssetRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `agent_name` | `str` |  |  |
| `kind` | `str \| None` | `None` |  |

Returns: `list[StudioAssetRecord]`

## Alias `StudioLimits`

Re-exported from [`parrot.handlers.studio.storage.services._common.StudioLimits`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `StudioPartition`

Re-exported from [`parrot.handlers.studio.storage.models.StudioPartition`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioRepositories`

Re-exported from [`parrot.handlers.studio.storage.repositories.StudioRepositories`](API-Reference-parrot.handlers.studio.storage.repositories).

## Alias `StudioToolingGate`

Re-exported from [`parrot.handlers.studio.storage.services._common.StudioToolingGate`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `StudioWriteGuard`

Re-exported from [`parrot.handlers.studio.storage.models.StudioWriteGuard`](API-Reference-parrot.handlers.studio.storage.models).

## Attribute `logger`

## Alias `normalized_tooling_for`

Re-exported from [`parrot.handlers.studio.storage.services._common.normalized_tooling_for`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `studio_transaction`

Re-exported from [`parrot.handlers.studio.storage.repositories.studio_transaction`](API-Reference-parrot.handlers.studio.storage.repositories).

## Alias `validate_asset_input`

Re-exported from [`parrot.handlers.studio.storage.services._common.validate_asset_input`](API-Reference-parrot.handlers.studio.storage.services._common).
