# parrot.eval.evaluators.composite

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/eval/evaluators/composite.py)

CompositeEvaluator — combine any registered metrics (FEAT-652, Module 2).

## Alias `AbstractEvaluator`

Re-exported from [`parrot.eval.evaluators.base.AbstractEvaluator`](ref:parrot.eval.evaluators.base).

## Class `CompositeEvaluator`

Run metrics and apply required and weighted-threshold pass semantics.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metrics` | `Sequence[Metric]` |  |  |
| `required` | `Collection[str]` | `()` |  |
| `threshold` | `float` | `1.0` |  |
| `weights` | `Mapping[str, float] \| None` | `None` |  |

### Method `CompositeEvaluator.evaluate`

Evaluate all metrics, recording an individual failure on exceptions.

`evaluate(task: EvalTask, trajectory: Trajectory, sandbox: Sandbox | None = None) -> EvalResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task` | `EvalTask` |  |  |
| `trajectory` | `Trajectory` |  |  |
| `sandbox` | `Sandbox \| None` | `None` |  |

Returns: `EvalResult`

## Alias `EvalResult`

Re-exported from [`parrot.eval.models.EvalResult`](ref:parrot.eval.models).

## Alias `EvalTask`

Re-exported from [`parrot.eval.models.EvalTask`](ref:parrot.eval.models).

## Alias `Metric`

Re-exported from [`parrot.eval.evaluators.base.Metric`](ref:parrot.eval.evaluators.base).

## Alias `MetricScore`

Re-exported from [`parrot.eval.models.MetricScore`](ref:parrot.eval.models).

## Alias `Sandbox`

Re-exported from [`parrot.eval.sandbox.base.Sandbox`](ref:parrot.eval.sandbox.base).

## Alias `Trajectory`

Re-exported from [`parrot.eval.models.Trajectory`](ref:parrot.eval.models).

## Attribute `logger`

## Alias `register_evaluator`

Re-exported from [`parrot.eval.registry.register_evaluator`](ref:parrot.eval.registry).
