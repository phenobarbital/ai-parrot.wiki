# parrot.mcp.parrot_server

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/mcp/parrot_server.py)

Utilities for starting the MCP server inside the aiohttp application.

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Attribute `HTTP_LIKE_TRANSPORTS`

Type: `frozenset[str]`

## Alias `HttpMCPServer`

Re-exported from [`parrot.mcp.server.HttpMCPServer`](API-Reference-parrot.mcp.server).

## Alias `MCPServer`

Re-exported from [`parrot.mcp.server.MCPServer`](API-Reference-parrot.mcp.server).

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.server.MCPServerConfig`](API-Reference-parrot.mcp.server).

## Alias `MCP_SERVER_DESCRIPTION`

Re-exported from [`parrot.conf.MCP_SERVER_DESCRIPTION`](API-Reference-parrot.conf).

## Alias `MCP_SERVER_HOST`

Re-exported from [`parrot.conf.MCP_SERVER_HOST`](API-Reference-parrot.conf).

## Alias `MCP_SERVER_LOG_LEVEL`

Re-exported from [`parrot.conf.MCP_SERVER_LOG_LEVEL`](API-Reference-parrot.conf).

## Alias `MCP_SERVER_NAME`

Re-exported from [`parrot.conf.MCP_SERVER_NAME`](API-Reference-parrot.conf).

## Alias `MCP_SERVER_PORT`

Re-exported from [`parrot.conf.MCP_SERVER_PORT`](API-Reference-parrot.conf).

## Alias `MCP_SERVER_TRANSPORT`

Re-exported from [`parrot.conf.MCP_SERVER_TRANSPORT`](API-Reference-parrot.conf).

## Alias `MCP_STARTED_TOOLS`

Re-exported from [`parrot.conf.MCP_STARTED_TOOLS`](API-Reference-parrot.conf).

## Class `ParrotMCPServer`

Manage lifecycle of multiple MCP servers (multi-transport) attached to an aiohttp app.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `transports` | `Optional[Union[str, List[str], Dict[str, TransportConfig]]]` | `None` |  |
| `host` | `Optional[str]` | `None` |  |
| `port` | `Optional[int]` | `None` |  |
| `tools` | `Optional[Dict[str, str]]` | `None` |  |
| `name` | `Optional[str]` | `None` |  |
| `description` | `Optional[str]` | `None` |  |
| `log_level` | `Optional[str]` | `None` |  |
| `allow_anonymous` | `bool` | `True` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `app` | `Optional[web.Application]` |  |
| `servers` | `Dict[str, MCPServer]` |  |

### Method `ParrotMCPServer.setup`

Register lifecycle hooks inside the aiohttp application.

`setup(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |

### Method `ParrotMCPServer.on_startup`

Start the MCP server once aiohttp finishes bootstrapping.

`on_startup(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |

### Method `ParrotMCPServer.on_shutdown`

Stop the MCP server when aiohttp starts shutting down.

`on_shutdown(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |

## Attribute `STREAMABLE_TRANSPORTS`

Type: `frozenset[str]`

## Alias `SseMCPServer`

Re-exported from [`parrot.mcp.server.SseMCPServer`](API-Reference-parrot.mcp.server).

## Alias `StreamableHttpMCPServer`

Re-exported from [`parrot.mcp.server.StreamableHttpMCPServer`](API-Reference-parrot.mcp.server).

## Alias `TransportConfig`

Re-exported from [`parrot.mcp.config.TransportConfig`](API-Reference-parrot.mcp.config).
