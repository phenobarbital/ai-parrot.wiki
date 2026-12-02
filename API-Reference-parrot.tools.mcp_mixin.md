# parrot.tools.mcp_mixin

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/tools/mcp_mixin.py)

MCP Tool Manager Mixin - Adds MCP server capabilities to ToolManager.

This mixin provides methods to:
- Add/remove MCP servers
- Register MCP tools as proxy tools
- Generate OpenAI-like MCP definitions for native injection
- Manage MCP server configurations

## Alias `MCPClient`

Re-exported from [`parrot.mcp.integration.MCPClient`](API-Reference-parrot.mcp.integration).

## Alias `MCPServerConfig`

Re-exported from [`parrot.mcp.client.MCPClientConfig`](API-Reference-parrot.mcp.client).

## Class `MCPToolManagerMixin`

Mixin to add MCP capabilities to ToolManager.

This mixin adds the following capabilities:
- Connect to MCP servers (HTTP, SSE, WebSocket, stdio, QUIC)
- Register MCP tools as proxy tools in the ToolManager
- Generate OpenAI-compatible MCP definitions
- Manage server lifecycle (connect, disconnect, reconfigure)

### Method `MCPToolManagerMixin.add_mcp_server`

Add MCP server with context-aware tool registration.

Connects to an MCP server and registers its tools as proxy tools
in this ToolManager. The tools are filtered based on the config's
allowed_tools, blocked_tools, and tool_filter settings.

`add_mcp_server(config: 'MCPServerConfig', context: Optional['ReadonlyContext'] = None) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `'MCPServerConfig'` |  | MCPServerConfig with connection and filtering options |
| `context` | `Optional['ReadonlyContext']` | `None` | Optional ReadonlyContext for dynamic filtering decisions |

Returns: `List[str]` — List of registered tool names (prefixed with mcp_{server_name}_)

Raises:

- `MCPConnectionError` — If connection to server fails

### Method `MCPToolManagerMixin.add_database_mcp`

Add a database MCP server using the genai-toolbox.

`add_database_mcp(name: str, project_id: str, toolbox_path: str = './toolbox', database_type: str = 'bigquery', context: Optional['ReadonlyContext'] = None, extra_env: Optional[Dict[str, str]] = None) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Name for the MCP server instance |
| `project_id` | `str` |  | GCP Project ID to use |
| `toolbox_path` | `str` | `'./toolbox'` | Path to the toolbox binary (default: ./toolbox) |
| `database_type` | `str` | `'bigquery'` | Type of database (default: bigquery) |
| `context` | `Optional['ReadonlyContext']` | `None` | Optional context for filtering |
| `extra_env` | `Optional[Dict[str, str]]` | `None` | Optional extra environment variables |

Returns: `List[str]` — List of registered tool names

### Method `MCPToolManagerMixin.add_github_mcp`

Add GitHub MCP server using npx.

`add_github_mcp(name: str = 'github', personal_access_token: Optional[str] = None, context: Optional['ReadonlyContext'] = None, **kwargs) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'github'` | Server name (default: "github") |
| `personal_access_token` | `Optional[str]` | `None` | GitHub PAT. If None, checks GITHUB_PERSONAL_ACCESS_TOKEN env var. |
| `context` | `Optional['ReadonlyContext']` | `None` | Optional context for filtering |
| `**kwargs` |  | `{}` | Additional config arguments |

Returns: `List[str]` — List of registered tool names

Raises:

- `ValueError` — If token is missing

### Method `MCPToolManagerMixin.add_github_remote_mcp`

Add GitHub Remote MCP server (insiders) via HTTP.

`add_github_remote_mcp(name: str = 'github-remote', personal_access_token: Optional[str] = None, toolsets: Union[List[str], str] = 'repos,issues', readonly: bool = True, lockdown: bool = False, context: Optional['ReadonlyContext'] = None, **kwargs) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'github-remote'` | Server name (default: "github-remote") |
| `personal_access_token` | `Optional[str]` | `None` | GitHub PAT. If None, checks GITHUB_PERSONAL_ACCESS_TOKEN. |
| `toolsets` | `Union[List[str], str]` | `'repos,issues'` | List or comma-separated string of toolsets (default: "repos,issues") |
| `readonly` | `bool` | `True` | Whether to run in readonly mode (default: True) |
| `lockdown` | `bool` | `False` | Whether to run in lockdown mode (default: False) |
| `context` | `Optional['ReadonlyContext']` | `None` | Optional context for filtering |
| `**kwargs` |  | `{}` | Additional config arguments |

Returns: `List[str]` — List of registered tool names

Raises:

- `ValueError` — If token is missing

### Method `MCPToolManagerMixin.remove_mcp_server`

Remove an MCP server and unregister its tools.

Disconnects from the specified MCP server and removes all tools
that were registered from it.

`remove_mcp_server(server_name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `server_name` | `str` |  | Name of the MCP server to remove |

Returns: `bool` — True if server was removed, False if not found

### Method `MCPToolManagerMixin.reconfigure_mcp_server`

Reconfigure an existing MCP server with new settings.

This removes the existing server and re-adds it with new configuration.
Useful for changing auth tokens, allowed tools, etc.

`reconfigure_mcp_server(config: 'MCPServerConfig', context: Optional['ReadonlyContext'] = None) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `'MCPServerConfig'` |  | New MCPServerConfig (name must match existing server) |
| `context` | `Optional['ReadonlyContext']` | `None` | Optional ReadonlyContext for filtering |

Returns: `List[str]` — List of newly registered tool names

### Method `MCPToolManagerMixin.disconnect_all_mcp`

Disconnect from all MCP servers and unregister their tools.

Cleanly disconnects all MCP server connections and removes all
associated proxy tools from this ToolManager.  Safe to call at
session teardown or during a full reset.

`disconnect_all_mcp()`

### Method `MCPToolManagerMixin.list_mcp_servers`

List all connected MCP server names.

`list_mcp_servers() -> List[str]`

Returns: `List[str]` — List of server names that are currently connected

### Method `MCPToolManagerMixin.get_mcp_client`

Get MCP client by server name.

`get_mcp_client(server_name: str) -> Optional['MCPClient']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `server_name` | `str` |  | Name of the server |

Returns: `Optional['MCPClient']` — MCPClient instance or None if not found

### Method `MCPToolManagerMixin.get_mcp_config`

Get MCP server configuration by name.

`get_mcp_config(server_name: str) -> Optional['MCPServerConfig']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `server_name` | `str` |  | Name of the server |

Returns: `Optional['MCPServerConfig']` — MCPServerConfig or None if not found

### Method `MCPToolManagerMixin.get_openai_mcp_definitions`

Get OpenAI-compatible MCP tool definitions.

Generates definitions in the format OpenAI accepts for native MCP
server injection. Only servers with HTTP-based transports (http, sse,
websocket) are included since OpenAI doesn't support stdio.

The returned format is:
```python
{
    "type": "mcp",
    "server_label": "server_name",
    "server_description": "...",  # optional
    "server_url": "https://...",
    "require_approval": "never" | "always",
    "allowed_tools": [...],  # optional
    "headers": {...}  # optional
}
```

`get_openai_mcp_definitions(server_names: Optional[List[str]] = None) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `server_names` | `Optional[List[str]]` | `None` | Optional list of server names to include.          If None, includes all HTTP-based servers. |

Returns: `List[Dict[str, Any]]` — List of OpenAI-compatible MCP definitions

### Method `MCPToolManagerMixin.get_mcp_tools`

Get all MCP tools, optionally filtered by server.

`get_mcp_tools(server_name: Optional[str] = None) -> List[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `server_name` | `Optional[str]` | `None` | Optional server name to filter by.         If None, returns all MCP tools. |

Returns: `List[Any]` — List of MCPToolProxy instances

### Method `MCPToolManagerMixin.has_mcp_servers`

Check if any MCP servers are connected.

`has_mcp_servers() -> bool`

Returns: `bool` — True if at least one MCP server is connected

### Method `MCPToolManagerMixin.get_mcp_server_info`

Get detailed information about all connected MCP servers.

`get_mcp_server_info() -> Dict[str, Dict[str, Any]]`

Returns: `Dict[str, Dict[str, Any]]` — Dictionary mapping server names to info dicts containing: - transport: Transport type (http, sse, stdio, etc.) - url: Server URL (if applicable) - tool_count: Number of tools registered from this server - connected: Whether client is connected

## Alias `ReadonlyContext`

Re-exported from [`parrot.mcp.context.ReadonlyContext`](API-Reference-parrot.mcp.context).
