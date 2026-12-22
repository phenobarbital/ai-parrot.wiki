# parrot.knowledge.wiki.remote

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/remote.py)

Minimal MCP Streamable HTTP client for one remote wiki mount (FEAT-569).

## Attribute `PROTOCOL_VERSION`

## Attribute `READ_ONLY_TOOLS`

Type: `frozenset[str]`

## Class `RemoteWikiClient`

JSON-RPC over MCP Streamable HTTP: initialize, list, and call tools.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `remote` | `WikiRemoteConfig` |  |  |
| `actor` | `str` |  |  |
| `session` | `aiohttp.ClientSession \| None` | `None` |  |

### Method `RemoteWikiClient.initialize`

Initialize the MCP session and acknowledge the initialized notification.

`initialize() -> dict[str, Any]`

Returns: `dict[str, Any]`

### Method `RemoteWikiClient.list_tools`

Return the tools advertised by the remote wiki.

`list_tools() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `RemoteWikiClient.call_tool`

Call a tool, retrying once after session expiry only for read-only tools.

`call_tool(name: str, arguments: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `arguments` | `dict[str, Any]` |  |  |

Returns: `dict[str, Any]`

### Method `RemoteWikiClient.call_tool_text`

Call a tool and join the text values in its MCP content envelope.

`call_tool_text(name: str, arguments: dict[str, Any]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `arguments` | `dict[str, Any]` |  |  |

Returns: `str`

### Method `RemoteWikiClient.close`

Close the client-owned HTTP session.

`close() -> None`

## Class `RemoteWikiError`

Typed failure raised while communicating with a remote wiki.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  |  |
| `message` | `str` |  |  |
| `url` | `str` | `''` |  |
| `status` | `int \| None` | `None` |  |

## Alias `WikiRemoteConfig`

Re-exported from [`parrot.knowledge.wiki.project.WikiRemoteConfig`](API-Reference-parrot.knowledge.wiki.project).

## Attribute `logger`
