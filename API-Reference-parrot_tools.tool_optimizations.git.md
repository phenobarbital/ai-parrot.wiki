# parrot_tools.tool_optimizations.git

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/tool_optimizations/git.py)

Deterministic local Git operations for Claude Code / Codex (FEAT-543).

:class:`LocalGitToolkit` replaces the predictable Git command sequences a
coding host would otherwise construct token by token. It performs **no LLM
calls** and returns bounded :class:`OperationResult` models carrying one
:class:`StepResult` per Git command actually executed, so a caller can always
see which step failed instead of inferring success from the last command.

Safety properties (spec §2 "Git Contract"):

* Every invocation is an argv list — never a shell string, never a
  caller-interpolated option. ``--end-of-options`` precedes refs and ``--``
  precedes paths.
* Output is drained concurrently with a memory cap, but reading continues to
  EOF so a child never blocks on a full pipe. Truncation never turns a
  failure into a success.
* Remote and branch names are validated against allow-lists; refspecs and
  revision expressions are rejected where a branch name is required.
* A fetch failure stops dependent history lookup, and freshness is verified
  against the actually fetched commit rather than assumed.

This module owns the read-only and fetch-only half of the toolkit;
``git_prepare_files`` / ``git_pull`` / ``git_push`` are added by TASK-3081.

## Attribute `GIT_ENV`

Type: `dict[str, str]`

## Class `LocalGitToolkit`

Bounded, deterministic Git operations confined to one repository.

All paths and refs are validated before any subprocess starts. No method
here invokes an LLM.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` | Forwarded to :class:`~parrot_tools.tool_optimizations.base.OptimizationToolkitBase` (``repo_root`` is required). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `arg_models` | `dict[str, type[BaseModel]]` |  |
| `confirming_tools` | `frozenset` |  |

### Method `LocalGitToolkit.git_recent`

Show recent commits for a ref, as compact structured records.

`git_recent(ref: str = 'HEAD', limit: int = 3) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `str` | `'HEAD'` | The ref to read history from. Defaults to ``HEAD``. |
| `limit` | `int` | `3` | How many commits to return, between 1 and 50. |

Returns: `OperationResult` — An operation result whose ``data`` carries ``ref``, the resolved ``commit`` and a ``commits`` list of ``{sha, author, date, subject}`` records.

### Method `LocalGitToolkit.git_fetch`

Fetch one branch from a configured remote and report what arrived.

The explicit destination refspec is required: a bare
``git fetch <remote> <branch>`` only guarantees ``FETCH_HEAD``. No
leading ``+`` is used, so a non-fast-forward remote-tracking update is
reported as a rejection rather than silently forced.

`git_fetch(remote: str = 'origin', branch: str = 'dev', recent: int = 3) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `remote` | `str` | `'origin'` | A configured remote name. Defaults to ``origin``. |
| `branch` | `str` | `'dev'` | The branch to fetch. Must be a branch name, not a refspec or revision expression. |
| `recent` | `int` | `3` | How many recent commits to report, between 1 and 50. |

Returns: `OperationResult` — An operation result whose ``data`` carries ``remote``, ``branch``, ``fetched_commit``, ``tracking_ref``, ``tracking_commit``, ``fresh`` and ``commits``. Status is ``uncertain`` when the remote-tracking ref does not match the fetched commit.

### Method `LocalGitToolkit.git_preflight`

Report working-tree status, whitespace errors and staged files.

Every check runs independently, even when an earlier one fails, so a
single report describes the whole state of the tree.

`git_preflight() -> OperationResult`

Returns: `OperationResult` — An operation result whose ``data`` carries ``checks`` (per-check ``{ok, exit_code, detail}``), the parsed ``status`` summary and the ``staged`` file list. Status is ``error`` with code ``preflight_failed`` when any check failed.

### Method `LocalGitToolkit.git_prepare_files`

Stage exactly the listed files, refusing to disturb unrelated staging.

Staging happens in a private copy of the index; the copy is published
only after every check passes, the real index is byte-identical to
what it was at the start, and Git's own ``index.lock`` was acquired.
A refusal or a failed check therefore leaves the index and the working
files untouched. Unrelated already-staged paths cause a refusal — this
operation never unstages anything.

The ``confirm`` argument added over MCP records that a human approved
this mutation; it is not authorization a model can grant itself.

`git_prepare_files(paths: list[str]) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `paths` | `list[str]` |  | Literal, repository-relative file paths. Tracked files that have been deleted on disk are staged as removals. |

Returns: `OperationResult` — An operation result whose ``data`` carries the exact ``staged`` names, any ``deleted`` ones, ``whitespace_ok`` and ``index_published``.

### Method `LocalGitToolkit.git_pull`

Fast-forward the current branch from its remote, or refuse.

Only a fast-forward is ever performed: there is no stash, no rebase
and no merge commit. A dirty or partially staged tree, a detached or
unborn HEAD, or a diverged history all cause a refusal that changes
nothing. Untracked files are preserved — Git itself refuses a
fast-forward that would overwrite one.

The ``confirm`` argument added over MCP records that a human approved
this mutation; it is not authorization a model can grant itself.

`git_pull(remote: str = 'origin', branch: Optional[str] = None) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `remote` | `str` | `'origin'` | A configured remote name. Defaults to ``origin``. |
| `branch` | `Optional[str]` | `None` | The branch to pull. Defaults to the current branch's upstream, and must equal the current branch when supplied. |

Returns: `OperationResult` — An operation result whose ``data`` carries ``branch``, ``remote``, ``before``, ``after`` and ``updated``.

### Method `LocalGitToolkit.git_push`

Push the current branch to the same branch name on a remote.

The push is never forced, never pushes all refs and never creates a
commit. A rejection is reported with the remote's reason. If the push
times out after transmission its outcome is genuinely unknown, so the
result is ``uncertain`` and a single read-only ``ls-remote`` is used
to resolve it — the push is never blindly retried.

The ``confirm`` argument added over MCP records that a human approved
this mutation; it is not authorization a model can grant itself.

`git_push(remote: str = 'origin', branch: Optional[str] = None) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `remote` | `str` | `'origin'` | A configured remote name. Defaults to ``origin``. |
| `branch` | `Optional[str]` | `None` | The branch to push. Defaults to the current branch, and must equal it when supplied. |

Returns: `OperationResult` — An operation result whose ``data`` carries ``branch``, ``remote``, ``local_commit``, ``remote_commit_before``, ``remote_commit_after`` and ``summary``.

## Attribute `MIN_GIT_VERSION`

## Class `RepoLayout`

The discovered layout of the repository this toolkit operates on.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `toplevel` | `Path` |  | The work-tree root (equals the configured ``repo_root``). |
| `git_dir` | `Path` |  | The **per-worktree** git directory, absolute. For a linked worktree this is ``<main>/.git/worktrees/<name>``. |
| `common_dir` | `Path` |  | The shared git directory holding refs and objects. |
| `is_linked_worktree` | `bool` |  | True when ``git_dir`` differs from ``common_dir``. |
| `index_path` | `Path` |  | The per-worktree index file. |
| `lock_path` | `Path` |  | The toolkit's advisory lock, scoped to this worktree. |
