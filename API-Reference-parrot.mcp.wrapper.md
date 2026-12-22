# parrot.mcp.wrapper

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/mcp/wrapper.py)

## Alias `SimpleMCPServer`

Re-exported from [`parrot.mcp.simple_server.SimpleMCPServer`](API-Reference-parrot.mcp.simple_server).

## Function `load_server_from_config`

Load a SimpleMCPServer instance from a YAML configuration file.

`load_server_from_config(config_path: str) -> SimpleMCPServer`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config_path` | `str` |  |  |

Returns: `SimpleMCPServer`

## Function `load_tool_class`

Dynamic loading of a tool class by its class name.

Resolution order:
1. parrot.tools.<lowercase_name>           (top-level module)
2. parrot.tools.<lowercase_name>.bundle     (bundle convention)
3. parrot.tools.<lowercase_name>.<lowercase_name>
4. parrot.tools.<subpackage>                (sub-package __init__ re-exports)
5. parrot.tools  (top-level __getattr__ / re-exports)

`load_tool_class(tool_name: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |

## Function `resolve_config_value`

Resolve a configuration value against navconfig / os.environ.

Resolution priority:

1. If *value* is a string that looks like an env-var name (all-uppercase +
   underscores), resolve it via :func:`_resolve_env_value`.
2. If *value* is ``None``, attempt the ``{TOOL_NAME}_{KEY}`` convention.
3. Return the original value unchanged otherwise.

`resolve_config_value(tool_name: str, key: str, value: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  | Logical name of the tool/server (used for convention fallback). |
| `key` | `str` |  | Configuration key name (used for convention fallback). |
| `value` | `Any` |  | Raw value from YAML. |

Returns: `Any` — Resolved value, or the original value when no resolution is found.
