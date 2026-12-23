# parrot.flows.dev_loop.sdd_coder.summary

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/summary.py)

Per-seat roll-up of ``sdd-coder`` jobs — the "who did what, for how long,
at what token cost" table of a feature run.

The engine records every attempt as an :class:`AttemptRecord` under
``CoderJob.tasks[*].attempts[*]`` and journals each job to
``<worktree>/.sdd-coder/jobs/<job_id>.json``. Nothing aggregated those
records: the ``sdd-worker`` prompt asked the LLM to compute a per-seat
table by hand from the raw JSON, and the dev-flow never saw it at all.
:func:`summarize_job_seats` is that aggregation, done once, in code, so
``coder_status``/``coder_wait`` can return it and ``DevelopmentNode`` can
read it post-hoc from the journals.

Pure — no I/O except :func:`load_jobs`, which only reads files.

## Attribute `JOURNAL_DIR`

## Function `load_jobs`

Read every ``CoderJob`` journal under ``<worktree>/.sdd-coder/jobs/``.

Sorted by file name (job ids are minted monotonically, so this is also
creation order). A journal that fails to parse is skipped with a DEBUG
log rather than failing the summary — a half-written snapshot from a
crashed engine must not hide the seats that did finish.

`load_jobs(worktree_path: str) -> List[CoderJob]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree_path` | `str` |  | The feature worktree the engine journaled into. |

Returns: `List[CoderJob]` — The parsed jobs; empty when the directory does not exist.

## Function `summarize_job_seats`

Group every attempt in *jobs* by seat label.

Per seat: the distinct task ids attempted, how many of those tasks
ended ``merged`` (the latest ``TaskResult.outcome`` wins when a task
appears in several jobs), attempt/retry/failure counts, summed
``duration_s``, and summed provider tokens — ``None`` with
``usage_known=False`` when no attempt on the seat reported any
(``codex`` CLI seats never do; native ``haiku`` seats produce no
``AttemptRecord`` at all and therefore no row).

`summarize_job_seats(jobs: Iterable[CoderJob]) -> List[SeatUsageSummary]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `jobs` | `Iterable[CoderJob]` |  | The jobs to fold — typically :func:`load_jobs`'s result, or the single job a ``coder_status`` call is reporting on. |

Returns: `List[SeatUsageSummary]` — class:`SeatUsageSummary` per seat, ordered by seat label.
