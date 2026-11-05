# parrot.plugins.importer

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/plugins/importer.py)

## Class `PluginImporter`

A custom importer to load plugins from a specified directory.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `package_name` |  |  |  |
| `plugins_path` |  |  |  |

### Method `PluginImporter.find_spec`

`find_spec(fullname, path, target=None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fullname` |  |  |  |
| `path` |  |  |  |
| `target` |  | `None` |  |

### Method `PluginImporter.create_module`

`create_module(spec)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` |  |  |  |

### Method `PluginImporter.exec_module`

`exec_module(module)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `module` |  |  |  |

## Function `list_plugins`

List all available plugins in a subdirectory.

`list_plugins(plugin_subdir: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plugin_subdir` | `str` |  | Subdirectory name (e.g., 'agents', 'tools') |

Returns: `list[str]` — List of plugin module names (without .py extension)
