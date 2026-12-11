# parrot.tools.registry

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/tools/registry.py)

Toolkit Registry - Registry of supported toolkits for dynamic loading.

Delegates to the multi-source discovery system. The old hardcoded
registry is replaced by TOOL_REGISTRY dicts in installed packages.

## Class `ToolkitRegistry`

Registry for supported toolkits with lazy loading.

.. deprecated::
    Use ``ToolManager`` with discovery instead. This class is
    maintained for backward compatibility.

### Method `ToolkitRegistry.get_registry`

Get the toolkit registry, initializing lazily if needed.

`get_registry() -> Dict[str, Type[AbstractToolkit]]`

Returns: `Dict[str, Type[AbstractToolkit]]`

### Method `ToolkitRegistry.get`

Get a toolkit class by canonical registry name or class name.

`get(name: str) -> Type[AbstractToolkit]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `Type[AbstractToolkit]`

### Method `ToolkitRegistry.list_toolkits`

List all available toolkit names.

`list_toolkits() -> list`

Returns: `list`

### Method `ToolkitRegistry.register`

Register a custom toolkit.

`register(name: str, toolkit_class: Type[AbstractToolkit]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `toolkit_class` | `Type[AbstractToolkit]` |  |  |

## Function `get_supported_toolkits`

Get the dictionary of supported toolkits.

`get_supported_toolkits() -> Dict[str, Type[AbstractToolkit]]`

Returns: `Dict[str, Type[AbstractToolkit]]`
