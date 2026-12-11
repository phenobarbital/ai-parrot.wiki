# parrot.eval.evaluators.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/eval/evaluators/base.py)

Abstract base classes for evaluation metrics and evaluators.

FEAT-217 — Module 6.  These ABCs define the scoring contract — the
polymorphic point of the harness.  Concrete implementations register
themselves via ``@register_metric`` / ``@register_evaluator``.

## Class `AbstractEvaluator`

Abstract base for evaluators that combine one or more metrics.

An ``AbstractEvaluator`` aggregates metric scores into a single
``EvalResult``.  Concrete subclasses are registered via
``@register_evaluator(name)``.

### Method `AbstractEvaluator.evaluate`

Evaluate *trajectory* against *task* and return a scored result.

`evaluate(task: EvalTask, trajectory: Trajectory, sandbox: Sandbox | None = None) -> EvalResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task` | `EvalTask` |  | The evaluation task (inputs + expected/goal state). |
| `trajectory` | `Trajectory` |  | The recorded agent trajectory. |
| `sandbox` | `Sandbox \| None` | `None` | Live sandbox, if the final state has not been captured yet (``trajectory.final_state is None``). |

Returns: `EvalResult` — ``EvalResult`` with per-metric scores and an overall ``passed`` flag.

## Alias `EvalResult`

Re-exported from [`parrot.eval.models.EvalResult`](API-Reference-parrot.eval.models).

## Alias `EvalTask`

Re-exported from [`parrot.eval.models.EvalTask`](API-Reference-parrot.eval.models).

## Class `Metric`

Abstract base for a single evaluation metric.

A ``Metric`` computes a normalized score for one (task, trajectory) pair.
Concrete subclasses are registered via ``@register_metric(name)`` and
stored in the metric registry.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` | Registry name of this metric (e.g. ``"state_match"``). |

### Method `Metric.score`

Compute a metric score for *trajectory* on *task*.

`score(task: EvalTask, trajectory: Trajectory, sandbox: Sandbox | None = None) -> MetricScore`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task` | `EvalTask` |  | The evaluation task (inputs + expected/goal state). |
| `trajectory` | `Trajectory` |  | The recorded agent trajectory. |
| `sandbox` | `Sandbox \| None` | `None` | Live sandbox, if available (enables re-scoring without re-running; prefer ``trajectory.final_state`` when set). |

Returns: `MetricScore` — ``MetricScore`` with a normalized ``value`` in ``[0.0, 1.0]`` and an optional ``passed`` flag.

## Alias `MetricScore`

Re-exported from [`parrot.eval.models.MetricScore`](API-Reference-parrot.eval.models).

## Alias `Sandbox`

Re-exported from [`parrot.eval.sandbox.base.Sandbox`](API-Reference-parrot.eval.sandbox.base).

## Alias `Trajectory`

Re-exported from [`parrot.eval.models.Trajectory`](API-Reference-parrot.eval.models).
