# parrot.mcp.transports.sse

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/mcp/transports/sse.py)

## Alias `HttpMCPSession`

Re-exported from [`parrot.mcp.transports.http.HttpMCPSession`](API-Reference-parrot.mcp.transports.http).

## Alias `MCPClientConfig`

Re-exported from [`parrot.mcp.client.MCPClientConfig`](API-Reference-parrot.mcp.client).

## Alias `MCPConnectionError`

Re-exported from [`parrot.mcp.client.MCPConnectionError`](API-Reference-parrot.mcp.client).

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.config.MCPServerConfig`](API-Reference-parrot.mcp.config).

## Alias `OAuthRoutesMixin`

Re-exported from [`parrot.mcp.oauth_server.OAuthRoutesMixin`](API-Reference-parrot.mcp.oauth_server).

## Alias `RemoteMCPServerBase`

Re-exported from [`parrot.mcp.transports.base.RemoteMCPServerBase`](API-Reference-parrot.mcp.transports.base).

## Class `SseMCPServer`

MCP server using SSE transport compatible with ChatGPT and OpenAI MCP clients.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MCPServerConfig` |  |  |
| `parent_app` | `Optional[web.Application]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `sessions` | `Dict[str, asyncio.Queue]` |  |

### Method `SseMCPServer.start`

Start the SSE MCP server.

`start()`

### Method `SseMCPServer.stop`

Stop the SSE server.

`stop()`

## Class `SseMCPSession`

MCP session using SSE (Server-Sent Events) for transport.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MCPClientConfig` |  |  |
| `logger` |  |  |  |

### Method `SseMCPSession.connect`

Connect to MCP server via SSE + HTTP.

`connect()`

### Method `SseMCPSession.disconnect`

Disconnect SSE session.

`disconnect()`
