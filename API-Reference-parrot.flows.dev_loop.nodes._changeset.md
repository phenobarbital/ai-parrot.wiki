# parrot.flows.dev_loop.nodes._changeset

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/flows/dev_loop/nodes/_changeset.py)

Git-measured "what changed" for a dev-loop run (the PR-style file list).

``DevelopmentOutput.files_changed`` names the files a coding agent *says*
it touched; :func:`compute_changeset` asks git instead and adds the
numbers a reviewer actually looks at — per-file ``+/-`` line counts, the
change status, commit count — so the closing summary can render the same
list a pull request shows.

Pure git plumbing, best-effort by contract: every helper returns ``None``
/ empty on a non-git directory or a failing ``git`` binary, and never
raises into a node. The base-ref ladder mirrors
``DevelopmentNode._git_changed_files`` (``origin/<base>`` → ``origin/dev``
→ ``origin/main``, selected on whether the ref RESOLVES, not on whether
its diff is empty — an empty diff against the true base is a valid
answer, and falling through would attribute the base's own commits to
this run).

## Function `compute_changeset`

Measure what *worktree_path* changed relative to its base branch.

Committed work is the three-dot diff against the merge base with the
resolved upstream (``--numstat`` for counts, ``--name-status`` for the
letter, ``rev-list --count`` for the commit count). Uncommitted work —
including untracked files, which is how a just-written test module
looks before the worker commits — is folded in from ``git diff
--numstat HEAD`` and ``git status --porcelain``; an untracked file has
no diff to count, so it lands with ``status="?"`` and zero lines.

`compute_changeset(worktree_path: str, base_branch: str = '', *, branch: str = '') -> Optional[ChangeSet]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree_path` | `str` |  | The worktree to inspect. |
| `base_branch` | `str` | `''` | The run's resolved base branch (``"dev"``); ``""`` walks the fallback ladder alone. |
| `branch` | `str` | `''` | The feature branch name, recorded for display only. |

Returns: `Optional[ChangeSet]` — class:`ChangeSet`, or ``None`` when the directory is not a git worktree / no upstream ref resolves / git fails. Never raises.

## Function `files_changed_markdown`

The ``## Files changed`` body of a handoff PR.

With a git-measured :class:`ChangeSet` this is the same table a reviewer
sees on the PR (status, path, ``+``/``−`` per file, and a totals line);
without one it degrades to the agent's self-reported names — the
pre-changeset rendering, byte-identical (first ten names, comma-joined).

`files_changed_markdown(files_changed: List[str], changeset: Optional[ChangeSet]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `files_changed` | `List[str]` |  | ``DevelopmentOutput.files_changed`` (the fallback). |
| `changeset` | `Optional[ChangeSet]` |  | The recorded changeset, or ``None``. |

Returns: `str` — Markdown for the section body.

## Function `record_changeset`

Compute the changeset, publish it to ``shared`` and to session state.

The session-state route (``run/changesetRecorded`` via
``shared["session_host"]``) is what makes the file list visible to the
console live, replayable, and part of the run bundle; ``shared`` is
what the handoff node reads when it writes the PR body. Both are
best-effort — a missing host, a non-git worktree or a refusing host
leaves ``shared`` untouched and returns ``None``.

`record_changeset(shared: Dict[str, Any], worktree_path: str, base_branch: str = '', *, branch: str = '') -> Optional[ChangeSet]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `shared` | `Dict[str, Any]` |  | The flow's shared state. |
| `worktree_path` | `str` |  | Worktree to measure. |
| `base_branch` | `str` | `''` | Resolved base branch, or ``""``. |
| `branch` | `str` | `''` | Feature branch name for display. |

Returns: `Optional[ChangeSet]` — The recorded :class:`ChangeSet`, or ``None``.

## Function `resolve_base_ref`

Pick the first upstream ref that resolves in *worktree_path*.

`resolve_base_ref(worktree_path: str, base_branch: str = '') -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree_path` | `str` |  | The worktree to inspect. |
| `base_branch` | `str` | `''` | The run's resolved base branch; ``""`` to rely on the ``origin/dev`` → ``origin/main`` ladder alone. |

Returns: `Optional[str]` — The ref name (``"origin/dev"``), or ``None`` when none resolves — which is also what a non-git directory yields.
