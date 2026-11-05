# parrot.mcp.transports.http

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/mcp/transports/http.py)

## Class `HttpMCPServer`

MCP server using HTTP transport.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MCPServerConfig` |  |  |
| `parent_app` | `Optional[web.Application]` | `None` |  |

### Method `HttpMCPServer.start`

Start the HTTP server.

On a shared (parent) application the routes are registered directly on
the parent's router at ``base_path``. They used to be registered on
this server's own router at ``base_path`` *and* then mounted as a
sub-app at ``base_path`` too, which applied the prefix twice and
served the endpoint at ``/mcp/mcp`` — inconsistent with
``SseMCPServer`` (which always attached directly) and outside the
auth-middleware exclusion list ``ParrotMCPServer`` registers.

`start()`

### Method `HttpMCPServer.stop`

Stop the HTTP server.

`stop()`

## Class `HttpMCPSession`

MCP session for HTTP/SSE transport using aiohttp.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MCPClientConfig` |  |  |
| `logger` |  |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `MAX_PARTITIONS` | `int` |  |

### Method `HttpMCPSession.connect`

Connect to MCP server via HTTP.

`connect()`

### Method `HttpMCPSession.list_tools`

List available tools via HTTP.

`list_tools()`

### Method `HttpMCPSession.call_tool`

Call a tool via HTTP; per-call ``headers`` apply to this request only.

`call_tool(tool_name: str, arguments: dict, *, headers: Optional[Dict[str, str]] = None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `arguments` | `dict` |  |  |
| `headers` | `Optional[Dict[str, str]]` | `None` |  |

### Method `HttpMCPSession.disconnect`

Disconnect HTTP session.

`disconnect()`

## Alias `MCPAuthHandler`

Re-exported from [`parrot.mcp.client.MCPAuthHandler`](API-Reference-parrot.mcp.client).

## Alias `MCPClientConfig`

Re-exported from [`parrot.mcp.client.MCPClientConfig`](API-Reference-parrot.mcp.client).

## Alias `MCPConnectionError`

Re-exported from [`parrot.mcp.client.MCPConnectionError`](API-Reference-parrot.mcp.client).

## Alias `MCPRateLimitError`

Re-exported from [`parrot.mcp.client.MCPRateLimitError`](API-Reference-parrot.mcp.client).

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.config.MCPServerConfig`](API-Reference-parrot.mcp.config).

## Alias `OAuthRoutesMixin`

Re-exported from [`parrot.mcp.oauth_server.OAuthRoutesMixin`](API-Reference-parrot.mcp.oauth_server).

## Alias `RemoteMCPServerBase`

Re-exported from [`parrot.mcp.transports.base.RemoteMCPServerBase`](API-Reference-parrot.mcp.transports.base).

## Alias `parse_retry_after`

Re-exported from [`parrot.mcp.client.parse_retry_after`](API-Reference-parrot.mcp.client).

## Alias `raise_for_jsonrpc_error`

Re-exported from [`parrot.mcp.client.raise_for_jsonrpc_error`](API-Reference-parrot.mcp.client).
