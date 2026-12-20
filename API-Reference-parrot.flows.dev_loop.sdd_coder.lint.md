# parrot.flows.dev_loop.sdd_coder.lint

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/lint.py)

Engine-owned per-task lint pass for coder branches.

Formatting and auto-fixable lint are mechanical, so the engine plans them at the merge
boundary instead of spending coder-LLM turns on them. Ruff JSON edits and the repository's
declared formatter produce in-memory candidates; only candidates confined to the frozen task
diff are written and committed on the attempt branch.
Rules in ``LintConfig.autofix_unfixable`` (F401 by default) are never auto-fixed, only reported.
What remains is reported, never blocking — correctness findings (``LintConfig.error_select``)
go to the orchestrator to fix, style residue is left for the single full pass in ``/sdd-done``.

Both fixes and formatting are scoped to lines the task actually changed. A pre-existing file
that is not clean at its base is never rewritten wholesale under the task's name, and a Git
journal makes an interrupted exact-path transaction conservatively recoverable.

## Attribute `LINT_TIMEOUT_S`

Type: `float`

## Alias `LintConfig`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.LintConfig`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `LintReport`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.LintReport`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Function `changed_line_ranges`

Line ranges of ``path`` in the working tree that differ from ``diff_base``.

`changed_line_ranges(cwd: str, diff_base: str, path: str) -> Tuple[Optional[List[Tuple[int, int]]], str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cwd` | `str` |  | The attempt sub-worktree. |
| `diff_base` | `str` |  | The merge-base commit the task branch is compared against. |
| `path` | `str` |  | Repo-relative path of one changed ``.py`` file. |

Returns: `Tuple[Optional[List[Tuple[int, int]]], str]` — ``(ranges, error)``. ``ranges`` is ``None`` when the whole file must be formatted: the file has no base version (added by the task) or git failed, in which case ``error`` names the failure (empty otherwise).

## Function `detect_formatter`

Resolve the formatter for the repo checked out at ``cwd``.

`detect_formatter(cwd: str, configured: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cwd` | `str` |  | Repository (sub-worktree) root. |
| `configured` | `str` |  | ``LintConfig.formatter``; anything but ``"auto"`` is returned as-is. |

Returns: `str` — ``"black"``, ``"ruff"`` or ``"none"``.

## Function `parse_unified_hunks`

Post-image ``(start, end)`` line ranges (1-based, inclusive) of every hunk in a ``-U0`` diff.

Pure deletions (``+N,0``) are skipped: there is nothing left to format at that position.

`parse_unified_hunks(diff_text: str) -> List[Tuple[int, int]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `diff_text` | `str` |  | Output of ``git diff -U0`` for one file. |

Returns: `List[Tuple[int, int]]` — The ranges in diff order, possibly empty.

## Function `resolve_bin`

Locate ``name`` on ``PATH``, falling back to the interpreter's own bin dir.

The MCP server is launched by absolute path (``.venv/bin/parrot``), so its ``PATH`` may
not include the venv that ships ruff/black.

`resolve_bin(name: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Executable name, e.g. ``"ruff"``. |

Returns: `Optional[str]` — The absolute executable path, or ``None`` when not found.

## Alias `run_bounded`

Re-exported from [`parrot.flows.dev_loop.procs.run_bounded`](API-Reference-parrot.flows.dev_loop.procs).

## Function `run_lint_pass`

Apply only verified owned edits; report skips without overwriting caller state.

`run_lint_pass(cwd: str, changed: List[str], *, config: LintConfig, commit_message: str, diff_base: Optional[str] = None) -> LintReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cwd` | `str` |  | The attempt sub-worktree (its branch is checked out there, tree clean). |
| `changed` | `List[str]` |  | Repo-relative paths the branch changed against the feature branch. |
| `config` | `LintConfig` |  | Engine lint settings. |
| `commit_message` | `str` |  | Message for the autofix commit. |
| `diff_base` | `Optional[str]` | `None` | Commit used to derive original changed-line ownership. A non-ancestor is reduced to its merge base with HEAD; an absent/unresolvable base grants no writes. |

Returns: `LintReport` — The lint report attached to the task result.
