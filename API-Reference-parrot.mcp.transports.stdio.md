# parrot.mcp.transports.stdio

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/mcp/transports/stdio.py)

## Alias `LocalMCPServerBase`

Re-exported from [`parrot.mcp.local_server.LocalMCPServerBase`](API-Reference-parrot.mcp.local_server).

## Alias `LocalServerConfig`

Re-exported from [`parrot.mcp.server_base.LocalServerConfig`](API-Reference-parrot.mcp.server_base).

## Alias `MCPClientConfig`

Re-exported from [`parrot.mcp.client.MCPClientConfig`](API-Reference-parrot.mcp.client).

## Alias `MCPConnectionError`

Re-exported from [`parrot.mcp.client.MCPConnectionError`](API-Reference-parrot.mcp.client).

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.config.MCPServerConfig`](API-Reference-parrot.mcp.config).

## Class `StdioMCPServer`

MCP server using stdio transport.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MCPServerConfig \| LocalServerConfig` |  |  |

### Method `StdioMCPServer.start`

Start the stdio MCP server.

`start()`

### Method `StdioMCPServer.stop`

Stop the stdio server.

`stop()`

## Class `StdioMCPSession`

MCP session for stdio transport.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MCPClientConfig` |  |  |
| `logger` |  |  |  |

### Method `StdioMCPSession.connect`

Connect to MCP server via stdio.

`connect()`

### Method `StdioMCPSession.list_tools`

List available tools.

`list_tools()`

### Method `StdioMCPSession.call_tool`

Call a tool.

`call_tool(tool_name: str, arguments: dict)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `arguments` | `dict` |  |  |

### Method `StdioMCPSession.disconnect`

Disconnect stdio session.

`disconnect()`

## Alias `raise_for_jsonrpc_error`

Re-exported from [`parrot.mcp.client.raise_for_jsonrpc_error`](API-Reference-parrot.mcp.client).
