# parrot.handlers.studio.toolkit_config

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/studio/toolkit_config.py)

Agent Studio agent-level tooling endpoints (FEAT-593).

## Alias `AgentMcpServersPutRequest`

Re-exported from [`parrot.handlers.studio.models.AgentMcpServersPutRequest`](API-Reference-parrot.handlers.studio.models).

## Alias `AgentMcpServersResponse`

Re-exported from [`parrot.handlers.studio.models.AgentMcpServersResponse`](API-Reference-parrot.handlers.studio.models).

## Alias `AgentToolingStore`

Re-exported from [`parrot.handlers.studio.tooling_store.AgentToolingStore`](API-Reference-parrot.handlers.studio.tooling_store).

## Alias `AgentToolkitsResponse`

Re-exported from [`parrot.handlers.studio.models.AgentToolkitsResponse`](API-Reference-parrot.handlers.studio.models).

## Alias `STUDIO_TOOLKIT_PARAM_HOOK`

Re-exported from [`parrot.tools.host_hooks.STUDIO_TOOLKIT_PARAM_HOOK`](API-Reference-parrot.tools.host_hooks).

## Alias `ServerManagedParamsRejected`

Re-exported from [`parrot.handlers.studio.tooling_store.ServerManagedParamsRejected`](API-Reference-parrot.handlers.studio.tooling_store).

## Class `StudioAgentMcpServersHandler`

GET/PUT the agent-level MCP server list.

### Method `StudioAgentMcpServersHandler.get`

Return masked agent-level MCP server specifications.

`get()`

### Method `StudioAgentMcpServersHandler.put`

Replace the persisted agent-level MCP server list.

`put()`

## Class `StudioAgentToolkitsHandler`

GET list and PUT/DELETE one toolkit's agent-level config.

### Method `StudioAgentToolkitsHandler.get`

Return masked persisted toolkit specifications for an agent.

`get()`

### Method `StudioAgentToolkitsHandler.put`

Persist one agent-level toolkit specification.

`put()`

### Method `StudioAgentToolkitsHandler.delete`

Delete one agent-level toolkit specification.

`delete()`

## Alias `StudioBaseView`

Re-exported from [`parrot.handlers.studio._base.StudioBaseView`](API-Reference-parrot.handlers.studio._base).

## Alias `StudioError`

Re-exported from [`parrot.handlers.studio.models.StudioError`](API-Reference-parrot.handlers.studio.models).

## Alias `StudioTenantRequired`

Re-exported from [`parrot.handlers.studio.access.StudioTenantRequired`](API-Reference-parrot.handlers.studio.access).

## Class `StudioToolkitOptionsHandler`

GET dynamic options evaluated on the persisted spec only.

### Method `StudioToolkitOptionsHandler.get`

Return dynamic options without accepting request-provided configuration.

`get()`

## Alias `StudioValidationError`

Re-exported from [`parrot.handlers.studio.storage.services._common.StudioValidationError`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `TenantToolingRefused`

Re-exported from [`parrot.tools.tooling_policy.TenantToolingRefused`](API-Reference-parrot.tools.tooling_policy).

## Alias `ToolingSubject`

Re-exported from [`parrot.tools.tooling_policy.ToolingSubject`](API-Reference-parrot.tools.tooling_policy).

## Alias `ToolkitConfigPutRequest`

Re-exported from [`parrot.handlers.studio.models.ToolkitConfigPutRequest`](API-Reference-parrot.handlers.studio.models).

## Alias `ToolkitOptionsResponse`

Re-exported from [`parrot.handlers.studio.models.ToolkitOptionsResponse`](API-Reference-parrot.handlers.studio.models).

## Alias `ToolkitPersistResponse`

Re-exported from [`parrot.handlers.studio.models.ToolkitPersistResponse`](API-Reference-parrot.handlers.studio.models).

## Alias `apply_exclude_tools`

Re-exported from [`parrot.tools.host_hooks.apply_exclude_tools`](API-Reference-parrot.tools.host_hooks).

## Alias `hydrate_params`

Re-exported from [`parrot.tools.spec.hydrate_params`](API-Reference-parrot.tools.spec).

## Alias `mask_mcp`

Re-exported from [`parrot.tools.spec.mask_mcp`](API-Reference-parrot.tools.spec).

## Alias `mask_spec`

Re-exported from [`parrot.tools.spec.mask_spec`](API-Reference-parrot.tools.spec).

## Alias `run_toolkit_param_hook`

Re-exported from [`parrot.tools.host_hooks.run_toolkit_param_hook`](API-Reference-parrot.tools.host_hooks).

## Alias `split_exclude_tools`

Re-exported from [`parrot.tools.host_hooks.split_exclude_tools`](API-Reference-parrot.tools.host_hooks).
