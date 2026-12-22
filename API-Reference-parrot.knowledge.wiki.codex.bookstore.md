# parrot.knowledge.wiki.codex.bookstore

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/codex/bookstore.py)

Managed Bookstore MCP and skill installation for Codex.

## Alias `BOOKSTORE_SKILL`

Re-exported from [`parrot.knowledge.wiki.codex.bookstore_assets.BOOKSTORE_SKILL`](API-Reference-parrot.knowledge.wiki.codex.bookstore_assets).

## Attribute `BOOKSTORE_SKIPPED`

## Attribute `MCP_BEGIN`

## Attribute `MCP_END`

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
| `root` | `Path` |  | Project root. |
| `portable` | `bool` | `False` | Emit the portable (no absolute path) bookstore table. |

Returns: `list[str]`

## Function `mcp_block`

Managed bookstore MCP table.

Baked (default): the installer interpreter + explicit target cwd (unchanged).
Portable (FEAT-633): the ``bookstore`` console script, no ``sys.executable`` and no ``cwd``.

`mcp_block(root: Path, *, portable: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `portable` | `bool` | `False` |  |

Returns: `str`

## Alias `resolve_locations`

Re-exported from [`parrot.knowledge.bookstore.config.resolve_locations`](API-Reference-parrot.knowledge.bookstore.config).

## Function `uninstall_bookstore`

Remove the managed MCP block and unmodified packaged skill only.

`uninstall_bookstore(root: Path) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `list[str]`
