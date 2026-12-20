# parrot.knowledge.wiki.codex.assets

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/codex/assets.py)

Managed assets for the Codex WikiToolkit integration.

## Attribute `AGENTS_BEGIN`

## Attribute `AGENTS_END`

## Attribute `AGENTS_SECTION`

## Attribute `CONVENTIONS_BEGIN`

## Attribute `CONVENTIONS_END`

## Attribute `MCP_BEGIN`

## Attribute `MCP_END`

## Attribute `MCP_TABLE`

## Attribute `PORTABLE_TOOLKIT_CONFIG`

## Attribute `RULES_BEGIN`

## Attribute `RULES_END`

## Attribute `RULES_PATH`

## Attribute `SKILL`

## Attribute `SKILL_PATH`

## Alias `ToolkitSection`

Re-exported from [`parrot.mcp.toolkit_config.ToolkitSection`](API-Reference-parrot.mcp.toolkit_config).

## Alias `WikiRemoteConfig`

Re-exported from [`parrot.knowledge.wiki.project.WikiRemoteConfig`](API-Reference-parrot.knowledge.wiki.project).

## Function `conventions_section`

Managed `## Project conventions` block rendered from the repo's `.agent/rules/` (FEAT-553).

`conventions_section(root: Path) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `str`

## Function `mcp_block`

Return the managed project-scoped Codex MCP configuration.

`mcp_block(root: Path, toolkit_block: str = '', *, remote: 'WikiRemoteConfig | None' = None, portable: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Project root — used to resolve the ``wikitoolkit`` binary. |
| `toolkit_block` | `str` | `''` | Pre-built toolkit tables from :func:`toolkit_mcp_block` (FEAT-485), embedded inside the SAME managed marker block as the wikitoolkit table. Omitted (default ``""``) keeps the pre-feature wikitoolkit-only block byte-identical. |
| `remote` | `'WikiRemoteConfig \| None'` | `None` | When given, register the wikitoolkit table as a native HTTP MCP (``url`` + ``bearer_token_env_var``, no ``command``/``args``) instead of the local stdio server. Codex documents no custom header key, so ``X-Wiki-Actor`` cannot be sent this way. |
| `portable` | `bool` | `False` | Stdio branch only — emit the bare ``wikitoolkit`` command. |

Returns: `str`

## Function `resolve_binary`

Resolve a project-venv binary, then PATH, then its bare name.

`resolve_binary(root: Path, name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `name` | `str` |  |  |

Returns: `str`

## Function `rules_block`

Return allow rules for every supported WikiToolkit CLI surface.

Portable mode emits only the bare-name patterns (no machine-specific path).

`rules_block(root: Path, *, portable: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `portable` | `bool` | `False` |  |

Returns: `str`

## Alias `script_path`

Re-exported from [`parrot.launcher.script_path`](API-Reference-parrot.launcher).

## Function `toolkit_mcp_block`

Build one ``[mcp_servers.parrot-<name>]`` TOML table per name (FEAT-485).

`toolkit_mcp_block(root: Path, sections: dict[str, ToolkitSection], *, portable: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Project root — used to resolve the ``parrot`` binary. |
| `sections` | `dict[str, ToolkitSection]` |  | Mapping of toolkit name -> its config section. Callers are responsible for pre-filtering to enabled, non-colliding sections — this function renders exactly what it is given. |
| `portable` | `bool` | `False` | Emit the bare ``parrot`` command and the relative ``--config`` (no absolute path anywhere; FEAT-633). The project root is then supplied by the host cwd or ``PARROT_PROJECT`` set by the user. |

Returns: `str` — The concatenated table strings (no enclosing markers), or ``""`` when ``sections`` is empty. Each table's ``args`` pins an absolute ``--config`` pointing at ``<root>/.parrot/mcp-toolkits.yaml`` (FEAT-556), so ``parrot mcp-local`` resolves the toolkit regardless of the cwd Codex starts the server from.
