# parrot.flows.dev_loop.sdd_coder.inspection

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/inspection.py)

Read-only SDD context and delivery projections using existing fidelity rules.

Spec `sdd/specs/sdd-execution-optimization.spec.md` (FEAT-584) M1b/R1b:
replace repeated exploratory reads ("cadenas conocidas") with two
purpose-built, side-effect-free operations. Both functions here are pure
PROJECTIONS over already-durable state (the per-spec task index, a task's
markdown contract, and git refs a coder attempt already created) -- neither
ever mutates the SDD index, runs tests, lints, merges or approves a
delivery, and neither duplicates `check_fidelity`'s policy -- it is reused
verbatim from `fidelity.py`.

`SddCoderEngine.task_context`/`delivery_report` are the only intended
callers (spec: "pasar contexto validado del engine"): they perform
feature/execution ownership checks with `_resolve_feature` BEFORE calling
into this module, so `feature`/`worktree`/`execution_id` are trusted here to
already be legitimate for the caller. `worktree` is always the FEATURE
worktree (the same one every other `coder_*` tool takes) -- never a task's
own sub-worktree -- matching the established `(feature, worktree, task_id,
execution_id)` idiom used throughout `toolkit.py`/`engine.py`.

Both snapshots are bounded to a small inline excerpt (spec AC4/AC5: "16KiB")
of any potentially large text (a task's full markdown body, a full diff);
the complete content is always durably published via `store.put_artifact`
first, so a caller that needs more than the excerpt can page through it with
`store.read_artifact` using the returned `EvidenceRef`. Nothing here invents
a second bounding policy: `evidence.py`'s `MAX_READ_LIMIT` already bounds a
single `read_artifact` page.

Attempt/branch discovery (`delivery_report` only) mirrors
`SddCoderEngine._orphan_branches`' own, already-established precedent:
enumerate real branches matching the engine's own `_worker_id`/`_branch_for`
naming convention, verify each candidate actually exists in git, and reject
(never adopt) anything whose embedded `execution_id` hex does not match the
execution making the request -- this is discovery-and-verification, not a
blind guess, and it never mutates anything (`_parse_orphan_suffix`'s own
docstring: "this is parsing for reporting only"). A tiny private `_git`
helper is defined locally (mirroring `engine.py`'s own) rather than imported
from `engine.py`, since `engine.py` calls into this module lazily from
inside its own methods -- keeping this module's own imports independent of
`engine.py` avoids any import-cycle risk entirely.

## Alias `ExecutionEvidenceStore`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.evidence.ExecutionEvidenceStore`](API-Reference-parrot.flows.dev_loop.sdd_coder.evidence).

## Attribute `GIT_TIMEOUT_S`

Type: `float`

## Alias `TaskRef`

Re-exported from [`parrot.flows.dev_loop.task_scheduler.TaskRef`](API-Reference-parrot.flows.dev_loop.task_scheduler).

## Alias `TaskScheduler`

Re-exported from [`parrot.flows.dev_loop.task_scheduler.TaskScheduler`](API-Reference-parrot.flows.dev_loop.task_scheduler).

## Alias `check_fidelity`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.fidelity.check_fidelity`](API-Reference-parrot.flows.dev_loop.sdd_coder.fidelity).

## Function `delivery_report`

Report issued attempt, immutable diff, scope and known verification refs.

Never runs `git merge`, lint, tests or a fresh validation -- every fact
here is either a plain `git` read against already-committed refs or an
absent-therefore-`"unknown"` evidence field (spec: "Evidencia ausente
aparece como unknown"). The whole snapshot is pinned to one resolved
commit (`branch_head_sha`, captured up front) so a concurrent commit to
the attempt branch mid-computation cannot produce a torn, inconsistent
report.

`delivery_report(*, feature: str, worktree: Path, task_id: str, execution_id: str, store: ExecutionEvidenceStore) -> dict[str, object]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feature` | `str` |  |  |
| `worktree` | `Path` |  |  |
| `task_id` | `str` |  |  |
| `execution_id` | `str` |  |  |
| `store` | `ExecutionEvidenceStore` |  |  |

Returns: `dict[str, object]`

Raises:

- `FileNotFoundError` — the per-spec index is missing or unreadable.
- `LookupError` — *task_id* is not declared in the index, or no
execution-owned attempt branch exists for it.
- `ValueError` — the task's declared file resolves outside *worktree*.

## Alias `git_env`

Re-exported from [`parrot.flows.dev_loop.procs.git_env`](API-Reference-parrot.flows.dev_loop.procs).

## Alias `parse_task_files`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.fidelity.parse_task_files`](API-Reference-parrot.flows.dev_loop.sdd_coder.fidelity).

## Alias `resolve_index_path`

Re-exported from [`parrot.flows.dev_loop.task_scheduler.resolve_index_path`](API-Reference-parrot.flows.dev_loop.task_scheduler).

## Alias `run_bounded`

Re-exported from [`parrot.flows.dev_loop.procs.run_bounded`](API-Reference-parrot.flows.dev_loop.procs).

## Function `task_context`

Resolve index, task, dependencies and contract into a bounded snapshot.

Never marks a task ready on trust: `ready` only reflects the SAME
dependency-graph state `TaskScheduler.next_wave()` itself computes, and
an unmet (not-yet-`done`) dependency is always surfaced in `blockers`,
never silently treated as satisfied.

`task_context(*, feature: str, worktree: Path, task_id: str, execution_id: str, store: ExecutionEvidenceStore) -> dict[str, object]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feature` | `str` |  |  |
| `worktree` | `Path` |  |  |
| `task_id` | `str` |  |  |
| `execution_id` | `str` |  |  |
| `store` | `ExecutionEvidenceStore` |  |  |

Returns: `dict[str, object]`

Raises:

- `FileNotFoundError` — the per-spec index is missing or unreadable.
- `LookupError` — *task_id* is not declared in the index.
- `ValueError` — the task's declared file resolves outside *worktree*.
