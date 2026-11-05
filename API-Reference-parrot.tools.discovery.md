# parrot.tools.discovery

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/tools/discovery.py)

Multi-source tool discovery for ToolManager.

Two strategies:
1. FAST (declarative): Read TOOL_REGISTRY dicts from each source — no imports needed
2. FULL (walk): pkgutil.walk_packages — imports everything, finds all AbstractTool subclasses

Default: FAST for installed packages, FULL for plugins/ only.

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Attribute `DEFAULT_SOURCES`

## Attribute `WALK_SOURCES`

## Function `discover_all`

Combined discovery: fast registry + walk for plugins.

Returns dict where values are either:
- str (dotted path, from registry — lazy, not yet imported)
- Type (class, from walk — already imported)

`discover_all(sources: list[str] | None = None) -> Dict[str, Union[str, Type]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sources` | `list[str] \| None` | `None` |  |

Returns: `Dict[str, Union[str, Type]]`

## Function `discover_from_registry`

Fast discovery: read TOOL_REGISTRY dicts from package __init__.py.

`discover_from_registry(sources: list[str] | None = None) -> Dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sources` | `list[str] \| None` | `None` |  |

Returns: `Dict[str, str]` — Dict[tool_name, dotted_path_to_class]

## Function `discover_from_walk`

Full discovery: walk packages and find all AbstractTool/AbstractToolkit subclasses.
Used for plugins/ where maintaining a registry is impractical.

`discover_from_walk(sources: list[str] | None = None, filter_fn: Callable[[type], bool] | None = None) -> Dict[str, Type[Union[AbstractTool, AbstractToolkit]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sources` | `list[str] \| None` | `None` |  |
| `filter_fn` | `Callable[[type], bool] \| None` | `None` |  |

Returns: `Dict[str, Type[Union[AbstractTool, AbstractToolkit]]]` — Dict[tool_name, tool_class]

## Attribute `logger`

## Function `resolve_class`

Resolve a dotted path string to an actual class.

`resolve_class(dotted_path: str) -> Type`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dotted_path` | `str` |  | e.g., "parrot_tools.jira.toolkit.JiraToolkit" |

Returns: `Type` — The class object
