# parrot.mcp.toolkit_server

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/mcp/toolkit_server.py)

Toolkit MCP server factory for local stdio servers.

FEAT-485: Creates a StdioMCPServer for any AbstractToolkit-based class,
with optional LLM wiring and tool filtering (include/exclude/llm_dependent).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Alias `LocalServerConfig`

Re-exported from [`parrot.mcp.server_base.LocalServerConfig`](API-Reference-parrot.mcp.server_base).

## Alias `StdioMCPServer`

Re-exported from [`parrot.mcp.local_server.StdioMCPServer`](API-Reference-parrot.mcp.local_server).

## Function `create_toolkit_mcp_server`

Create a stdio MCP server for a toolkit.

Loads config from `.parrot/mcp-toolkits.yaml`, resolves the toolkit class,
instantiates it with optional LLM support, filters tools by include/exclude
and LLM availability, and registers them on a StdioMCPServer.

All imports happen inside a contextlib.redirect_stdout(sys.stderr) block
to ensure stdout remains a pure JSON-RPC channel.

`create_toolkit_mcp_server(name: str, root: Optional[Path] = None, *, login_file: Optional[Path] = None, **overrides: Any) -> StdioMCPServer`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Toolkit name (e.g., "memory", "scraping", "custom"). |
| `root` | `Optional[Path]` | `None` | Project root. Defaults to current working directory. |
| `login_file` | `Optional[Path]` | `None` | Optional login file used to bind the CLI principal at server start. |
| `**overrides` | `Any` | `{}` | CLI passthrough: - config_path: Override config file path (else `.parrot/mcp-toolkits.yaml`). - include: Whitelist of tool names (overrides section's include). - exclude: Blacklist of tool names (overrides section's exclude). |

Returns: `StdioMCPServer` — StdioMCPServer configured with the toolkit's (filtered) tools.

Raises:

- `ValueError` — If the name is unknown, config is invalid, or toolkit
instantiation fails. Error messages name the offending section,
file path, and dependency.
- `ImportError` — If the toolkit class cannot be resolved (e.g., missing
extra of ai-parrot-tools); the error names the extra to install.

## Alias `load_toolkits_config`

Re-exported from [`parrot.mcp.toolkit_config.load_toolkits_config`](API-Reference-parrot.mcp.toolkit_config).

## Attribute `logger`
