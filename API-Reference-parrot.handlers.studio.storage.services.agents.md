# parrot.handlers.studio.storage.services.agents

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/studio/storage/services/agents.py)

StudioAgentService (spec §2.5). Validates data; never decides access.

## Alias `AgentMCPServerSpec`

Re-exported from [`parrot.tools.spec.AgentMCPServerSpec`](API-Reference-parrot.tools.spec).

## Attribute `MAX_NAME_LENGTH`

## Alias `NormalizedTooling`

Re-exported from [`parrot.tools.spec.NormalizedTooling`](API-Reference-parrot.tools.spec).

## Alias `StudioAgentAssetsQuota`

Re-exported from [`parrot.handlers.studio.storage.services._common.StudioAgentAssetsQuota`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `StudioAgentBundle`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentBundle`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioAgentDefinition`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentDefinition`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioAgentHead`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentHead`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioAgentPatch`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentPatch`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioAgentRecord`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentRecord`](API-Reference-parrot.handlers.studio.storage.models).

## Class `StudioAgentService`

Agents of a partition. Create and activation share ``_insert_with_children``/``_replace_children``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repos` | `StudioRepositories` |  |  |
| `limits` | `StudioLimits` |  |  |
| `class_allowlist` | `StudioClassAllowlist` |  |  |
| `tooling` | `StudioToolingService` |  |  |
| `tooling_gate` | `StudioToolingGate` |  |  |

### Method `StudioAgentService.validate_new`

Everything ``create`` checks before the first write; returns the FINAL normalised tooling (gated).

`validate_new(part: StudioPartition, *, name: str, owner: str, definition: StudioAgentDefinition, visibility: str, allowed_groups: Sequence[str], toolkits: Sequence[ToolkitSpec], mcp_servers: Sequence[AgentMCPServerSpec], assets: Sequence[StudioAssetInput], phase: str = 'write') -> NormalizedTooling`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `owner` | `str` |  |  |
| `definition` | `StudioAgentDefinition` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `Sequence[str]` |  |  |
| `toolkits` | `Sequence[ToolkitSpec]` |  |  |
| `mcp_servers` | `Sequence[AgentMCPServerSpec]` |  |  |
| `assets` | `Sequence[StudioAssetInput]` |  |  |
| `phase` | `str` | `'write'` |  |

Returns: `NormalizedTooling`

### Method `StudioAgentService.validate_assets`

Per-asset rules, no duplicates, and the per-agent quota over the whole set.

`validate_assets(assets: Sequence[StudioAssetInput]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `assets` | `Sequence[StudioAssetInput]` |  |  |

### Method `StudioAgentService.create`

Validate, gate, then insert agent + tooling + assets in ONE transaction (name conflicts raise).

`create(part: StudioPartition, *, name: str, owner: str, definition: StudioAgentDefinition, visibility: str = 'private', allowed_groups: Sequence[str] = (), toolkits: Sequence[ToolkitSpec] = (), mcp_servers: Sequence[AgentMCPServerSpec] = (), assets: Sequence[StudioAssetInput] = ()) -> StudioAgentRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `owner` | `str` |  |  |
| `definition` | `StudioAgentDefinition` |  |  |
| `visibility` | `str` | `'private'` |  |
| `allowed_groups` | `Sequence[str]` | `()` |  |
| `toolkits` | `Sequence[ToolkitSpec]` | `()` |  |
| `mcp_servers` | `Sequence[AgentMCPServerSpec]` | `()` |  |
| `assets` | `Sequence[StudioAssetInput]` | `()` |  |

Returns: `StudioAgentRecord`

### Method `StudioAgentService.create_from_bundle`

``create`` with the bundle's name, definition, tooling and assets.

`create_from_bundle(part: StudioPartition, *, owner: str, bundle: StudioAgentBundle, visibility: str = 'private', allowed_groups: Sequence[str] = ()) -> StudioAgentRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `owner` | `str` |  |  |
| `bundle` | `StudioAgentBundle` |  |  |
| `visibility` | `str` | `'private'` |  |
| `allowed_groups` | `Sequence[str]` | `()` |  |

Returns: `StudioAgentRecord`

### Method `StudioAgentService.patch`

Lock → merge General fields → validate as create → gate on the CURRENT tooling → update_definition.

`patch(part: StudioPartition, name: str, patch: StudioAgentPatch, *, guard: StudioWriteGuard, actor: str | None = None) -> StudioAgentRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `patch` | `StudioAgentPatch` |  |  |
| `guard` | `StudioWriteGuard` |  |  |
| `actor` | `str \| None` | `None` |  |

Returns: `StudioAgentRecord`

### Method `StudioAgentService.update_visibility`

Lock under the guard, then store the visibility the caller (FEAT-605) decided.

`update_visibility(part: StudioPartition, name: str, *, visibility: str, allowed_groups: Sequence[str], guard: StudioWriteGuard) -> StudioAgentRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `Sequence[str]` |  |  |
| `guard` | `StudioWriteGuard` |  |  |

Returns: `StudioAgentRecord`

### Method `StudioAgentService.delete`

Delete under the guard; clean vault entries and overrides after commit (best effort, logged).

`delete(part: StudioPartition, name: str, *, guard: StudioWriteGuard) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `guard` | `StudioWriteGuard` |  |  |

Returns: `bool`

### Method `StudioAgentService.get`

The agent, or None.

`get(part: StudioPartition, name: str) -> StudioAgentRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |

Returns: `StudioAgentRecord | None`

### Method `StudioAgentService.get_version`

Revalidation query (§2.6).

`get_version(part: StudioPartition, name: str) -> StudioAgentHead | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |

Returns: `StudioAgentHead | None`

### Method `StudioAgentService.list`

Agents of the partition.

`list(part: StudioPartition, *, owner: str | None = None) -> list[StudioAgentRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `owner` | `str \| None` | `None` |  |

Returns: `list[StudioAgentRecord]`

## Alias `StudioAgentSnapshot`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentSnapshot`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioAssetInput`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAssetInput`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioClassAllowlist`

Re-exported from [`parrot.handlers.studio.storage.services._common.StudioClassAllowlist`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `StudioLimits`

Re-exported from [`parrot.handlers.studio.storage.services._common.StudioLimits`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `StudioNotFound`

Re-exported from [`parrot.handlers.studio.storage.models.StudioNotFound`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioPartition`

Re-exported from [`parrot.handlers.studio.storage.models.StudioPartition`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioRepositories`

Re-exported from [`parrot.handlers.studio.storage.repositories.StudioRepositories`](API-Reference-parrot.handlers.studio.storage.repositories).

## Alias `StudioToolingGate`

Re-exported from [`parrot.handlers.studio.storage.services._common.StudioToolingGate`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `StudioToolingService`

Re-exported from [`parrot.handlers.studio.storage.services.tooling.StudioToolingService`](API-Reference-parrot.handlers.studio.storage.services.tooling).

## Alias `StudioValidationError`

Re-exported from [`parrot.handlers.studio.storage.services._common.StudioValidationError`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `StudioWriteGuard`

Re-exported from [`parrot.handlers.studio.storage.models.StudioWriteGuard`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `ToolkitSpec`

Re-exported from [`parrot.tools.spec.ToolkitSpec`](API-Reference-parrot.tools.spec).

## Attribute `logger`

## Alias `mcp_row`

Re-exported from [`parrot.handlers.studio.storage.services.tooling.mcp_row`](API-Reference-parrot.handlers.studio.storage.services.tooling).

## Function `merge_general_fields`

Merge-patch of the General fields: ``None`` leaves a field unchanged; ``model_params`` merges field-wise.

`merge_general_fields(base: StudioAgentDefinition, patch: StudioAgentPatch) -> StudioAgentDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base` | `StudioAgentDefinition` |  |  |
| `patch` | `StudioAgentPatch` |  |  |

Returns: `StudioAgentDefinition`

## Alias `normalize_tooling`

Re-exported from [`parrot.tools.spec.normalize_tooling`](API-Reference-parrot.tools.spec).

## Alias `normalized_tooling_for`

Re-exported from [`parrot.handlers.studio.storage.services._common.normalized_tooling_for`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `studio_transaction`

Re-exported from [`parrot.handlers.studio.storage.repositories.studio_transaction`](API-Reference-parrot.handlers.studio.storage.repositories).

## Alias `toolkit_override_vault_name`

Re-exported from [`parrot.tools.spec.toolkit_override_vault_name`](API-Reference-parrot.tools.spec).

## Alias `toolkit_row`

Re-exported from [`parrot.handlers.studio.storage.services.tooling.toolkit_row`](API-Reference-parrot.handlers.studio.storage.services.tooling).

## Function `validate_agent_name`

The name is a slug (``^[a-z0-9_-]+$``, at most 64 characters); ``':'`` can never appear in it.

`validate_agent_name(name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

## Alias `validate_asset_input`

Re-exported from [`parrot.handlers.studio.storage.services._common.validate_asset_input`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `validate_definition_for`

Re-exported from [`parrot.handlers.studio.storage.services._common.validate_definition_for`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `validate_visibility`

Re-exported from [`parrot.handlers.studio.storage.services._common.validate_visibility`](API-Reference-parrot.handlers.studio.storage.services._common).
