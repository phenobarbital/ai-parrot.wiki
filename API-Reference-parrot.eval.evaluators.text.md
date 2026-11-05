# parrot.eval.evaluators.text

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/eval/evaluators/text.py)

Deterministic reference-based text metrics (FEAT-652, Module 2).

``exact_match`` / ``contains`` / ``token_f1`` score ``trajectory.final_output``
against ``task.expected`` — no LLM anywhere in this module.

## Class `ContainsMatch`

Fraction of ``expected["must_contain"]`` found in the output; passed by ``mode`` ("all" | "any").

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `Literal['all', 'any']` | `'all'` |  |
| `regex` | `bool` | `False` |  |
| `ignore_case` | `bool` | `True` |  |

### Method `ContainsMatch.score`

Score the fraction of required substrings or patterns found in the output.

`score(task: EvalTask, trajectory: Trajectory, sandbox: Sandbox | None = None) -> MetricScore`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task` | `EvalTask` |  |  |
| `trajectory` | `Trajectory` |  |  |
| `sandbox` | `Sandbox \| None` | `None` |  |

Returns: `MetricScore`

## Alias `EvalTask`

Re-exported from [`parrot.eval.models.EvalTask`](API-Reference-parrot.eval.models).

## Class `ExactMatch`

1.0 iff the normalized output equals any accepted answer; passed == (value == 1.0).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `casefold` | `bool` | `True` |  |
| `strip_punct` | `bool` | `True` |  |

### Method `ExactMatch.score`

Score the final output against any accepted exact answer.

`score(task: EvalTask, trajectory: Trajectory, sandbox: Sandbox | None = None) -> MetricScore`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task` | `EvalTask` |  |  |
| `trajectory` | `Trajectory` |  |  |
| `sandbox` | `Sandbox \| None` | `None` |  |

Returns: `MetricScore`

## Alias `Metric`

Re-exported from [`parrot.eval.evaluators.base.Metric`](API-Reference-parrot.eval.evaluators.base).

## Alias `MetricScore`

Re-exported from [`parrot.eval.models.MetricScore`](API-Reference-parrot.eval.models).

## Alias `Sandbox`

Re-exported from [`parrot.eval.sandbox.base.Sandbox`](API-Reference-parrot.eval.sandbox.base).

## Class `TokenF1`

SQuAD-style token F1 vs. the best accepted answer; passed == value >= threshold.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `threshold` | `float` | `0.5` |  |

### Method `TokenF1.score`

Score the final output against the best token-overlap answer.

`score(task: EvalTask, trajectory: Trajectory, sandbox: Sandbox | None = None) -> MetricScore`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task` | `EvalTask` |  |  |
| `trajectory` | `Trajectory` |  |  |
| `sandbox` | `Sandbox \| None` | `None` |  |

Returns: `MetricScore`

## Alias `Trajectory`

Re-exported from [`parrot.eval.models.Trajectory`](API-Reference-parrot.eval.models).

## Function `normalize_text`

Casefold, strip ASCII punctuation and collapse whitespace.

`normalize_text(text: str, *, casefold: bool = True, strip_punct: bool = True) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `casefold` | `bool` | `True` |  |
| `strip_punct` | `bool` | `True` |  |

Returns: `str`

## Alias `register_metric`

Re-exported from [`parrot.eval.registry.register_metric`](API-Reference-parrot.eval.registry).
