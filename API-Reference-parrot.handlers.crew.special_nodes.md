# parrot.handlers.crew.special_nodes

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/crew/special_nodes.py)

Curated special-node catalog for the crew builder UI.

Exposes the list of "special nodes" — crew members that are not LLM agents
(e.g. the deterministic tool-execution node). The frontend uses this
catalog to present non-agent node types when composing a crew.

Mirrors the curated-catalog pattern of ``tool_catalog.py``: entries are
hand-picked and carry display metadata plus a JSON-Schema-ish
``config_schema`` fragment describing the node's configuration.

## Attribute `CREW_SPECIAL_NODE_CATALOG`

Type: `List[Dict[str, Any]]`

## Class `CrewSpecialNodeCatalogHandler`

Returns the curated special-node catalog for the crew builder UI.

### Method `CrewSpecialNodeCatalogHandler.post_init`

`post_init(*args, **kwargs) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `CrewSpecialNodeCatalogHandler.get`

Return the curated special-node catalog as a JSON array.

`get() -> Any`

Returns: `Any`
