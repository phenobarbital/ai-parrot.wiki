# parrot.flows.dev_loop.worktree_manager

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/flows/dev_loop/worktree_manager.py)

Sub-worktree lifecycle for the dev-agent pool's 'isolated' mode (FEAT-323).

``SubWorktreeManager`` creates one git worktree per pool worker (branched
from the feature branch), merges each worker's branch back sequentially
once a wave closes, and invokes an injected resolver hook on merge
conflicts. The resolver *policy* (which agent resolves conflicts) is
decided by the caller (``DevelopmentNode``, TASK-1862) — this module only
defines the hook and calls it at the right point.

See ``sdd/specs/dev-loop-multiple-dev-agents.spec.md`` §2 "New Public
Interfaces" and §3 "Module 5" for the authoritative design.

Resolver contract: the injected ``resolver`` is expected to edit the
conflicted files **in-place inside the base worktree** and commit the
merge itself (mirroring how the spec's resolver dispatch works — it is
just another pool dispatch with write access to the same worktree). This
module therefore does **not** abort the merge before invoking the
resolver — the conflict markers are left on disk for the resolver to act
on. Only when the resolver is absent or returns ``False`` do we run
``git merge --abort`` (to leave the base worktree in a clean state) before
raising :class:`SubWorktreeMergeError`; the failing sub-worktree/branch
itself is left untouched for forensic inspection.

## Attribute `GIT_TIMEOUT_S`

Type: `float`

## Class `MergeReport`

Outcome of :meth:`SubWorktreeManager.merge_sequential`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `merged` | `List[str]` |  | Worker branch names successfully merged into the feature branch (clean merges and resolver-assisted merges alike). |
| `conflicts_resolved` | `List[str]` |  | Worker branch names that hit a conflict but were successfully resolved by the injected resolver. |
| `kept_for_inspection` | `List[str]` |  | Worker branch names left un-merged (their sub-worktree is preserved) because the resolver was absent or failed. |

## Attribute `Resolver`

## Class `SubWorktreeManager`

Creates, merges, and cleans up per-worker sub-worktrees.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_worktree` | `str` |  | Absolute path to the feature's primary worktree (where the feature branch is checked out; merges land here). |
| `feature_branch` | `str` |  | The feature branch name worker branches merge into. |
| `worktree_base_path` | `str` |  | Root all sub-worktree paths must live under (mirrors the dispatcher's R4 check; ``conf.WORKTREE_BASE_PATH`` is read by the *caller*, never by this module, to keep it pure). |

### Method `SubWorktreeManager.create`

Create a sub-worktree + branch for one pool worker.

`create(worker_id: str, *, base: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_id` | `str` |  | e.g. ``"development.w1"``. |
| `base` | `Optional[str]` | `None` |  |

Returns: `str` — The absolute sub-worktree path (always under ``worktree_base_path`` — satisfies the dispatcher's R4 check).

Raises:

- `SubWorktreeMergeError` — If ``git worktree add`` fails.

### Method `SubWorktreeManager.merge_sequential`

Merge every worker branch into the feature branch, in order.

Merges happen strictly sequentially (never concurrently) against
the SAME ``base_worktree`` checkout, in ``worker_id`` order, so two
merges never race on the same working tree/index.

`merge_sequential(*, resolver: Optional[Resolver] = None) -> MergeReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resolver` | `Optional[Resolver]` | `None` | Optional ``(worktree_path, conflict_description) -> bool`` async callable. On a merge conflict it is invoked with ``base_worktree`` (where ``git merge`` actually ran and the conflict markers/``git status`` live — NOT the failed worker's own sub-worktree, which has no conflict state of its own) and a human-readable description; it is expected to fix + commit the merge in-place and return ``True`` on success. |

Returns: `MergeReport` — class:`MergeReport` summarising the run.

Raises:

- `SubWorktreeMergeError` — If a conflict occurs and ``resolver`` is
``None`` or returns ``False``. The failing branch's
sub-worktree is preserved (never removed by this call).

### Method `SubWorktreeManager.refresh_all`

Fast-forward every live sub-worktree branch to the feature branch.

Called between waves (isolated mode) so a later wave's dispatch
sees the *integrated* output of every earlier wave — not just the
commits the same worker happened to produce. After
:meth:`merge_sequential` merges a worker branch with ``--no-ff``,
that branch is an ancestor of the feature branch, and any worker
that produced no commits still branched from an earlier feature
commit — so a ``--ff-only`` merge always applies cleanly and never
creates a merge commit inside the sub-worktree.

Conflicted worktrees (kept for inspection) are skipped. A
fast-forward that unexpectedly fails is logged and skipped rather
than raised: the worker simply runs the next wave on slightly
staler state, which is strictly no worse than the pre-refresh
behaviour.

`refresh_all() -> None`

### Method `SubWorktreeManager.cleanup`

Remove merged sub-worktrees; optionally keep conflicted ones.

Never removes ``base_worktree`` or the primary repository — only
sub-worktrees this manager created via :meth:`create`.

`cleanup(*, keep_on_conflict: bool = True) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `keep_on_conflict` | `bool` | `True` | When ``True`` (default), sub-worktrees whose worker id was marked conflicted by :meth:`merge_sequential` are preserved for forensic inspection. |

## Class `SubWorktreeMergeError`

Raised when a worker branch cannot be merged into the feature branch.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  |  |
| `branch` | `str` |  |  |
| `worktree_path` | `str` |  |  |
| `stderr` | `str` | `''` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `branch` |  | The worker branch that failed to merge. |
| `worktree_path` |  | The sub-worktree path kept for inspection. |
| `stderr` |  | The raw ``git`` stderr output that triggered the failure. |

## Alias `git_env`

Re-exported from [`parrot.flows.dev_loop.procs.git_env`](API-Reference-parrot.flows.dev_loop.procs).

## Attribute `logger`

## Alias `main_checkout_root`

Re-exported from [`parrot.flows.dev_loop.native_artifacts.main_checkout_root`](API-Reference-parrot.flows.dev_loop.native_artifacts).

## Alias `run_bounded`

Re-exported from [`parrot.flows.dev_loop.procs.run_bounded`](API-Reference-parrot.flows.dev_loop.procs).

## Alias `sync_native_artifacts`

Re-exported from [`parrot.flows.dev_loop.native_artifacts.sync_native_artifacts`](API-Reference-parrot.flows.dev_loop.native_artifacts).
