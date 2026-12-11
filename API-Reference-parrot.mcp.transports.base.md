# parrot.mcp.transports.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/mcp/transports/base.py)

## Alias `APIKeyStore`

Re-exported from [`parrot.mcp.oauth_server.APIKeyStore`](API-Reference-parrot.mcp.oauth_server).

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `AuthMethod`

Re-exported from [`parrot.mcp.config.AuthMethod`](API-Reference-parrot.mcp.config).

## Alias `ExternalOAuthValidator`

Re-exported from [`parrot.mcp.oauth_server.ExternalOAuthValidator`](API-Reference-parrot.mcp.oauth_server).

## Alias `LocalServerConfig`

Re-exported from [`parrot.mcp.server_base.LocalServerConfig`](API-Reference-parrot.mcp.server_base).

## Alias `MCPResource`

Re-exported from [`parrot.mcp.resources.MCPResource`](API-Reference-parrot.mcp.resources).

## Attribute `MCPServerBase`

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.config.MCPServerConfig`](API-Reference-parrot.mcp.config).

## Alias `OAuthAuthorizationServer`

Re-exported from [`parrot.mcp.oauth_server.OAuthAuthorizationServer`](API-Reference-parrot.mcp.oauth_server).

## Class `RemoteMCPServerBase`

Base class for remote (network) MCP servers.

Inherits tool registration and JSON-RPC handlers from core's
``MCPServerBase`` (FEAT-403) and adds the remote-only concerns:
authentication, resources, and aiohttp-backed request handling.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MCPServerConfig` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `resources` | `dict[str, MCPResource]` |  |
| `resource_handlers` | `dict[str, Callable[[str], Awaitable[str \| bytes]]]` |  |
| `oauth_server` | `OAuthAuthorizationServer \| None` |  |
| `api_key_store` | `APIKeyStore \| None` |  |
| `external_oauth` | `ExternalOAuthValidator \| None` |  |

### Method `RemoteMCPServerBase.register_resource`

Register a resource with the MCP server.

`register_resource(resource: MCPResource, read_handler: Callable[[str], Awaitable[str | bytes]])`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resource` | `MCPResource` |  | The MCPResource definition |
| `read_handler` | `Callable[[str], Awaitable[str \| bytes]]` |  | Async function that takes the URI and returns content |

### Method `RemoteMCPServerBase.register_tool`

Register an AI-Parrot tool with the MCP server (with filtering).

`register_tool(tool: AbstractTool)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool` | `AbstractTool` |  |  |

### Method `RemoteMCPServerBase.handle_resources_list`

Handle resources/list request.

`handle_resources_list(params: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `params` | `dict[str, Any]` |  |  |

Returns: `dict[str, Any]`

### Method `RemoteMCPServerBase.handle_resources_read`

Handle resources/read request.

`handle_resources_read(params: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `params` | `dict[str, Any]` |  |  |

Returns: `dict[str, Any]`

### Method `RemoteMCPServerBase.handle_prompts_list`

Handle prompts/list request.

`handle_prompts_list(params: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `params` | `dict[str, Any]` |  |  |

Returns: `dict[str, Any]`

## Alias `WELL_KNOWN_PRM_PATH`

Re-exported from [`parrot.mcp.oauth_server.WELL_KNOWN_PRM_PATH`](API-Reference-parrot.mcp.oauth_server).
