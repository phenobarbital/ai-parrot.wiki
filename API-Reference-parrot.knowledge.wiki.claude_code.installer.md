# parrot.knowledge.wiki.claude_code.installer

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/claude_code/installer.py)

Idempotent installer for the Claude Code wiki integration.

``install_claude_integration`` wires the repository knowledge graph
into Claude Code:

1. persists ``.parrot/wiki.json`` (the config the hook reads);
2. appends a managed section to ``CLAUDE.md`` telling the assistant to
   prefer ``wikitoolkit query "<question>"`` over grepping raw files;
3. merges a ``PreToolUse`` nudge hook into ``.claude/settings.json``
   (matcher ``Grep|Glob|Read|Bash`` → ``wikitoolkit claude-hook``);
4. writes wikitoolkit permission rules into ``.claude/settings.local.json``
   (per-user, not committed) and migrates any legacy rules out of the
   shared ``settings.json``;
5. writes the ``/parrotwiki`` slash command;
6. optionally installs a chained git ``post-commit`` hook that runs
   ``wikitoolkit upsert --changed`` after every commit;
7. optionally git-ignores ``.parrot/``.

Every step is marker-based and re-runnable; ``uninstall`` removes
exactly the managed artifacts and nothing else.

## Alias `WikiConfigError`

Re-exported from [`parrot.knowledge.wiki.project.WikiConfigError`](API-Reference-parrot.knowledge.wiki.project).

## Alias `WikiProjectConfig`

Re-exported from [`parrot.knowledge.wiki.project.WikiProjectConfig`](API-Reference-parrot.knowledge.wiki.project).

## Alias `WikiRemoteConfig`

Re-exported from [`parrot.knowledge.wiki.project.WikiRemoteConfig`](API-Reference-parrot.knowledge.wiki.project).

## Alias `assets`

Re-exported from [`parrot.knowledge.wiki.claude_code.assets`](API-Reference-parrot.knowledge.wiki.claude_code).

## Alias `config_path`

Re-exported from [`parrot.knowledge.wiki.project.config_path`](API-Reference-parrot.knowledge.wiki.project).

## Function `install_claude_integration`

Install the wiki ↔ Claude Code integration into a repository.

`install_claude_integration(root: Path, config: Optional[WikiProjectConfig] = None, git_hook: bool = True, gitignore: bool = True, bookstore: bool = True, approve_mcp: bool = True, compaction: bool = False, typesafe_api_key: Optional[str] = None, plugin_cli: bool = True, remote: Optional[WikiRemoteConfig] = None, portable: Optional[bool] = None) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |
| `config` | `Optional[WikiProjectConfig]` | `None` | Wiki project config; loaded/created when omitted. |
| `git_hook` | `bool` | `True` | Install the git post-commit auto-upsert hook. |
| `gitignore` | `bool` | `True` | Add ``.parrot/`` to .gitignore. |
| `bookstore` | `bool` | `True` | Install the Bookstore MCP server and skill when an indexed library exists (no indexing performed). |
| `approve_mcp` | `bool` | `True` | Authorize the managed servers in `.claude/settings.local.json` after reconciliation. |
| `compaction` | `bool` | `False` | Install the ``fast-jev-compaction`` Claude Code plugin wiring (Jev-guided verbatim compaction); see :mod:`parrot.knowledge.wiki.claude_code.compaction`. |
| `typesafe_api_key` | `Optional[str]` | `None` | TypeSafe API key to store in the git-ignored ``.claude/settings.local.json`` for the plugin; ``None`` leaves it to ``TYPESAFE_API_KEY``. |
| `plugin_cli` | `bool` | `True` | Let the compaction installer also run the ``claude plugin`` CLI when it is on ``PATH``. |
| `remote` | `Optional[WikiRemoteConfig]` | `None` | When given, register wikitoolkit as a native HTTP MCP entry pointing at this remote instead of the local stdio server. |
| `portable` | `Optional[bool]` | `None` | ``True`` emits bare launcher commands (committable ``.mcp.json``/settings hook, FEAT-633), ``False`` bakes absolute paths (today's default), ``None`` keeps the host's current form (from the managed stdio ``wikitoolkit`` entry, else the managed ``parrot-*`` entries; a fresh repo is baked). |

Returns: `list[str]` — Human-readable list of actions performed.

## Function `install_toolkit_approvals`

Merge ONLY toolkit-managed server names into `enabledMcpjsonServers`.

Toolkit-only sibling of `_install_mcp_approval` for `parrot toolkits`
install/enable (FEAT-570). Unlike `_install_mcp_approval` — which merges
`_managed_server_names(root)`, and that helper UNCONDITIONALLY prepends
`"wikitoolkit"` regardless of whether a wikitoolkit `.mcp.json` entry
actually exists (spec §7 Known Risk S3) — this merges `toolkit_server_names(root)`
only, so `parrot toolkits` never pre-authorizes a wikitoolkit approval that
was never installed (FEAT-570 AC5).

Must be called AFTER `.mcp.json` has been reconciled, so the entry-shape
check reflects the final state (same precondition as `toolkit_server_names`).

`install_toolkit_approvals(root: Path) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `Optional[str]` — An action string, or None when nothing needed authorizing.

## Function `integration_status`

Report which integration pieces are currently installed.

`integration_status(root: Path) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |

Returns: `dict[str, Any]` — Mapping of artifact name → bool (or detail string).

## Alias `load_effective_config`

Re-exported from [`parrot.knowledge.wiki.project.load_effective_config`](API-Reference-parrot.knowledge.wiki.project).

## Attribute `logger`

## Function `reconcile_toolkit_entries`

Reconcile ONLY the `parrot-<name>` keys of .mcp.json from the toolkit config.

Never reads or writes the "wikitoolkit" key, and never touches any other
foreign key (FEAT-570 AC5). Upserts one entry per ENABLED section, skips a
`parrot-<name>` key whose content is not our shape (reported as a warning),
and deletes managed entries whose section is disabled or gone.

`reconcile_toolkit_entries(root: Path, *, portable: Optional[bool] = None) -> tuple[list[str], list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |
| `portable` | `Optional[bool]` | `None` | ``None`` infers the mode via ``_current_portable_mode`` (FEAT-633 sticky rule — the ``parrot toolkits`` path via ``mcp/hosts.py::ClaudeAdapter.reconcile``); True/False force it. |

Returns: `tuple[list[str], list[str]]` — (actions, warnings) — human-readable strings.

## Alias `resolve_portable_mode`

Re-exported from [`parrot.mcp.portability.resolve_portable_mode`](API-Reference-parrot.mcp.portability).

## Alias `save_project_config`

Re-exported from [`parrot.knowledge.wiki.project.save_project_config`](API-Reference-parrot.knowledge.wiki.project).

## Function `server_tool_rule`

Return the Claude Code permission rule allowing every tool of an MCP server.

``mcp__<server>`` matches all ``mcp__<server>__<tool>`` calls. Approving a
server in ``enabledMcpjsonServers`` only makes its tools visible; without
this rule every call still prompts, which stalls unattended agents
(sdd-worker in tmux filing ledger issues through ``mcp__wikitoolkit__ledger_open``).

`server_tool_rule(server_name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `server_name` | `str` |  | The ``.mcp.json`` server key, e.g. ``"parrot-sdd-coder"``. |

Returns: `str` — The ``permissions.allow`` rule for that server.

## Alias `shared_state_root`

Re-exported from [`parrot.launcher.shared_state_root`](API-Reference-parrot.launcher).

## Function `toolkit_server_names`

Return the `parrot-<name>` keys in .mcp.json confirmed managed by us.

Deliberately EXCLUDES "wikitoolkit": `parrot toolkits` must never authorize or
de-authorize the wiki server (FEAT-570 AC5). `_managed_server_names` prepends
it for the full-integration path.

A name derived purely from the enabled toolkit config (the pre-FEAT-556
behavior) can disagree with what `_install_mcp_json` / `reconcile_toolkit_entries`
actually wrote: a foreign `parrot-<name>` entry that collides with an
enabled section's name is deliberately left untouched (warning emitted)
— approving that name here would silently authorize a third-party
server the operator never wrote, with no approval prompt.

Must be called AFTER `.mcp.json` has been reconciled, so the entry-shape
check reflects the final state.

`toolkit_server_names(root: Path) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `list[str]`

## Function `uninstall_claude_integration`

Remove every managed artifact written by the installer.

Leaves ``.parrot/wiki.json`` and the wiki plane itself in place —
only the Claude Code wiring is removed.

`uninstall_claude_integration(root: Path) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |

Returns: `list[str]` — Human-readable list of actions performed.

## Function `uninstall_toolkit_approvals`

Remove exactly `removed_toolkit_names` from `enabledMcpjsonServers`.

Toolkit-only sibling of `_uninstall_mcp_approval` for `parrot toolkits`
uninstall/disable (FEAT-570 TASK-3375 via `hosts.ClaudeAdapter.sync_approvals`).
Unlike `_uninstall_mcp_approval` — which always ALSO strips `"wikitoolkit"`
because it backs the FULL `parrot claude uninstall` path — this NEVER
touches `"wikitoolkit"`: `parrot toolkits` must never de-authorize the wiki
server (FEAT-570 AC5; mirrors `toolkit_server_names`'s exclusion above).

`uninstall_toolkit_approvals(root: Path, removed_toolkit_names: Sequence[str]) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |
| `removed_toolkit_names` | `Sequence[str]` |  | The exact `parrot-<name>` keys just removed from `.mcp.json` by the toolkit-only reconcile. |

Returns: `Optional[str]` — An action string, or None when there was nothing to remove.
