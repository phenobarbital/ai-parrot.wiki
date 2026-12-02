# parrot.semantic.accounting.evaluation

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-semantic/src/parrot/semantic/accounting/evaluation.py)

Shared exact formula evaluation (FEAT-713, spec numeric contract rev 0.3). Standard library only.

## Alias `AccountingExecutionError`

Re-exported from [`parrot.semantic.accounting.errors.AccountingExecutionError`](API-Reference-parrot.semantic.accounting.errors).

## Alias `MetricPlan`

Re-exported from [`parrot.semantic.accounting.models.MetricPlan`](API-Reference-parrot.semantic.accounting.models).

## Alias `PlanExpr`

Re-exported from [`parrot.semantic.accounting.models.PlanExpr`](API-Reference-parrot.semantic.accounting.models).

## Function `evaluate_rows`

Validate exact aggregates, evaluate formulas and round final columns once; preserve grain/dimensions.

`evaluate_rows(plan: MetricPlan, rows: Sequence[Mapping[str, Any]]) -> tuple[dict, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan` | `MetricPlan` |  |  |
| `rows` | `Sequence[Mapping[str, Any]]` |  |  |

Returns: `tuple[dict, ...]`

Raises:

- `AccountingExecutionError` — floats, malformed aggregates or precision/scale overflow.
