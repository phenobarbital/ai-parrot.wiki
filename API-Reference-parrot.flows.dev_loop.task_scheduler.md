# parrot.flows.dev_loop.task_scheduler

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/task_scheduler.py)

Deterministic task scheduler for the dev-agent pool (FEAT-323).

Reads the per-spec task index (``sdd/tasks/index/<feature>.json``, FEAT-145)
from a worktree and computes dependency-respecting "waves" of dispatchable
tasks — no LLM planner involved. This module is intentionally pure
(filesystem read + in-memory state) so it can be exercised with plain unit
tests independent of the dispatch layer.

See ``sdd/specs/dev-loop-multiple-dev-agents.spec.md`` §2 "New Public
Interfaces" and §3 "Module 2" for the authoritative design.

## Attribute `BRIEF_INDEX_DIR`

## Attribute `BRIEF_INDEX_SUFFIX`

## Attribute `PARALLEL_SEMANTICS_EXCLUSIVE`

## Attribute `TASK_INDEX_DIR`

## Class `TaskRef`

A single task entry read from the per-spec index (FEAT-145).

Only the fields the scheduler needs are modeled here; the per-spec
index carries additional metadata (``priority``, ``effort``, ...)
that the scheduler does not need to interpret.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  | e.g. 'TASK-1857'. |
| `title` | `str` | `''` | Human-readable task title. |
| `status` | `str` |  | 'pending' \| 'in-progress' \| 'done' from the index. |
| `depends_on` | `List[str]` |  | TASK-NNN ids this task depends on. |
| `file` | `str` | `''` | Repo-relative path of the task's markdown artifact, e.g. 'sdd/tasks/active/TASK-1857-<slug>.md'. The index is the only place this is knowable: <slug> is per-task and cannot be derived from the id or the feature slug. Empty when the index entry omits it. |
| `parallel` | `bool` | `True` | False = exclusive: the task mutates shared state beyond its declared files (extension rebuild, lockfile, migration) and must never share a dispatch with another task. Read from the index only when its header declares ``parallel_semantics: exclusive``; otherwise always True. |

## Class `TaskScheduler`

Computes dependency-respecting waves over a per-spec task index.

Construct via :meth:`from_index_file` or :meth:`from_worktree` — both
return ``None`` (never raise) when the index is missing or unreadable,
signalling to the caller that it should degrade to the single-agent
path. A ``ValueError`` is raised only when the index IS readable but
its ``depends_on`` graph contains a cycle, since that is a data error
the operator must fix.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tasks` | `List[TaskRef]` |  | Task entries from the per-spec index, in any order. |

### Method `TaskScheduler.from_index_file`

Build a scheduler from a per-spec index JSON file.

`from_index_file(path: Path) -> Optional['TaskScheduler']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  | Path to ``sdd/tasks/index/<feature>.json``. |

Returns: `Optional['TaskScheduler']` — A new :class:`TaskScheduler`, or ``None`` if the file is missing or the JSON is unreadable/malformed (degradation signal — the caller falls back to single-agent).

Raises:

- `ValueError` — If the index parses but its ``depends_on`` graph
contains a cycle.

### Method `TaskScheduler.from_worktree`

Convenience constructor resolving the index path from a worktree.

`from_worktree(worktree_path: str, feature_slug: str) -> Optional['TaskScheduler']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree_path` | `str` |  | Absolute path to the feature worktree (``ResearchOutput.worktree_path``). |
| `feature_slug` | `str` |  | The feature slug, e.g. 'dev-loop-multiple-dev-agents'. |

Returns: `Optional['TaskScheduler']` — A new :class:`TaskScheduler`, or ``None`` on degradation (see meth:`from_index_file`).

### Method `TaskScheduler.next_wave`

Return the tasks that are pending with all dependencies satisfied.

`next_wave() -> List[TaskRef]`

Returns: `List[TaskRef]` — A list of :class:`TaskRef`, in no particular order. Empty when nothing is currently dispatchable (including when everything is done/failed/skipped).

### Method `TaskScheduler.mark_done`

Mark a task as completed.

`mark_done(task_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  | The TASK-NNN id to mark done. |

### Method `TaskScheduler.mark_failed`

Mark a task as failed and propagate ``skipped`` transitively.

Any pending task that (directly or transitively) depends on
``task_id`` is moved to the skipped set, since it can never
become dispatchable.

`mark_failed(task_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  | The TASK-NNN id to mark failed. |

### Method `TaskScheduler.all_tasks`

Return every task read from the index, in index order.

Public counterpart to the internal ``_tasks`` map so callers that
only want to *report* the plan (how many tasks the feature was
split into, and which ones) do not have to reach into private
state.

`all_tasks() -> List[TaskRef]`

Returns: `List[TaskRef]` — class:`TaskRef` per entry in the per-spec index.

### Method `TaskScheduler.pending`

Return currently pending (not yet dispatchable-checked) tasks.

`pending() -> List[TaskRef]`

Returns: `List[TaskRef]`

### Method `TaskScheduler.failed`

Return tasks marked failed.

`failed() -> List[TaskRef]`

Returns: `List[TaskRef]`

### Method `TaskScheduler.skipped`

Return tasks skipped due to a failed dependency.

`skipped() -> List[TaskRef]`

Returns: `List[TaskRef]`

### Method `TaskScheduler.done`

Return completed tasks (including those 'done' at construction).

`done() -> List[TaskRef]`

Returns: `List[TaskRef]`

## Function `is_exclusive_batch`

Whether ``batch`` is a single exclusive task, i.e. an exclusive round of :func:`partition_wave`.

`is_exclusive_batch(batch: Sequence[TaskRef]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `batch` | `Sequence[TaskRef]` |  | One batch returned by :func:`partition_wave`. |

Returns: `bool` — ``True`` only for a one-task batch whose task has ``parallel=False``.

## Function `iter_index_files`

Every index under a worktree: sorted feature indexes (minus orphans), then sorted brief indexes.

`iter_index_files(worktree_path: str | Path) -> List[Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree_path` | `str \| Path` |  | The worktree root. |

Returns: `List[Path]` — The index paths; ``[]`` when neither directory exists.

## Attribute `logger`

## Function `parallel_width`

Number of tasks of ``wave`` that can run at the same time.

`parallel_width(wave: Sequence[TaskRef]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wave` | `Sequence[TaskRef]` |  |  |

Returns: `int` — The count of parallel tasks; ``1`` when the wave holds only exclusive tasks; ``0`` for an empty wave.

## Function `partition_wave`

Split a wave into ordered dispatch batches that respect exclusive tasks.

Each exclusive task (``parallel=False``) forms its own single-task batch, in
ascending id order, followed by one batch with every parallel task in
ascending id order. Exclusive batches come first so an exclusive task can
never starve behind parallel tasks that keep unblocking between rounds.

`partition_wave(wave: Sequence[TaskRef]) -> List[List[TaskRef]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wave` | `Sequence[TaskRef]` |  | Tasks whose dependencies are satisfied (``TaskScheduler.next_wave()``). |

Returns: `List[List[TaskRef]]` — The batches in dispatch order; ``[]`` for an empty wave. An all-parallel wave returns exactly one batch (legacy indexes always do).

## Function `resolve_index_path`

Locate a slug's index: feature index first, then brief index.

`resolve_index_path(worktree_path: str | Path, feature_slug: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree_path` | `str \| Path` |  | The worktree root. |
| `feature_slug` | `str` |  | The feature or brief slug. |

Returns: `Path` — The ``sdd/tasks/index/<slug>.json`` path when it exists, else the ``sdd/briefs/<slug>.index.json`` path when that exists, else the feature index path (so callers keep today's not-found behavior).
