# parrot.mcp.transports.quic

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/mcp/transports/quic.py)

QUIC/HTTP3 MCP Server Implementation
====================================

High-performance MCP server using QUIC/HTTP3 with WebTransport support.
Provides ultra-low latency for distributed MCP deployments.

Features:
- 0-RTT connection establishment
- Multiplexed streams without head-of-line blocking
- Binary serialization (MessagePack) for efficiency
- Unreliable datagrams for telemetry
- Connection migration for mobile agents

# For development, create the certificate:
# openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes

## Attribute `HAS_MSGPACK`

## Attribute `HAS_PROTOBUF`

## Class `MCPConnectionError`

MCP connection error.

## Class `MCPSerializer`

Handles serialization/deserialization of MCP messages.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `format` | `SerializationFormat` | `SerializationFormat.MSGPACK` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `content_type` | `str` | MIME type for the serialization format. |

### Method `MCPSerializer.serialize`

Serialize MCP message to bytes.

`serialize(message: Dict[str, Any]) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Dict[str, Any]` |  |  |

Returns: `bytes`

### Method `MCPSerializer.deserialize`

Deserialize bytes to MCP message.

`deserialize(data: bytes) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `bytes` |  |  |

Returns: `Dict[str, Any]`

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.config.MCPServerConfig`](API-Reference-parrot.mcp.config).

## Class `QuicMCPClientProtocol`

QUIC protocol handler for MCP client connections.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `serializer` | `Optional[MCPSerializer]` |  |

### Method `QuicMCPClientProtocol.quic_event_received`

Handle QUIC-level events.

`quic_event_received(event: QuicEvent)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `QuicEvent` |  |  |

## Class `QuicMCPConfig`

Unified QUIC configuration.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `host` | `str` | `'localhost'` |  |
| `port` | `int` | `4433` |  |
| `cert_path` | `str` | `'cert.pem'` |  |
| `key_path` | `str` | `'key.pem'` |  |
| `ca_cert_path` | `Optional[str]` | `None` |  |
| `verify_mode` | `ssl.VerifyMode` | `ssl.CERT_REQUIRED` |  |
| `insecure` | `bool` | `False` |  |
| `max_datagram_size` | `int` | `65536` |  |
| `idle_timeout` | `float` | `60.0` |  |
| `max_streams_bidi` | `int` | `128` |  |
| `max_streams_uni` | `int` | `128` |  |
| `serialization` | `SerializationFormat` | `SerializationFormat.MSGPACK` |  |
| `enable_0rtt` | `bool` | `True` |  |
| `session_ticket_path` | `Optional[str]` | `None` |  |
| `enable_webtransport` | `bool` | `True` |  |
| `webtransport_path` | `str` | `'/mcp'` |  |
| `congestion_control` | `str` | `'cubic'` |  |
| `quic_log_dir` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `host` | `str` | `'localhost'` |  |
| `port` | `int` | `4433` |  |
| `cert_path` | `str` | `'cert.pem'` |  |
| `key_path` | `str` | `'key.pem'` |  |
| `ca_cert_path` | `Optional[str]` | `None` |  |
| `verify_mode` | `ssl.VerifyMode` | `ssl.CERT_REQUIRED` |  |
| `insecure` | `bool` | `False` |  |
| `max_datagram_size` | `int` | `65536` |  |
| `idle_timeout` | `float` | `60.0` |  |
| `max_streams_bidi` | `int` | `128` |  |
| `max_streams_uni` | `int` | `128` |  |
| `serialization` | `SerializationFormat` | `SerializationFormat.MSGPACK` |  |
| `enable_0rtt` | `bool` | `True` |  |
| `session_ticket_path` | `Optional[str]` | `None` |  |
| `enable_webtransport` | `bool` | `True` |  |
| `webtransport_path` | `str` | `'/mcp'` |  |
| `congestion_control` | `str` | `'cubic'` |  |
| `quic_log_dir` | `Optional[str]` | `None` |  |

## Class `QuicMCPServer`

QUIC/HTTP3 MCP Server with WebTransport support.

Inherits behavior from RemoteMCPServerBase and adds QUIC transport layer.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MCPServerConfig` |  |  |
| `quic_config` | `Optional[QuicMCPConfig]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `is_running` | `bool` |  |

### Method `QuicMCPServer.start`

Start the QUIC MCP server.

`start() -> None`

### Method `QuicMCPServer.stop`

Stop the QUIC MCP server.

`stop() -> None`

### Method `QuicMCPServer.broadcast_datagram`

Broadcast unreliable datagram to all connected clients.

`broadcast_datagram(data: bytes) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `bytes` |  |  |

## Class `QuicMCPServerProtocol`

QUIC protocol handler for MCP server connections.

Handles:
- HTTP/3 requests
- WebTransport sessions
- Unreliable datagrams for telemetry

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `mcp_handler` | `'QuicMCPServer'` |  |  |
| `**kwargs` |  | `{}` |  |

### Method `QuicMCPServerProtocol.quic_event_received`

Handle QUIC-level events.

`quic_event_received(event: QuicEvent) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `QuicEvent` |  |  |

## Class `QuicMCPSession`

MCP session over QUIC/HTTP3 with WebTransport.

Features:
- 0-RTT connection for minimal latency
- Multiplexed streams for concurrent tool calls
- Binary serialization (MessagePack) for efficiency
- Unreliable datagrams for telemetry
- Connection migration support

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `'MCPServerConfig'` |  |  |
| `logger` | `logging.Logger` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `is_connected` | `bool` |  |

### Method `QuicMCPSession.connect`

Establish QUIC connection to MCP server.

`connect()`

### Method `QuicMCPSession.send_request`

Send JSON-RPC request over QUIC stream.

`send_request(method: str, params: Optional[Dict] = None, timeout: float = 30.0) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `str` |  |  |
| `params` | `Optional[Dict]` | `None` |  |
| `timeout` | `float` | `30.0` |  |

Returns: `Dict[str, Any]`

### Method `QuicMCPSession.send_notification`

Send one-way notification (no response expected).

`send_notification(method: str, params: Optional[Dict] = None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `str` |  |  |
| `params` | `Optional[Dict]` | `None` |  |

### Method `QuicMCPSession.send_telemetry`

Send unreliable telemetry via datagram.

`send_telemetry(data: bytes)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `bytes` |  |  |

### Method `QuicMCPSession.list_tools`

List available tools from MCP server.

`list_tools() -> List[Dict]`

Returns: `List[Dict]`

### Method `QuicMCPSession.call_tool`

Call a tool on the MCP server.

`call_tool(name: str, arguments: Dict) -> Dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `arguments` | `Dict` |  |  |

Returns: `Dict`

### Method `QuicMCPSession.disconnect`

Disconnect from MCP server.

`disconnect()`

## Alias `RemoteMCPServerBase`

Re-exported from [`parrot.mcp.transports.base.RemoteMCPServerBase`](API-Reference-parrot.mcp.transports.base).

## Class `SerializationFormat`

Supported serialization formats for MCP messages.

## Function `create_quic_mcp_server`

Create configuration for QUIC/HTTP3 MCP server.

This transport provides:
- ~40% lower latency than HTTP/SSE (0-RTT connection)
- ~60% smaller messages (MessagePack serialization)
- True multiplexing without head-of-line blocking
- Connection migration for mobile agents

`create_quic_mcp_server(name: str, host: str, port: int = 4433, *, cert_path: Optional[str] = None, ca_cert_path: Optional[str] = None, insecure: bool = False, serialization: str = 'msgpack', enable_0rtt: bool = True, session_ticket_path: Optional[str] = None, **kwargs) -> MCPServerConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Server name for tool prefixing |
| `host` | `str` |  | Server hostname |
| `port` | `int` | `4433` | Server port (default 4433, standard QUIC port) |
| `cert_path` | `Optional[str]` | `None` | Path to TLS certificate |
| `ca_cert_path` | `Optional[str]` | `None` | Path to CA certificate for verification |
| `insecure` | `bool` | `False` | Skip certificate verification (dev only!) |
| `serialization` | `str` | `'msgpack'` | "json", "msgpack", or "protobuf" |
| `enable_0rtt` | `bool` | `True` | Enable 0-RTT fast reconnection |
| `session_ticket_path` | `Optional[str]` | `None` | Path to store session tickets for 0-RTT |
| `**kwargs` |  | `{}` |  |

Returns: `MCPServerConfig` — MCPServerConfig configured for QUIC transport

## Function `generate_self_signed_cert`

Generate self-signed certificate for development.
For production, use proper certificates from a CA.

`generate_self_signed_cert(cert_path: str = 'cert.pem', key_path: str = 'key.pem', hostname: str = 'localhost', days: int = 365) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cert_path` | `str` | `'cert.pem'` |  |
| `key_path` | `str` | `'key.pem'` |  |
| `hostname` | `str` | `'localhost'` |  |
| `days` | `int` | `365` |  |
