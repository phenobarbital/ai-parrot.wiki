# parrot.mcp.simple_server

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/mcp/simple_server.py)

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Alias `AuthMethod`

Re-exported from [`parrot.mcp.config.AuthMethod`](API-Reference-parrot.mcp.config).

## Alias `HttpMCPServer`

Re-exported from [`parrot.mcp.server.HttpMCPServer`](API-Reference-parrot.mcp.server).

## Alias `MCPResource`

Re-exported from [`parrot.mcp.resources.MCPResource`](API-Reference-parrot.mcp.resources).

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.server.MCPServerConfig`](API-Reference-parrot.mcp.server).

## Class `SimpleMCPServer`

A simplified MCP Server implementation for exposing a single tool or function.

This class handles the boilerplate of setting up an MCP server with a specific
transport (HTTP or SSE) and authentication method, serving a single capability.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool` | `Union[AbstractTool, AbstractToolkit, str, Any, List[Union[AbstractTool, Any, str]]]` |  |  |
| `name` | `str` | `'SimpleMCPServer'` |  |
| `host` | `str` | `'localhost'` |  |
| `port` | `int` | `9090` |  |
| `transport` | `str` | `'http'` |  |
| `auth_method` | `str` | `'none'` |  |
| `api_key` | `Optional[str]` | `None` |  |
| `ssl_cert` | `Optional[str]` | `None` |  |
| `ssl_key` | `Optional[str]` | `None` |  |
| `socket_path` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `SimpleMCPServer.register_resource`

Register a resource to be served.

`register_resource(resource: MCPResource, handler: Callable[[str], Awaitable[str | bytes]])`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resource` | `MCPResource` |  |  |
| `handler` | `Callable[[str], Awaitable[str \| bytes]]` |  |  |

### Method `SimpleMCPServer.setup`

Initialize the MCP server components.

`setup()`

### Method `SimpleMCPServer.run`

Run the server (blocking).

`run()`

### Method `SimpleMCPServer.start`

Start the server asynchronously (for embedding).

`start()`

## Alias `SseMCPServer`

Re-exported from [`parrot.mcp.server.SseMCPServer`](API-Reference-parrot.mcp.server).

## Alias `StdioMCPServer`

Re-exported from [`parrot.mcp.transports.stdio.StdioMCPServer`](API-Reference-parrot.mcp.transports.stdio).

## Alias `UnixMCPServer`

Re-exported from [`parrot.mcp.transports.unix.UnixMCPServer`](API-Reference-parrot.mcp.transports.unix).

## Alias `load_quic`

Re-exported from [`parrot.mcp._quic.load_quic`](API-Reference-parrot.mcp._quic).

## Alias `quic_attr`

Re-exported from [`parrot.mcp._quic.quic_attr`](API-Reference-parrot.mcp._quic).
