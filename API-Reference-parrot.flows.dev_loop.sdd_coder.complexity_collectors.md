# parrot.flows.dev_loop.sdd_coder.complexity_collectors

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/complexity_collectors.py)

Collectors for deterministic complexity evidence (spec §2-§4).

Implements bounded subprocess collection for Ruff cyclomatic complexity,
wiki blast radius, file scope metrics and dependency analysis. No network I/O;
filesystem access is limited to worktree contents and subprocess output capture.

## Alias `ComplexityAssessment`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.ComplexityAssessment`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Alias `ComplexityContract`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.ComplexityContract`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Alias `ComplexityContractError`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity.ComplexityContractError`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity).

## Alias `ComplexityEvidence`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.ComplexityEvidence`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Alias `ComplexityPolicy`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.ComplexityPolicy`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Alias `MetricEvidence`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.MetricEvidence`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Class `SubprocessResult`

Result of a subprocess execution.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `returncode` | `int` |  |  |
| `stdout` | `str` |  |  |
| `stderr` | `str` |  |  |

## Function `collect_complexity`

Collect complexity evidence for a task using bounded subprocess collectors.

`collect_complexity(worktree: Path, task_file: Path, index_path: Path, policy: ComplexityPolicy) -> ComplexityEvidence`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  | Absolute path to the feature worktree. |
| `task_file` | `Path` |  | Path to the task markdown file (relative to worktree). |
| `index_path` | `Path` |  | Path to the per-spec index file (relative to worktree). |
| `policy` | `ComplexityPolicy` |  | Complexity policy governing collection limits. |

Returns: `ComplexityEvidence` — Complete evidence snapshot with all six metric families.

## Alias `has_path_placeholder`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.fidelity.has_path_placeholder`](API-Reference-parrot.flows.dev_loop.sdd_coder.fidelity).

## Attribute `logger`

## Alias `parse_complexity_contract`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity.parse_complexity_contract`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity).

## Function `validate_complexity_snapshot`

Validate that a complexity assessment matches current inputs.

`validate_complexity_snapshot(worktree: Path, task_file: Path, index_path: Path, assessment: ComplexityAssessment, policy: ComplexityPolicy) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  | Absolute path to the feature worktree. |
| `task_file` | `Path` |  | Path to the task markdown file (relative to worktree). |
| `index_path` | `Path` |  | Path to the per-spec index file (relative to worktree). |
| `assessment` | `ComplexityAssessment` |  | The assessment to validate. |
| `policy` | `ComplexityPolicy` |  | Current complexity policy. |

Returns: `bool` — True if the assessment matches current inputs, False otherwise.
