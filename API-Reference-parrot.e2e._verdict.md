# parrot.e2e._verdict

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/e2e/_verdict.py)

Shared required-node verdict computation for the E2E runner and evidence verifier.

Both :func:`parrot.e2e.runner._verdict_status` and
:func:`parrot.e2e.evidence.verify_evidence` must agree on whether a required
node is satisfied; this module is the single place that decides it.

## Attribute `FindingKind`

## Class `NodeFinding`

One unsatisfied required node.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `node_id` | `str` | The required pytest node ID. |
| `kind` | `FindingKind` | ``missing`` (no result), ``blocked`` (result outcome blocked), ``not_passed`` (any other non-passed outcome) or ``phase_failure`` (passed outcome with a non-passed setup/call/teardown phase). |
| `reason_code` | `str` | Machine-readable reason, e.g. ``required_node_missing:<id>``. |

## Alias `ScenarioResult`

Re-exported from [`parrot.e2e.models.ScenarioResult`](API-Reference-parrot.e2e.models).

## Function `evaluate_required_nodes`

Return one finding per unsatisfied required node (empty means all satisfied).

`evaluate_required_nodes(required_node_ids: Iterable[str], results_by_node: Mapping[str, ScenarioResult], *, check_phases: bool = False) -> list[NodeFinding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `required_node_ids` | `Iterable[str]` |  | Node IDs that must have passed. |
| `results_by_node` | `Mapping[str, ScenarioResult]` |  | Recorded results keyed by node ID. |
| `check_phases` | `bool` | `False` | Also require clean setup/call/teardown phases. |

Returns: `list[NodeFinding]` — Findings in sorted node order.
