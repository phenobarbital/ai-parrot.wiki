# parrot.knowledge.wiki.claude_code.bookstore

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/wiki/claude_code/bookstore.py)

Managed Bookstore MCP and skill installation for Claude Code.

Mirrors ``codex/bookstore.py``, adapted to Claude Code's JSON
``.mcp.json`` shape and its ``.claude/skills/<name>/SKILL.md``
skill-file convention (in place of Codex's TOML MCP table and
``.agents/skills/`` layout).

## Alias `BOOKSTORE_SKILL`

Re-exported from [`parrot.knowledge.wiki.claude_code.bookstore_assets.BOOKSTORE_SKILL`](API-Reference-parrot.knowledge.wiki.claude_code.bookstore_assets).

## Attribute `BOOKSTORE_SKIPPED`

## Attribute `SKILL_PATH`

## Function `bookstore_status`

Report configured server and discoverable skill, including user-owned ones.

`bookstore_status(root: Path) -> dict[str, bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `dict[str, bool]`

## Function `install_bookstore`

Install for an existing library; report (not install) when none exists.

`install_bookstore(root: Path, *, portable: bool = False) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `portable` | `bool` | `False` |  |

Returns: `list[str]`

## Function `mcp_json_entry`

Build the managed ``.mcp.json`` entry for the bookstore MCP server.

`mcp_json_entry(root: Path, *, portable: bool = False) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Project root (baked mode pins it as ``cwd``). |
| `portable` | `bool` | `False` | Emit ``{"command": "bookstore", "args": ["mcp"], "env": {}}`` — no ``sys.executable`` pin and no absolute ``cwd`` (the host's cwd scopes the library). |

Returns: `dict`

## Alias `resolve_locations`

Re-exported from [`parrot.knowledge.bookstore.config.resolve_locations`](API-Reference-parrot.knowledge.bookstore.config).

## Function `uninstall_bookstore`

Remove the managed MCP entry and unmodified packaged skill only.

`uninstall_bookstore(root: Path) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `list[str]`
