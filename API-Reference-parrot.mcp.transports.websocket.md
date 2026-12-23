# parrot.mcp.transports.websocket

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/mcp/transports/websocket.py)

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

## Class `WebSocketConnection`

Represents an active WebSocket connection with session info.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `websocket` | `web.WebSocketResponse` |  |  |
| `session_id` | `str` |  |  |
| `message_queue` | `asyncio.Queue` |  |  |
| `last_ping` | `float` | `0.0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `websocket` | `web.WebSocketResponse` |  |  |
| `session_id` | `str` |  |  |
| `message_queue` | `asyncio.Queue` |  |  |
| `last_ping` | `float` | `0.0` |  |

## Class `WebSocketMCPServer`

MCP server using WebSocket transport for bidirectional communication.

Implements the WebSocket transport as proposed in SEP-1288:
- Session-based connection management (single connection per session)
- Bidirectional JSON-RPC communication
- Server-initiated notifications support
- OAuth authentication via query params or websocket subprotocol
- Automatic ping/pong keep-alive

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MCPServerConfig` |  |  |
| `parent_app` | `Optional[web.Application]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `sessions` | `Dict[str, WebSocketConnection]` |  |

### Method `WebSocketMCPServer.start`

Start the WebSocket MCP server.

`start()`

### Method `WebSocketMCPServer.stop`

Stop the WebSocket server.

`stop()`

### Method `WebSocketMCPServer.send_notification`

Send server-initiated notification to client.

This enables server-to-client notifications like:
- notifications/resources/updated
- notifications/tools/list_changed

`send_notification(session_id: str, method: str, params: Dict[str, Any])`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `method` | `str` |  |  |
| `params` | `Dict[str, Any]` |  |  |

## Class `WebSocketMCPSession`

MCP client session for WebSocket transport.

Implements the client side of SEP-1288 WebSocket transport:
- Connects to WebSocket MCP server
- Manages session ID persistence
- Handles request/response matching
- Supports automatic reconnection
- Receives server-initiated notifications

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MCPClientConfig` |  |  |
| `logger` |  |  |  |

### Method `WebSocketMCPSession.connect`

Connect to WebSocket MCP server.

`connect()`

### Method `WebSocketMCPSession.list_tools`

List available tools from MCP server.

`list_tools()`

### Method `WebSocketMCPSession.call_tool`

Call a tool on the MCP server.

`call_tool(tool_name: str, arguments: dict)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `arguments` | `dict` |  |  |

### Method `WebSocketMCPSession.disconnect`

Disconnect from WebSocket server.

`disconnect()`
