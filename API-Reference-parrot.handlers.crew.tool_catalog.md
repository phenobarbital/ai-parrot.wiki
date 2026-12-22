# parrot.handlers.crew.tool_catalog

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/crew/tool_catalog.py)

Curated tool catalog for the crew builder UI.

Exposes a hand-picked list of tools/toolkits that the frontend can present
when configuring agents inside a crew.  Each entry carries display metadata
and an optional JSON Schema fragment for user-configurable parameters.

## Attribute `CREW_TOOL_CATALOG`

Type: `List[Dict[str, Any]]`

## Class `CrewToolCatalogHandler`

Returns the curated tool catalog for the crew builder UI.

### Method `CrewToolCatalogHandler.post_init`

`post_init(*args, **kwargs) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `CrewToolCatalogHandler.get`

Return the curated crew tool catalog as a JSON array.

`get() -> Any`

Returns: `Any`
