# parrot.knowledge.wiki.google.bookstore

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/google/bookstore.py)

Managed Bookstore PageIndex MCP and skill installation for Google Antigravity.

## Attribute `ALT_BOOKSTORE_SKILL_PATH`

## Alias `BOOKSTORE_SKILL`

Re-exported from [`parrot.knowledge.wiki.google.bookstore_assets.BOOKSTORE_SKILL`](API-Reference-parrot.knowledge.wiki.google.bookstore_assets).

## Attribute `BOOKSTORE_SKIPPED`

## Attribute `SKILL_PATH`

## Alias `assets`

Re-exported from [`parrot.knowledge.wiki.google.assets`](API-Reference-parrot.knowledge.wiki.google).

## Function `bookstore_status`

Report configured Bookstore server and discoverable skill.

`bookstore_status(root: Path, mcp_path: Optional[Path] = None) -> dict[str, bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `mcp_path` | `Optional[Path]` | `None` |  |

Returns: `dict[str, bool]`

## Function `install_bookstore`

Install Bookstore PageIndex MCP and skill when an indexed library exists.

`install_bookstore(root: Path, mcp_path: Optional[Path] = None, *, portable: bool = False) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `mcp_path` | `Optional[Path]` | `None` |  |
| `portable` | `bool` | `False` |  |

Returns: `list[str]`

## Alias `resolve_locations`

Re-exported from [`parrot.knowledge.bookstore.config.resolve_locations`](API-Reference-parrot.knowledge.bookstore.config).

## Function `uninstall_bookstore`

Remove managed Bookstore MCP entry and unmodified packaged skill.

`uninstall_bookstore(root: Path, mcp_path: Optional[Path] = None) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `mcp_path` | `Optional[Path]` | `None` |  |

Returns: `list[str]`
