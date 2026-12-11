# parrot.flows.dev_loop.nodes.e2e

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/flows/dev_loop/nodes/e2e.py)

Lazy, feature-scoped E2E gate invocation for the dev-loop QA node.

## Function `run_e2e_stage`

Run the feature E2E plan without importing the optional server package.

`run_e2e_stage(*, worktree: Path, spec_path: Path, feature_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  | Root of the worktree whose feature evidence is being checked. |
| `spec_path` | `Path` |  | Feature specification declaring the E2E policy. |
| `feature_id` | `str` |  | Feature identifier used to locate its generated plan. |

Returns: `dict[str, Any]` — A JSON-safe summary suitable for shared QA state and report notes.
