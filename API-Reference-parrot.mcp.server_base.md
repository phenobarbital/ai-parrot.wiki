# parrot.mcp.server_base

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/mcp/server_base.py)

Core MCP server base — tool registration + JSON-RPC handlers only.

This module holds the transport-agnostic, dependency-light half of the
MCP server hierarchy (FEAT-403). It has zero dependency on aiohttp, auth,
or resources — those remain server-only concerns handled by
``RemoteMCPServerBase`` in ``ai-parrot-server``.

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Attribute `DEFAULT_PROTOCOL_VERSION`

Type: `str`

## Attribute `LATEST_PROTOCOL_VERSION`

Type: `str`

## Class `LocalServerConfig`

Lightweight config for local-only MCP servers.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'parrot-mcp-local'` |  |
| `version` | `str` | `'1.0.0'` |  |
| `description` | `str` | `''` |  |
| `log_level` | `str` | `'WARNING'` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'parrot-mcp-local'` |  |
| `version` | `str` | `'1.0.0'` |  |
| `description` | `str` | `''` |  |
| `log_level` | `str` | `'WARNING'` |  |

## Class `MCPServerBase`

Base class for MCP servers (core, transport-agnostic).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `LocalServerConfig` |  |  |
| `execution_context` | `Optional[ToolExecutionContext]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tools` | `dict[str, MCPToolAdapter]` |  |

### Method `MCPServerBase.register_tool`

Register an AI-Parrot tool with the MCP server.

`register_tool(tool: AbstractTool)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool` | `AbstractTool` |  |  |

### Method `MCPServerBase.register_tools`

Register multiple tools.

`register_tools(tools: list[AbstractTool])`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tools` | `list[AbstractTool]` |  |  |

### Method `MCPServerBase.handle_initialize`

Handle MCP initialize request.

`handle_initialize(params: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `params` | `dict[str, Any]` |  |  |

Returns: `dict[str, Any]`

### Method `MCPServerBase.handle_tools_list`

Handle tools/list request.

`handle_tools_list(params: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `params` | `dict[str, Any]` |  |  |

Returns: `dict[str, Any]`

### Method `MCPServerBase.handle_tools_call`

Handle tools/call request.

`handle_tools_call(params: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `params` | `dict[str, Any]` |  |  |

Returns: `dict[str, Any]`

### Method `MCPServerBase.start`

Start the MCP server.

`start()`

### Method `MCPServerBase.stop`

Stop the MCP server.

`stop()`

## Alias `MCPToolAdapter`

Re-exported from [`parrot.mcp.adapter.MCPToolAdapter`](API-Reference-parrot.mcp.adapter).

## Attribute `SUPPORTED_PROTOCOL_VERSIONS`

Type: `tuple[str, ...]`

## Alias `ToolExecutionContext`

Re-exported from [`parrot.mcp.adapter.ToolExecutionContext`](API-Reference-parrot.mcp.adapter).

## Function `negotiate_protocol_version`

Negotiate the MCP protocol revision for an ``initialize`` request.

`negotiate_protocol_version(requested: str | None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requested` | `str \| None` |  | The ``protocolVersion`` sent by the client, if any. |

Returns: `str` — The requested version when supported; the latest supported version when the client asked for an unknown one; the legacy default when the client sent no version at all.
