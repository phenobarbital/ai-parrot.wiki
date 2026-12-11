# parrot.mcp.resources

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/mcp/resources.py)

## Class `MCPResource`

Represents an MCP Resource.

Resources are read-only data sources exposed by the server.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `str` |  |  |
| `name` | `str` |  |  |
| `description` | `str \| None` | `None` |  |
| `mime_type` | `str \| None` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `str` |  |  |
| `name` | `str` |  |  |
| `description` | `str \| None` | `None` |  |
| `mime_type` | `str \| None` | `None` |  |

### Method `MCPResource.to_dict`

Convert to MCP protocol dictionary.

`to_dict() -> dict[str, Any]`

Returns: `dict[str, Any]`
