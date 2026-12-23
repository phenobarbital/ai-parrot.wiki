# parrot.tools.json_tool

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/tools/json_tool.py)

Serialize JSON data using a tool schema compatible with strict function calling.

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Class `ToJsonArgs`

Advertise JSON text while accepting legacy Python containers at runtime.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Annotated[Union[str, Dict[str, Any], List[Any]], WithJsonSchema({type: string})]` |  | Data to convert to JSON. Send objects and arrays as a JSON-encoded string; plain text is also accepted. |

## Class `ToJsonTool`

Tool to convert data to JSON using datamodel.parsers.json.

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).
