# parrot.mcp.parrot_server

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/mcp/parrot_server.py)

Utilities for starting the MCP server inside the aiohttp application.

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](ref:parrot.tools.abstract).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](ref:parrot.tools.toolkit).

## Attribute `HTTP_LIKE_TRANSPORTS`

Type: `frozenset[str]`

## Alias `HttpMCPServer`

Re-exported from [`parrot.mcp.server.HttpMCPServer`](ref:parrot.mcp.server).

## Alias `MCPServer`

Re-exported from [`parrot.mcp.server.MCPServer`](ref:parrot.mcp.server).

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.server.MCPServerConfig`](ref:parrot.mcp.server).

## Alias `MCP_SERVER_DESCRIPTION`

Re-exported from [`parrot.conf.MCP_SERVER_DESCRIPTION`](ref:parrot.conf).

## Alias `MCP_SERVER_HOST`

Re-exported from [`parrot.conf.MCP_SERVER_HOST`](ref:parrot.conf).

## Alias `MCP_SERVER_LOG_LEVEL`

Re-exported from [`parrot.conf.MCP_SERVER_LOG_LEVEL`](ref:parrot.conf).

## Alias `MCP_SERVER_NAME`

Re-exported from [`parrot.conf.MCP_SERVER_NAME`](ref:parrot.conf).

## Alias `MCP_SERVER_PORT`

Re-exported from [`parrot.conf.MCP_SERVER_PORT`](ref:parrot.conf).

## Alias `MCP_SERVER_TRANSPORT`

Re-exported from [`parrot.conf.MCP_SERVER_TRANSPORT`](ref:parrot.conf).

## Alias `MCP_STARTED_TOOLS`

Re-exported from [`parrot.conf.MCP_STARTED_TOOLS`](ref:parrot.conf).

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

Re-exported from [`parrot.mcp.server.SseMCPServer`](ref:parrot.mcp.server).

## Alias `StreamableHttpMCPServer`

Re-exported from [`parrot.mcp.server.StreamableHttpMCPServer`](ref:parrot.mcp.server).

## Alias `TransportConfig`

Re-exported from [`parrot.mcp.config.TransportConfig`](ref:parrot.mcp.config).
