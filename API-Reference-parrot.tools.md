# parrot.tools

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/tools/__init__.py)

Tools infrastructure for building Agents.

Resolution chain for tool imports:
1. Core tools (always available — defined directly in this module)
2. parrot_tools (ai-parrot-tools installed package)
3. plugins.tools (user/deploy-time plugin directory)
4. TOOL_REGISTRY (declarative registry from ai-parrot-tools)
5. Legacy dynamic_import_helper (backward-compat submodule resolution)

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](ref:parrot.tools.abstract).

## Alias `AbstractToolExecutor`

Re-exported from [`parrot.tools.executors.AbstractToolExecutor`](ref:parrot.tools.executors).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](ref:parrot.tools.toolkit).

## Alias `AgentTool`

Re-exported from [`parrot.tools.agent.AgentTool`](ref:parrot.tools.agent).

## Alias `LocalToolExecutor`

Re-exported from [`parrot.tools.executors.LocalToolExecutor`](ref:parrot.tools.executors).

## Alias `MCPToolManagerMixin`

Re-exported from [`parrot.tools.mcp_mixin.MCPToolManagerMixin`](ref:parrot.tools.mcp_mixin).

## Alias `SpawnSubAgentInput`

Re-exported from [`parrot.tools.spawn.SpawnSubAgentInput`](ref:parrot.tools.spawn).

## Alias `SpawnSubAgentTool`

Re-exported from [`parrot.tools.spawn.SpawnSubAgentTool`](ref:parrot.tools.spawn).

## Alias `ToJsonTool`

Re-exported from [`parrot.tools.json_tool.ToJsonTool`](ref:parrot.tools.json_tool).

## Alias `ToolExecutionEnvelope`

Re-exported from [`parrot.tools.executors.ToolExecutionEnvelope`](ref:parrot.tools.executors).

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](ref:parrot.tools.abstract).

## Alias `ToolkitRegistry`

Re-exported from [`parrot.tools.registry.ToolkitRegistry`](ref:parrot.tools.registry).

## Alias `ToolkitTool`

Re-exported from [`parrot.tools.toolkit.ToolkitTool`](ref:parrot.tools.toolkit).

## Alias `get_supported_toolkits`

Re-exported from [`parrot.tools.registry.get_supported_toolkits`](ref:parrot.tools.registry).

## Alias `tool`

Re-exported from [`parrot.tools.decorators.tool`](ref:parrot.tools.decorators).

## Alias `tool_schema`

Re-exported from [`parrot.tools.decorators.tool_schema`](ref:parrot.tools.decorators).
