# parrot.plugins

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/plugins/__init__.py)

## Alias `AGENTS_DIR`

Re-exported from [`parrot.conf.AGENTS_DIR`](API-Reference-parrot.conf).

## Alias `PLUGINS_DIR`

Re-exported from [`parrot.conf.PLUGINS_DIR`](API-Reference-parrot.conf).

## Alias `PluginImporter`

Re-exported from [`parrot.plugins.importer.PluginImporter`](API-Reference-parrot.plugins.importer).

## Attribute `agents_dir`

## Attribute `agents_dir_str`

## Function `dynamic_import_helper`

Helper for __getattr__ to dynamically import plugin modules.

`dynamic_import_helper(package_name: str, attr_name: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `package_name` | `str` |  | Package name (e.g., 'parrot.agents') |
| `attr_name` | `str` |  | Attribute being accessed (e.g., 'HRAgent') |

Raises:

- `AttributeError` — If the attribute cannot be found

## Attribute `init_file`

## Attribute `plugins_dir_str`

## Function `setup_plugin_importer`

Configures a PluginImporter for any package to extend its search path.

This allows modules in both core package and plugins folder to be imported
with the same syntax.

`setup_plugin_importer(package_name: str, plugin_subdir: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `package_name` | `str` |  | Full package name (e.g., 'parrot.agents', 'parrot.tools') |
| `plugin_subdir` | `str` |  | Subdirectory name in plugins folder (e.g., 'agents', 'tools') |
