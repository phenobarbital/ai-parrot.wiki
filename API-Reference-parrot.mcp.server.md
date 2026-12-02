# parrot.mcp.server

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/mcp/server.py)

MCP Server Implementation - Expose AI-Parrot Tools via MCP Protocol
=================================================================
This creates an MCP server that exposes your existing AbstractTool instances
as MCP tools that can be consumed by any MCP client.

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `HttpMCPServer`

Re-exported from [`parrot.mcp.transports.http.HttpMCPServer`](API-Reference-parrot.mcp.transports.http).

## Class `MCPServer`

Main MCP server class that chooses transport.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MCPServerConfig` |  |  |
| `parent_app` | `Optional[web.Application]` | `None` |  |

### Method `MCPServer.register_tool`

Register a tool.

`register_tool(tool: AbstractTool)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool` | `AbstractTool` |  |  |

### Method `MCPServer.register_tools`

Register multiple tools.

`register_tools(tools: List[AbstractTool])`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tools` | `List[AbstractTool]` |  |  |

### Method `MCPServer.start`

Start the server.

`start()`

### Method `MCPServer.stop`

Start the server.

`stop()`

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.config.MCPServerConfig`](API-Reference-parrot.mcp.config).

## Alias `SseMCPServer`

Re-exported from [`parrot.mcp.transports.sse.SseMCPServer`](API-Reference-parrot.mcp.transports.sse).

## Alias `StdioMCPServer`

Re-exported from [`parrot.mcp.transports.stdio.StdioMCPServer`](API-Reference-parrot.mcp.transports.stdio).

## Alias `StreamableHttpMCPServer`

Re-exported from [`parrot.mcp.transports.streamable_http.StreamableHttpMCPServer`](API-Reference-parrot.mcp.transports.streamable_http).

## Alias `UnixMCPServer`

Re-exported from [`parrot.mcp.transports.unix.UnixMCPServer`](API-Reference-parrot.mcp.transports.unix).

## Function `create_http_mcp_server`

Create an HTTP MCP server.

`create_http_mcp_server(name: str = 'ai-parrot-tools', host: str = 'localhost', port: int = 8080, tools: Optional[List[AbstractTool]] = None, parent_app: Optional[web.Application] = None, **kwargs) -> MCPServer`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'ai-parrot-tools'` |  |
| `host` | `str` | `'localhost'` |  |
| `port` | `int` | `8080` |  |
| `tools` | `Optional[List[AbstractTool]]` | `None` |  |
| `parent_app` | `Optional[web.Application]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `MCPServer`

## Function `create_sse_mcp_server`

Create an SSE MCP server.

`create_sse_mcp_server(name: str = 'ai-parrot-tools', host: str = 'localhost', port: int = 8080, tools: Optional[List[AbstractTool]] = None, parent_app: Optional[web.Application] = None, **kwargs) -> MCPServer`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'ai-parrot-tools'` |  |
| `host` | `str` | `'localhost'` |  |
| `port` | `int` | `8080` |  |
| `tools` | `Optional[List[AbstractTool]]` | `None` |  |
| `parent_app` | `Optional[web.Application]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `MCPServer`

## Function `create_stdio_mcp_server`

Create a stdio MCP server.

`create_stdio_mcp_server(name: str = 'ai-parrot-tools', tools: Optional[List[AbstractTool]] = None, **kwargs) -> MCPServer`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'ai-parrot-tools'` |  |
| `tools` | `Optional[List[AbstractTool]]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `MCPServer`

## Function `create_streamable_http_mcp_server`

Create a Streamable HTTP MCP server (Claude.ai-compatible).

`create_streamable_http_mcp_server(name: str = 'ai-parrot-tools', host: str = 'localhost', port: int = 8080, tools: Optional[List[AbstractTool]] = None, parent_app: Optional[web.Application] = None, **kwargs) -> MCPServer`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'ai-parrot-tools'` |  |
| `host` | `str` | `'localhost'` |  |
| `port` | `int` | `8080` |  |
| `tools` | `Optional[List[AbstractTool]]` | `None` |  |
| `parent_app` | `Optional[web.Application]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `MCPServer`

## Function `create_unix_mcp_server`

Create an Unix MCP server.

`create_unix_mcp_server(name: str = 'ai-parrot-tools', socket_path: Optional[str] = None, tools: Optional[List[AbstractTool]] = None, **kwargs) -> MCPServer`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'ai-parrot-tools'` |  |
| `socket_path` | `Optional[str]` | `None` |  |
| `tools` | `Optional[List[AbstractTool]]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `MCPServer`

## Function `main`

Main CLI entry point.

`main()`

## Alias `quic_attr`

Re-exported from [`parrot.mcp._quic.quic_attr`](API-Reference-parrot.mcp._quic).
