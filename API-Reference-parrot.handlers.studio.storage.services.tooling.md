# parrot.handlers.studio.storage.services.tooling

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/handlers/studio/storage/services/tooling.py)

StudioToolingService (spec §2.5): FEAT-593 validation + secret split, persisted to ai_agent_tooling.

## Alias `AgentMCPServerSpec`

Re-exported from [`parrot.tools.spec.AgentMCPServerSpec`](API-Reference-parrot.tools.spec).

## Alias `NormalizedTooling`

Re-exported from [`parrot.tools.spec.NormalizedTooling`](API-Reference-parrot.tools.spec).

## Alias `StudioAgentRecord`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentRecord`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioPartition`

Re-exported from [`parrot.handlers.studio.storage.models.StudioPartition`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioRepositories`

Re-exported from [`parrot.handlers.studio.storage.repositories.StudioRepositories`](API-Reference-parrot.handlers.studio.storage.repositories).

## Alias `StudioToolingGate`

Re-exported from [`parrot.handlers.studio.storage.services._common.StudioToolingGate`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `StudioToolingRecord`

Re-exported from [`parrot.handlers.studio.storage.models.StudioToolingRecord`](API-Reference-parrot.handlers.studio.storage.models).

## Class `StudioToolingService`

Tooling of a Studio agent. Every write: lock → final tooling → gate → vault → replace → commit.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repos` | `StudioRepositories` |  |  |
| `gate` | `StudioToolingGate` |  |  |

### Method `StudioToolingService.load`

The agent and its normalised tooling in the partition, or None.

`load(part: StudioPartition, name: str) -> StudioToolingView | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |

Returns: `StudioToolingView | None`

### Method `StudioToolingService.put_toolkit`

Lock → final tooling → gate(write) → vault (ref-derived names) → replace → commit. Returns version.

`put_toolkit(part: StudioPartition, name: str, slug: str, params: dict[str, Any], user_overridable: list[str], *, actor: str | None, guard: StudioWriteGuard) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `slug` | `str` |  |  |
| `params` | `dict[str, Any]` |  |  |
| `user_overridable` | `list[str]` |  |  |
| `actor` | `str \| None` |  |  |
| `guard` | `StudioWriteGuard` |  |  |

Returns: `int`

### Method `StudioToolingService.delete_toolkit`

Remove one toolkit and its owner-scoped vault entry. Returns the new version.

`delete_toolkit(part: StudioPartition, name: str, slug: str, *, actor: str | None, guard: StudioWriteGuard) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `slug` | `str` |  |  |
| `actor` | `str \| None` |  |  |
| `guard` | `StudioWriteGuard` |  |  |

Returns: `int`

### Method `StudioToolingService.put_mcp_servers`

Replace the complete MCP server list (secret fields vaulted under the tooling ref). Returns the version.

`put_mcp_servers(part: StudioPartition, name: str, servers: Sequence[dict[str, Any]], *, actor: str | None, guard: StudioWriteGuard) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `servers` | `Sequence[dict[str, Any]]` |  |  |
| `actor` | `str \| None` |  |  |
| `guard` | `StudioWriteGuard` |  |  |

Returns: `int`

### Method `StudioToolingService.replace_from_state`

Persist an already-split tooling state (used by ``AgentToolingStore._persist``). Returns the version.

`replace_from_state(part: StudioPartition, name: str, tooling: NormalizedTooling, *, actor: str | None, guard: StudioWriteGuard) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `part` | `StudioPartition` |  |  |
| `name` | `str` |  |  |
| `tooling` | `NormalizedTooling` |  |  |
| `actor` | `str \| None` |  |  |
| `guard` | `StudioWriteGuard` |  |  |

Returns: `int`

## Class `StudioToolingView`

A Studio agent record and the tooling the builder would see for it.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `StudioAgentRecord` |  |  |
| `tooling` | `NormalizedTooling` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `StudioAgentRecord` |  |  |
| `tooling` | `NormalizedTooling` |  |  |

## Alias `StudioWriteGuard`

Re-exported from [`parrot.handlers.studio.storage.models.StudioWriteGuard`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `ToolkitSpec`

Re-exported from [`parrot.tools.spec.ToolkitSpec`](API-Reference-parrot.tools.spec).

## Alias `delete_vault_credential`

Re-exported from [`parrot.security.vault_utils.delete_vault_credential`](API-Reference-parrot.security.vault_utils).

## Alias `flush_vault_writes`

Re-exported from [`parrot.handlers.studio.tooling_store.flush_vault_writes`](API-Reference-parrot.handlers.studio.tooling_store).

## Attribute `logger`

## Function `mcp_row`

Persisted shape of an MCP server.

`mcp_row(spec: AgentMCPServerSpec) -> StudioToolingRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `AgentMCPServerSpec` |  |  |

Returns: `StudioToolingRecord`

## Alias `normalized_tooling_for`

Re-exported from [`parrot.handlers.studio.storage.services._common.normalized_tooling_for`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `reject_server_managed`

Re-exported from [`parrot.handlers.studio.tooling_store.reject_server_managed`](API-Reference-parrot.handlers.studio.tooling_store).

## Alias `split_mcp_secrets`

Re-exported from [`parrot.handlers.studio.tooling_store.split_mcp_secrets`](API-Reference-parrot.handlers.studio.tooling_store).

## Alias `split_toolkit_secrets`

Re-exported from [`parrot.handlers.studio.tooling_store.split_toolkit_secrets`](API-Reference-parrot.handlers.studio.tooling_store).

## Alias `studio_transaction`

Re-exported from [`parrot.handlers.studio.storage.repositories.studio_transaction`](API-Reference-parrot.handlers.studio.storage.repositories).

## Function `toolkit_row`

Persisted shape of a toolkit: secret-free ``config``; refs and owner live in their own columns.

`toolkit_row(spec: ToolkitSpec) -> StudioToolingRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `ToolkitSpec` |  |  |

Returns: `StudioToolingRecord`

## Alias `toolkit_schema_for`

Re-exported from [`parrot.handlers.studio.tooling_store.toolkit_schema_for`](API-Reference-parrot.handlers.studio.tooling_store).

## Alias `toolkit_vault_name`

Re-exported from [`parrot.tools.spec.toolkit_vault_name`](API-Reference-parrot.tools.spec).

## Alias `validate_toolkit_params`

Re-exported from [`parrot.handlers.studio.tooling_store.validate_toolkit_params`](API-Reference-parrot.handlers.studio.tooling_store).
