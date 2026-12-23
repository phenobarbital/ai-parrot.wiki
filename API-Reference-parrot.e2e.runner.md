# parrot.e2e.runner

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/e2e/runner.py)

Execute one reviewed E2E plan and persist its final, immutable evidence.

The runner deliberately owns orchestration only: plans are validated by
``plan.load_plan``, targets by ``E2ESupervisor``, and pytest results by the
explicit ``pytest_plugin`` bridge.  It never discovers tests or starts a
provider during readiness.

## Function `run_plan`

Execute reviewed scenarios under supervision and atomically record evidence.

`run_plan(plan_path: Path, *, worktree: Path, owner_id: str) -> E2EVerdict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan_path` | `Path` |  | The contained Markdown plan to validate and run. |
| `worktree` | `Path` |  | The checkout containing the plan, source, and evidence root. |
| `owner_id` | `str` |  | Stable owner ID used to authorize all supervised targets. |

Returns: `E2EVerdict` — The completed verdict, including cleanup and source identities.
