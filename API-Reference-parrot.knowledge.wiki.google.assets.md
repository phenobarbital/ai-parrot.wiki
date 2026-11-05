# parrot.knowledge.wiki.google.assets

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/google/assets.py)

Managed assets for Google Antigravity / Gemini CLI WikiToolkit integration.

## Attribute `AGENTS_BEGIN`

## Attribute `AGENTS_END`

## Attribute `ALT_SKILL_PATH`

## Attribute `CONVENTIONS_BEGIN`

## Attribute `CONVENTIONS_END`

## Attribute `GEMINI_PATH`

## Attribute `GEMINI_SECTION`

## Attribute `NUDGE`

## Attribute `PLUGIN_DIR`

## Attribute `PORTABLE_TOOLKIT_CONFIG`

## Attribute `SKILL`

## Attribute `SKILL_PATH`

## Alias `ToolkitSection`

Re-exported from [`parrot.mcp.toolkit_config.ToolkitSection`](API-Reference-parrot.mcp.toolkit_config).

## Function `bookstore_mcp_entry`

Build bookstore PageIndex MCP server entry for Antigravity.

Portable (FEAT-633): ``{"command": "bookstore", "args": ["mcp"]}`` — no ``sys.executable``, no
``cwd`` and no environment snapshot (its values are machine paths).

`bookstore_mcp_entry(root: Path, *, portable: bool = False) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `portable` | `bool` | `False` |  |

Returns: `dict[str, Any]`

## Function `conventions_section`

Managed `## Project conventions` block rendered from the repo's `.agent/rules/` (FEAT-553).

`conventions_section(root: Path) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `str`

## Function `default_mcp_config_path`

Return the user-level Antigravity MCP configuration path (~/.gemini/config/mcp_config.json).

`default_mcp_config_path() -> Path`

Returns: `Path`

## Function `plugin_manifest`

Manifest for .agents/plugins/parrot/plugin.json.

`plugin_manifest() -> dict[str, Any]`

Returns: `dict[str, Any]`

## Function `resolve_binary`

Resolve a project-venv binary, then PATH, then bare name.

`resolve_binary(root: Path, name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `name` | `str` |  |  |

Returns: `str`

## Alias `script_path`

Re-exported from [`parrot.launcher.script_path`](API-Reference-parrot.launcher).

## Function `toolkit_mcp_entries`

Build dictionary of parrot-<name> MCP server entries for enabled toolkits.

Baked: each entry's ``args`` pins an absolute ``--config`` pointing at
``<root>/.parrot/mcp-toolkits.yaml`` (FEAT-556), alongside ``cwd``.
Portable (FEAT-633): bare ``parrot`` command, relative ``--config``, no ``cwd``.

`toolkit_mcp_entries(root: Path, sections: dict[str, ToolkitSection], *, portable: bool = False) -> dict[str, dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `sections` | `dict[str, ToolkitSection]` |  |  |
| `portable` | `bool` | `False` |  |

Returns: `dict[str, dict[str, Any]]`

## Function `wikitoolkit_mcp_entry`

Build the wikitoolkit MCP server entry for Antigravity.

Portable (FEAT-633): ``{"command": "wikitoolkit", "args": ["mcp"]}`` — no absolute ``cwd``,
so the USER-GLOBAL config holds one entry valid for every repository. No project pin is
emitted: Antigravity passes ``${workspaceFolder}`` through unexpanded (spike S3), and an env value would
have to be root-specific, breaking byte-identity across roots.

`wikitoolkit_mcp_entry(root: Path, *, portable: bool = False) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `portable` | `bool` | `False` |  |

Returns: `dict[str, Any]`
