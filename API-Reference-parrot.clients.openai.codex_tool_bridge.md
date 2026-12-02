# parrot.clients.openai.codex_tool_bridge

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-client-openai/src/parrot/clients/openai/codex_tool_bridge.py)

## Class `CodexMCPBridgeConfig`

Runtime details for the ephemeral ai-parrot MCP bridge.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `url` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `url` | `str` |  |  |

### Method `CodexMCPBridgeConfig.to_codex_config_args`

Return Codex CLI ``-c`` overrides for this streamable HTTP server.

`to_codex_config_args() -> list[str]`

Returns: `list[str]`

## Class `CodexToolBridge`

Expose a live :class:`ToolManager` as a temporary MCP server for Codex.

Tool calls intentionally go through ``ToolManager.execute_tool()`` so
guardrails, grants, confirmation, compression, and credential broker logic
stay on the same path as native ai-parrot tool execution.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_manager` | `ToolManager` |  |  |
| `permission_context` | `Optional[Any]` | `None` |  |
| `host` | `str` | `'127.0.0.1'` |  |
| `port` | `int` | `0` |  |
| `path` | `str` | `'/mcp'` |  |
| `name` | `str` | `'ai_parrot'` |  |
| `max_tools` | `Optional[int]` | `None` |  |
| `tool_names` | `Optional[list[str]]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `config` | `CodexMCPBridgeConfig` |  |

### Method `CodexToolBridge.start`

Start the streamable HTTP MCP server in the current event loop.

`start() -> CodexMCPBridgeConfig`

Returns: `CodexMCPBridgeConfig`

### Method `CodexToolBridge.stop`

Stop the bridge server if it is running.

`stop() -> None`

### Method `CodexToolBridge.list_mcp_tools`

Return MCP tool definitions for currently registered tools.

`list_mcp_tools() -> list[types.Tool]`

Returns: `list[types.Tool]`

### Method `CodexToolBridge.execute_mcp_tool`

Execute one MCP tool through ``ToolManager.execute_tool()``.

`execute_mcp_tool(tool_name: str, arguments: dict[str, Any]) -> types.CallToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `arguments` | `dict[str, Any]` |  |  |

Returns: `types.CallToolResult`

## Alias `ToolFormat`

Re-exported from [`parrot.tools.manager.ToolFormat`](API-Reference-parrot.tools.manager).

## Alias `ToolManager`

Re-exported from [`parrot.tools.manager.ToolManager`](API-Reference-parrot.tools.manager).

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).
