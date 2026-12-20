# parrot.mcp.transports.unix

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/mcp/transports/unix.py)

## Alias `MCPClientConfig`

Re-exported from [`parrot.mcp.client.MCPClientConfig`](API-Reference-parrot.mcp.client).

## Alias `MCPConnectionError`

Re-exported from [`parrot.mcp.client.MCPConnectionError`](API-Reference-parrot.mcp.client).

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.config.MCPServerConfig`](API-Reference-parrot.mcp.config).

## Alias `RemoteMCPServerBase`

Re-exported from [`parrot.mcp.transports.base.RemoteMCPServerBase`](API-Reference-parrot.mcp.transports.base).

## Class `UnixMCPServer`

MCP server using Unix socket transport.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MCPServerConfig` |  |  |

### Method `UnixMCPServer.add_shutdown_handler`

Register user-defined shutdown handler.

`add_shutdown_handler(handler: Callable)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `handler` | `Callable` |  |  |

### Method `UnixMCPServer.start`

Start Unix socket server.

`start()`

### Method `UnixMCPServer.stop`

Stop the server and cleanup.

`stop()`

## Class `UnixMCPSession`

MCP session for Unix socket transport.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MCPClientConfig` |  |  |
| `logger` |  |  |  |

### Method `UnixMCPSession.connect`

Connect to MCP server via Unix socket.

`connect()`

### Method `UnixMCPSession.list_tools`

List available tools.

`list_tools()`

### Method `UnixMCPSession.call_tool`

Call a tool.

`call_tool(tool_name: str, arguments: dict)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `arguments` | `dict` |  |  |

### Method `UnixMCPSession.disconnect`

Disconnect Unix socket session.

`disconnect()`
