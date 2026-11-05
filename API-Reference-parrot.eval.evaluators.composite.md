# parrot.eval.evaluators.composite

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/eval/evaluators/composite.py)

CompositeEvaluator — combine any registered metrics (FEAT-652, Module 2).

## Alias `AbstractEvaluator`

Re-exported from [`parrot.eval.evaluators.base.AbstractEvaluator`](API-Reference-parrot.eval.evaluators.base).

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

Re-exported from [`parrot.eval.models.EvalResult`](API-Reference-parrot.eval.models).

## Alias `EvalTask`

Re-exported from [`parrot.eval.models.EvalTask`](API-Reference-parrot.eval.models).

## Alias `Metric`

Re-exported from [`parrot.eval.evaluators.base.Metric`](API-Reference-parrot.eval.evaluators.base).

## Alias `MetricScore`

Re-exported from [`parrot.eval.models.MetricScore`](API-Reference-parrot.eval.models).

## Alias `Sandbox`

Re-exported from [`parrot.eval.sandbox.base.Sandbox`](API-Reference-parrot.eval.sandbox.base).

## Alias `Trajectory`

Re-exported from [`parrot.eval.models.Trajectory`](API-Reference-parrot.eval.models).

## Attribute `logger`

## Alias `register_evaluator`

Re-exported from [`parrot.eval.registry.register_evaluator`](API-Reference-parrot.eval.registry).
