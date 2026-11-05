# parrot.flows.dev_loop.models.claude

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/models/claude.py)

Claude Code dispatch/review profiles for the dev-loop flow (FEAT-129/270).

## Class `ClaudeCodeDispatchProfile`

Declarative profile consumed by ``ClaudeCodeDispatcher.dispatch()``.

``subagent`` selects a programmatic subagent from the ``agents=`` dict
passed to the SDK; when ``None``, ``system_prompt_override`` is used
and the dispatcher falls back to a generic session.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `subagent` | `Optional[Literal['sdd-research', 'sdd-worker', 'sdd-qa', 'sdd-codereview', 'sdd-planner', 'sdd-feedback', 'sdd-coder']]` | `'sdd-worker'` |  |
| `system_prompt_override` | `Optional[str]` | `None` |  |
| `allowed_tools` | `List[str]` |  |  |
| `permission_mode` | `Literal['default', 'acceptEdits', 'plan', 'bypassPermissions']` | `'default'` |  |
| `setting_sources` | `List[Literal['user', 'project', 'local']]` |  |  |
| `strict_mcp_config` | `bool` | `True` | When True (the default), the dispatched headless CLI ignores claude.ai account connectors and filesystem .mcp.json, using only MCP servers explicitly provided. This isolates server-side dispatches from the operator's interactive Claude Code environment, whose connector/OAuth setup (e.g. the claude.ai Design MCP connector) otherwise makes the non-interactive run exit with an empty error result. Set False only when a dispatch genuinely needs the inherited MCP surface. |
| `allow_project_root_cwd` | `bool` | `False` | Opt-in waiver of the WORKTREE_BASE_PATH confinement for the SINGLE path ``conf.PROJECT_ROOT`` (the base checkout). The confinement exists to stop a write-capable session escaping its feature worktree; a dispatch that must author and commit on the base branch — ideation writing sdd/proposals/<slug>.md before any worktree exists — has the base checkout as its legitimate workspace. Nothing else is waived: any other path outside the worktree base still raises, and this flag never widens the check to a parent or sibling directory. |
| `timeout_seconds` | `int` | `1800` |  |
| `max_turns` | `Optional[int]` | `None` | Hard cap on the dispatched session's reasoning turns, forwarded to ``ClaudeAgentRunOptions.max_turns``. ``timeout_seconds`` bounds a session that HANGS; this bounds one that keeps working productively-looking forever on a task with no natural stopping point (the synthesis seam hunt of run-459dd2f8: 40 turns, $1.30, nothing to find). ``None`` (default) means no per-profile cap — ``conf.DEV_LOOP_CLAUDE_MAX_TURNS`` then applies if non-zero. Hitting the cap fails the dispatch with a ``DispatchExecutionError`` naming it; it is a guard rail, not a budget to be spent, so set it well above the turn count a healthy run of that dispatch needs. |
| `sandbox_allowed_domains` | `List[str]` |  | Exact DNS hostnames the FEAT-768 native sandbox lets sandboxed seats (sdd-worker/sdd-coder) reach from Bash. Empty by default: no egress. URLs, wildcards, ports and IP literals are rejected. |
| `model` | `str` | `'claude-sonnet-4-6'` |  |
| `mcp_servers` | `Optional[Dict[str, Any]]` | `None` | FEAT-482 Module 6: explicit MCP server configs forwarded as ClaudeAgentRunOptions.mcp_servers (itself forwarded as ClaudeAgentOptions.mcp_servers). Required to reach ANY MCP server on a dispatch that keeps `strict_mcp_config=True` (the default) — that flag makes the dispatched headless CLI ignore the filesystem `.mcp.json`, so allow-listing `mcp__<server>__*` tool names alone does nothing without also passing the server config here. `None` (default) means no explicit MCP servers — byte-identical to pre-Module-6 behavior. |

## Class `ClaudeCodeReviewProfile`

Review profile for the Claude Code review dispatcher (FEAT-270).

Inherits ``ClaudeCodeDispatchProfile`` so it carries the ``setting_sources``
and ``strict_mcp_config`` fields that ``ClaudeCodeDispatcher._resolve_run_options()``
accesses. Overrides defaults for the write-enabled review use case: the
``sdd-codereview`` subagent is allowed to fix issues it finds and commit
the fixes to the worktree branch.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `subagent` | `Optional[Literal['sdd-research', 'sdd-worker', 'sdd-qa', 'sdd-codereview']]` |  |
| `permission_mode` | `Literal['default', 'acceptEdits', 'plan', 'bypassPermissions']` |  |
| `allowed_tools` | `List[str]` |  |
| `model` | `str` |  |
| `timeout_seconds` | `int` |  |

## Alias `validate_allowed_domains`

Re-exported from [`parrot.flows.dev_loop.native_claude_sandbox.validate_allowed_domains`](ref:parrot.flows.dev_loop.native_claude_sandbox).
