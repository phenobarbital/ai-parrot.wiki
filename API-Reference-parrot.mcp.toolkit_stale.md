# parrot.mcp.toolkit_stale

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/mcp/toolkit_stale.py)

Stale `parrot-<name>` MCP toolkit entries across the three hosts' config files (FEAT-795 M6).

## Alias `AGENT_SECTION_PREFIX`

Re-exported from [`parrot.mcp.toolkit_config.AGENT_SECTION_PREFIX`](API-Reference-parrot.mcp.toolkit_config).

## Class `StaleMcpEntry`

One stale toolkit entry: ``host``, display ``file``, ``key`` ("parrot-<name>"), ``reason``, ``detail``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `host` | `Literal['claude', 'codex', 'google']` |  |  |
| `file` | `str` |  |  |
| `key` | `str` |  |  |
| `reason` | `StaleMcpReason` |  |  |
| `detail` | `str` |  |  |

## Attribute `StaleMcpReason`

## Alias `available_templates`

Re-exported from [`parrot.mcp.toolkit_seed.available_templates`](API-Reference-parrot.mcp.toolkit_seed).

## Alias `codex_assets`

Re-exported from [`parrot.knowledge.wiki.codex.assets`](API-Reference-parrot.knowledge.wiki.codex).

## Function `find_stale_mcp_entries`

Find stale toolkit entries without modifying their host config files.

``parrot-agent-*`` entries (FEAT-877) are known when this repository declares the section. They
are also deliberately treated as known when the config is unreadable or the entry lives in a
user-global host file: a global entry may have been installed from another repository, so this
repository's config cannot prove it retired. Retired repo-scoped agent entries are reported.

`find_stale_mcp_entries(root: Path, hosts: Sequence[str], *, gemini_config: Path | None = None) -> list[StaleMcpEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository whose host files and toolkit declarations are checked. |
| `hosts` | `Sequence[str]` |  | Host names to inspect. |
| `gemini_config` | `Path \| None` | `None` | Optional global Gemini config override. |

Returns: `list[StaleMcpEntry]` — Stale entries sorted by display file and key.

Raises:

- `ValueError` — If ``hosts`` contains an unknown host.

## Alias `is_agent_section`

Re-exported from [`parrot.mcp.toolkit_config.is_agent_section`](API-Reference-parrot.mcp.toolkit_config).

## Function `is_parrot_toolkit_entry`

Check whether an entry has the ``parrot mcp-local <name>`` toolkit shape.

No containment check is applied; that is what separates this predicate from
the installers' ``_is_managed_toolkit_entry`` helpers.

`is_parrot_toolkit_entry(key: str, entry: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `entry` | `Any` |  |  |

Returns: `bool`

## Alias `load_toolkits_config`

Re-exported from [`parrot.mcp.toolkit_config.load_toolkits_config`](API-Reference-parrot.mcp.toolkit_config).

## Attribute `logger`

## Function `remove_stale_mcp_entries`

Remove stale toolkit MCP entries from selected host configuration files.

`remove_stale_mcp_entries(root: Path, hosts: Sequence[str], *, keep: Sequence[str] = (), dry_run: bool = False, gemini_config: Path | None = None) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository owning repo-scoped host configuration files. |
| `hosts` | `Sequence[str]` |  | Host names whose configuration files are eligible for cleanup. |
| `keep` | `Sequence[str]` | `()` | Globs matching ``<file>#<key>`` entries to retain. |
| `dry_run` | `bool` | `False` | Return the planned changes without writing any file. |
| `gemini_config` | `Path \| None` | `None` | Optional global Gemini MCP config override. |

Returns: `list[str]` — Per-entry removal, retention, warning, approval, and re-registration lines.

## Alias `toolkit_config_paths`

Re-exported from [`parrot.knowledge.wiki.google.installer.toolkit_config_paths`](API-Reference-parrot.knowledge.wiki.google.installer).

## Alias `uninstall_toolkit_approvals`

Re-exported from [`parrot.knowledge.wiki.claude_code.installer.uninstall_toolkit_approvals`](API-Reference-parrot.knowledge.wiki.claude_code.installer).
