# parrot.handlers.studio.tooling_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/handlers/studio/tooling_store.py)

Agent-level tooling persistence for Agent Studio (FEAT-593). Single writer.

## Alias `AGENTS_DIR`

Re-exported from [`parrot.conf.AGENTS_DIR`](API-Reference-parrot.conf).

## Alias `AgentMCPServerSpec`

Re-exported from [`parrot.tools.spec.AgentMCPServerSpec`](API-Reference-parrot.tools.spec).

## Class `AgentToolingStore`

Load and persist agent-level toolkit / MCP configuration (DB row or agent YAML).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `handler` | `Any` |  |  |

### Method `AgentToolingStore.load`

Load agent tooling, raising ``LookupError`` when the agent is unknown.

`load(name: str) -> ToolingState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `ToolingState`

### Method `AgentToolingStore.tenant_caller`

Whether the request partition carries a tenant (only an opted-in host resolves one; else GLOBAL).

`tenant_caller() -> bool`

Returns: `bool`

### Method `AgentToolingStore.schema_for`

Return the class and JSON schema for ``slug``.

`schema_for(slug: str) -> tuple[type, dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `slug` | `str` |  |  |

Returns: `tuple[type, dict[str, Any]]`

### Method `AgentToolingStore.put_toolkit`

Validate, vault secrets under the owner, and persist a toolkit specification.

``guard``/``actor`` apply to Studio rows only; legacy sources ignore them.

`put_toolkit(name: str, slug: str, params: dict[str, Any], user_overridable: list[str], *, guard: StudioWriteGuard | None = None, actor: str | None = None) -> ToolkitSpec`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `slug` | `str` |  |  |
| `params` | `dict[str, Any]` |  |  |
| `user_overridable` | `list[str]` |  |  |
| `guard` | `StudioWriteGuard \| None` | `None` |  |
| `actor` | `str \| None` | `None` |  |

Returns: `ToolkitSpec`

### Method `AgentToolingStore.delete_toolkit`

Remove one toolkit specification and its owner-scoped vault entry (``guard``/``actor``: Studio rows).

`delete_toolkit(name: str, slug: str, *, guard: StudioWriteGuard | None = None, actor: str | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `slug` | `str` |  |  |
| `guard` | `StudioWriteGuard \| None` | `None` |  |
| `actor` | `str \| None` | `None` |  |

### Method `AgentToolingStore.put_mcp_servers`

Vault MCP secret fields and replace the complete server list (``guard``/``actor``: Studio rows).

`put_mcp_servers(name: str, servers: list[dict[str, Any]], *, guard: StudioWriteGuard | None = None, actor: str | None = None) -> list[AgentMCPServerSpec]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `servers` | `list[dict[str, Any]]` |  |  |
| `guard` | `StudioWriteGuard \| None` | `None` |  |
| `actor` | `str \| None` | `None` |  |

Returns: `list[AgentMCPServerSpec]`

## Alias `BotModel`

Re-exported from [`parrot.handlers.models.BotModel`](API-Reference-parrot.handlers.models).

## Alias `MCP_SECRET_FIELDS`

Re-exported from [`parrot.tools.spec.MCP_SECRET_FIELDS`](API-Reference-parrot.tools.spec).

## Alias `NormalizedTooling`

Re-exported from [`parrot.tools.spec.NormalizedTooling`](API-Reference-parrot.tools.spec).

## Alias `SECRET_MASK`

Re-exported from [`parrot.tools.spec.SECRET_MASK`](API-Reference-parrot.tools.spec).

## Class `ServerManagedParamsRejected`

A client supplied constructor parameters the server fills (HTTP 422 ``server_managed``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `params` | `list[str]` |  |  |

## Alias `StudioStorageUnavailable`

Re-exported from [`parrot.handlers.studio.storage.models.StudioStorageUnavailable`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioTenantRequired`

Re-exported from [`parrot.handlers.studio.access.StudioTenantRequired`](API-Reference-parrot.handlers.studio.access).

## Alias `StudioWriteGuard`

Re-exported from [`parrot.handlers.studio.storage.models.StudioWriteGuard`](API-Reference-parrot.handlers.studio.storage.models).

## Class `ToolingState`

Loaded editable tooling state and its persistence source.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tooling` | `NormalizedTooling` |  |  |
| `editable` | `bool` |  |  |
| `reason` | `str \| None` |  |  |
| `owner` | `str \| None` |  |  |
| `source` | `Literal['database', 'registry', 'studio']` |  |  |
| `tooling_ref` | `str` | `''` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tooling` | `NormalizedTooling` |  |  |
| `editable` | `bool` |  |  |
| `reason` | `str \| None` |  |  |
| `owner` | `str \| None` |  |  |
| `source` | `Literal['database', 'registry', 'studio']` |  |  |
| `tooling_ref` | `str` | `''` |  |

## Alias `ToolingSubject`

Re-exported from [`parrot.tools.tooling_policy.ToolingSubject`](API-Reference-parrot.tools.tooling_policy).

## Alias `ToolkitSpec`

Re-exported from [`parrot.tools.spec.ToolkitSpec`](API-Reference-parrot.tools.spec).

## Class `VaultWrite`

A pending owner-scoped vault merge: ``values`` are merged into the entry ``vault_name``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `owner` | `str` |  |  |
| `vault_name` | `str` |  |  |
| `values` | `dict[str, Any]` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `owner` | `str` |  |  |
| `vault_name` | `str` |  |  |
| `values` | `dict[str, Any]` |  |  |

## Alias `build_schema_envelope`

Re-exported from [`parrot.tools.config_schema.build_schema_envelope`](API-Reference-parrot.tools.config_schema).

## Alias `delete_vault_credential`

Re-exported from [`parrot.security.vault_utils.delete_vault_credential`](API-Reference-parrot.security.vault_utils).

## Alias `enforce_tenant_tooling`

Re-exported from [`parrot.tools.tooling_policy.enforce_tenant_tooling`](API-Reference-parrot.tools.tooling_policy).

## Function `flush_vault_writes`

Merge every pending write into its vault entry (read-merge-store, as FEAT-593 always did).

`flush_vault_writes(writes: list[VaultWrite]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `writes` | `list[VaultWrite]` |  |  |

## Alias `get_toolkit_resolver`

Re-exported from [`parrot.tools.resolver.get_toolkit_resolver`](API-Reference-parrot.tools.resolver).

## Attribute `logger`

## Alias `mcp_vault_name`

Re-exported from [`parrot.tools.spec.mcp_vault_name`](API-Reference-parrot.tools.spec).

## Alias `normalize_tooling`

Re-exported from [`parrot.tools.spec.normalize_tooling`](API-Reference-parrot.tools.spec).

## Function `reject_server_managed`

Reject top-level fields reserved for server construction (``ServerManagedParamsRejected``).

`reject_server_managed(schema: dict[str, Any], params: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `dict[str, Any]` |  |  |
| `params` | `dict[str, Any]` |  |  |

## Alias `retrieve_vault_credential`

Re-exported from [`parrot.security.vault_utils.retrieve_vault_credential`](API-Reference-parrot.security.vault_utils).

## Alias `secret_paths`

Re-exported from [`parrot.tools.config_schema.secret_paths`](API-Reference-parrot.tools.config_schema).

## Function `split_mcp_secrets`

Pure split of MCP secret fields: the complete server list to persist and the vault writes to perform.

`split_mcp_secrets(*, owner: str | None, ref: str, servers: list[dict[str, Any]], previous: list[AgentMCPServerSpec]) -> tuple[list[AgentMCPServerSpec], list[VaultWrite]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `owner` | `str \| None` |  |  |
| `ref` | `str` |  |  |
| `servers` | `list[dict[str, Any]]` |  |  |
| `previous` | `list[AgentMCPServerSpec]` |  |  |

Returns: `tuple[list[AgentMCPServerSpec], list[VaultWrite]]`

## Function `split_toolkit_secrets`

Pure split of x-secret values out of ``params``: the spec to persist and the vault writes to perform.

`split_toolkit_secrets(*, owner: str | None, ref: str, slug: str, schema: dict[str, Any], params: dict[str, Any], user_overridable: list[str], previous: ToolkitSpec | None) -> tuple[ToolkitSpec, list[VaultWrite]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `owner` | `str \| None` |  |  |
| `ref` | `str` |  |  |
| `slug` | `str` |  |  |
| `schema` | `dict[str, Any]` |  |  |
| `params` | `dict[str, Any]` |  |  |
| `user_overridable` | `list[str]` |  |  |
| `previous` | `ToolkitSpec \| None` |  |  |

Returns: `tuple[ToolkitSpec, list[VaultWrite]]`

## Alias `store_vault_credential`

Re-exported from [`parrot.security.vault_utils.store_vault_credential`](API-Reference-parrot.security.vault_utils).

## Function `toolkit_schema_for`

Return the class and JSON schema for ``slug`` (``LookupError`` when the toolkit is unknown).

`toolkit_schema_for(slug: str) -> tuple[type, dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `slug` | `str` |  |  |

Returns: `tuple[type, dict[str, Any]]`

## Alias `toolkit_vault_name`

Re-exported from [`parrot.tools.spec.toolkit_vault_name`](API-Reference-parrot.tools.spec).

## Alias `unchanged_slugs`

Re-exported from [`parrot.tools.tooling_policy.unchanged_slugs`](API-Reference-parrot.tools.tooling_policy).

## Function `validate_toolkit_params`

Validate client params after masked secret values have been removed.

`validate_toolkit_params(cls: type, schema: dict[str, Any], params: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `dict[str, Any]` |  |  |
| `params` | `dict[str, Any]` |  |  |
