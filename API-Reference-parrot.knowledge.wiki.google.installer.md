# parrot.knowledge.wiki.google.installer

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/wiki/google/installer.py)

Idempotent installer for Google Antigravity / Gemini CLI WikiToolkit infrastructure.

## Attribute `AGY_GLOSSARY_GROUP`

## Attribute `AGY_HOOKS_PATH`

## Alias `WikiProjectConfig`

Re-exported from [`parrot.knowledge.wiki.project.WikiProjectConfig`](API-Reference-parrot.knowledge.wiki.project).

## Alias `assets`

Re-exported from [`parrot.knowledge.wiki.google.assets`](API-Reference-parrot.knowledge.wiki.google).

## Alias `bookstore_status`

Re-exported from [`parrot.knowledge.wiki.google.bookstore.bookstore_status`](API-Reference-parrot.knowledge.wiki.google.bookstore).

## Alias `config_path`

Re-exported from [`parrot.knowledge.wiki.project.config_path`](API-Reference-parrot.knowledge.wiki.project).

## Alias `install_bookstore`

Re-exported from [`parrot.knowledge.wiki.google.bookstore.install_bookstore`](API-Reference-parrot.knowledge.wiki.google.bookstore).

## Function `install_google_integration`

Install Google Antigravity / Gemini CLI instructions, skills, and MCP configuration.

`install_google_integration(root: Path, config: Optional[WikiProjectConfig] = None, gitignore: bool = True, bookstore: bool = True, mcp_config_path: Optional[Path] = None, portable: Optional[bool] = None) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Install target — every host asset (GEMINI.md, skills, plugin) is written here. |
| `config` | `Optional[WikiProjectConfig]` | `None` | Wiki configuration to persist. ``None`` loads the effective configuration of the shared state root (the primary checkout when ``root`` is a linked worktree); an explicit value is a deliberate library override. |
| `gitignore` | `bool` | `True` |  |
| `bookstore` | `bool` | `True` |  |
| `mcp_config_path` | `Optional[Path]` | `None` |  |
| `portable` | `Optional[bool]` | `None` | True: bare launcher commands, no cwd (multi-repo-safe user-global config); False: baked absolute paths; None: keep the current form (plugin file, then user-global) and, with no managed entry, follow the managed-launcher rule (FEAT-804 M2 — a baked fallback adds one note to the returned actions). |

Returns: `list[str]`

## Function `integration_status`

Report status of Google Antigravity integration pieces.

Wiki state (config, built plane) is read at the shared state root; host assets at ``root``.

`integration_status(root: Path, mcp_config_path: Optional[Path] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `mcp_config_path` | `Optional[Path]` | `None` |  |

Returns: `dict[str, Any]`

## Alias `load_effective_config`

Re-exported from [`parrot.knowledge.wiki.project.load_effective_config`](API-Reference-parrot.knowledge.wiki.project).

## Attribute `logger`

## Function `portable_mode_of_config`

Infer the deployment form from ONE MCP config file, judged against ``root``.

Unlike :func:`_current_portable_mode`, this inspects exactly the file it is given and never
falls back to the other config. A caller that must report a single file's own form (``parrot
self doctor``) therefore does not have to suppress the fallback by passing a config file in
place of ``root``, and ``root`` stays a real directory for the managed-entry check. Never
raises.

`portable_mode_of_config(path: Path, root: Path) -> bool | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  | the MCP config file to inspect. |
| `root` | `Path` |  | the repository root the managed-entry shape is judged against. |

Returns: `bool | None` — ``True`` (portable) or ``False`` (baked) when ``path`` holds a managed ``wikitoolkit`` entry; ``None`` when the file is missing, unreadable, malformed, or carries only foreign entries.

## Function `reconcile_toolkit_entries`

Reconcile ONLY `parrot-<name>` entries, in BOTH Antigravity config files.

``portable=None`` resolves the form via ``resolve_portable_mode`` (sticky from
``_current_portable_mode``, then the managed-launcher rule — the `parrot toolkits` path
through ``mcp/hosts.py::GoogleAdapter.reconcile``). A baked fallback adds its note once
to the returned actions.

Never reads or writes the "wikitoolkit" key in either file (FEAT-570 AC5).
Upserts one entry per ENABLED section, preserves a `parrot-<name>` key whose
content is not our shape (reported as a warning), and deletes managed entries
whose section is disabled or gone.

The USER-GLOBAL file is shared by every repository, so its entries are always
written in the portable form (relative ``--config``, no ``cwd``) and replace any
``parrot mcp-local <name>`` entry, even one pinned to another repository; the
command is resolved by ``_global_parrot_command``. Portable global entries are
never deleted because one repository disabled the toolkit — others may use it.

`reconcile_toolkit_entries(root: Path, mcp_path: Optional[Path] = None, *, portable: Optional[bool] = None) -> tuple[list[str], list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `mcp_path` | `Optional[Path]` | `None` |  |
| `portable` | `Optional[bool]` | `None` |  |

Returns: `tuple[list[str], list[str]]` — (actions, warnings) — human-readable strings.

## Alias `resolve_portable_mode`

Re-exported from [`parrot.mcp.portability.resolve_portable_mode`](API-Reference-parrot.mcp.portability).

## Alias `save_project_config`

Re-exported from [`parrot.knowledge.wiki.project.save_project_config`](API-Reference-parrot.knowledge.wiki.project).

## Alias `shared_state_root`

Re-exported from [`parrot.launcher.shared_state_root`](API-Reference-parrot.launcher).

## Function `toolkit_config_paths`

Return the two files that carry Antigravity toolkit entries, primary first.

(1) the USER-GLOBAL config — `~/.gemini/config/mcp_config.json`
    (verified: google/assets.py:59) — shared by every project on the machine,
    which is why `parrot toolkits` warns before writing it (spec §8 Q1);
(2) the repo-local workspace plugin config
    `<root>/.agents/plugins/parrot/mcp_config.json` (verified: installer.py:214).

`toolkit_config_paths(root: Path, mcp_path: Optional[Path] = None) -> tuple[Path, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `mcp_path` | `Optional[Path]` | `None` |  |

Returns: `tuple[Path, ...]`

## Alias `uninstall_bookstore`

Re-exported from [`parrot.knowledge.wiki.google.bookstore.uninstall_bookstore`](API-Reference-parrot.knowledge.wiki.google.bookstore).

## Function `uninstall_google_integration`

Remove only managed Google Antigravity artifacts.

`uninstall_google_integration(root: Path, mcp_config_path: Optional[Path] = None) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `mcp_config_path` | `Optional[Path]` | `None` |  |

Returns: `list[str]`
