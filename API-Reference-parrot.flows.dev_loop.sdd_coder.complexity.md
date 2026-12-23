# parrot.flows.dev_loop.sdd_coder.complexity

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/complexity.py)

Deterministic complexity evaluation for SDD tasks (spec §2-§4).

Parses task contracts and evaluates deterministic complexity without invoking
external tools or filesystem operations. Pure functions only; no I/O, no side effects.

## Alias `ComplexityAssessment`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.ComplexityAssessment`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Alias `ComplexityContract`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.ComplexityContract`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Class `ComplexityContractError`

Raised when a task's complexity contract is invalid or malformed.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  |  |
| `code` | `str` | `'complexity_contract_invalid'` |  |
| `details` | `Optional[Dict[str, object]]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `code` |  | Error code identifying the specific contract violation. |
| `details` |  | Additional diagnostic information about the error. |

## Alias `ComplexityEvidence`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.ComplexityEvidence`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Alias `ComplexityPolicy`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.ComplexityPolicy`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Alias `ComplexityTarget`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.ComplexityTarget`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Alias `MetricEvidence`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.MetricEvidence`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Function `evaluate_complexity`

Evaluate task complexity based on collected evidence and policy.

Scores the metrics named in `policy.bands` -- the policy is the single list
of scored metrics. A collected metric without a band (e.g. downstream_tasks
under the default v2 policy) is evidence only: it never adds points, never
triggers a hard limit, and never yields `unknown`. Inclusive bands are
11/21, 10/30, 4/8, 2/3, 5/8; hard triggers 21 cyclomatic, 30 blast.
Sum ≥5 is complex.

`evaluate_complexity(evidence: ComplexityEvidence, policy: ComplexityPolicy) -> ComplexityAssessment`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `evidence` | `ComplexityEvidence` |  | Collected evidence for the task. |
| `policy` | `ComplexityPolicy` |  | Complexity policy to apply. |

Returns: `ComplexityAssessment` — Complexity assessment with classification and scoring details.

## Function `parse_complexity_contract`

Parse the complexity contract from a task's markdown text.

A task with NO '## Complexity Contract' section is a legacy task, not an
invalid one (spec §2: "Legacy tasks without this section remain parseable
but yield unknown symbol coverage and therefore require the complex-task
route until upgraded" -- AC12). Its targets are read from the
'## Files to Create / Modify' table every task already has, and
`contract_symbols` is `None` (the explicit legacy/unknown-coverage
marker, distinct from an empty list meaning "declared zero symbols").

`parse_complexity_contract(task_text: str) -> ComplexityContract`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task_text` | `str` |  | The full task markdown text. |

Returns: `ComplexityContract` — The parsed ComplexityContract.

Raises:

- `ComplexityContractError` — If a present Complexity Contract section is malformed.

## Alias `validate_path_placeholder`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.fidelity.validate_path_placeholder`](API-Reference-parrot.flows.dev_loop.sdd_coder.fidelity).
