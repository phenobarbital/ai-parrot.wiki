# parrot.eval.evaluators.llm_judge

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/eval/evaluators/llm_judge.py)

LLMJudgeMetric — rubric-based LLM-as-judge with cache and self-consistency (FEAT-652, Module 5).

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Alias `EvalTask`

Re-exported from [`parrot.eval.models.EvalTask`](API-Reference-parrot.eval.models).

## Alias `JudgeCache`

Re-exported from [`parrot.eval.judge.JudgeCache`](API-Reference-parrot.eval.judge).

## Alias `JudgeVerdict`

Re-exported from [`parrot.eval.judge.JudgeVerdict`](API-Reference-parrot.eval.judge).

## Class `LLMJudgeMetric`

Judge ``final_output`` against a ``Rubric`` with a pinned judge model.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `'AbstractClient'` |  |  |
| `judge_model` | `str` |  |  |
| `rubric` | `Rubric` |  |  |
| `cache` | `JudgeCache \| None` | `None` |  |
| `n_samples` | `int` | `1` |  |
| `model_under_test` | `str \| None` | `None` |  |
| `max_tokens` | `int` | `1024` |  |

### Method `LLMJudgeMetric.build_prompt`

Render the question, expected answer, candidate answer, and rubric as strict JSON instructions.

`build_prompt(task: EvalTask, answer: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task` | `EvalTask` |  |  |
| `answer` | `str` |  |  |

Returns: `str`

### Method `LLMJudgeMetric.score`

Score a trajectory with cached, self-consistent rubric judgments.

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

## Alias `PROMPT_VERSION`

Re-exported from [`parrot.eval.judge.models.PROMPT_VERSION`](API-Reference-parrot.eval.judge.models).

## Alias `Rubric`

Re-exported from [`parrot.eval.judge.Rubric`](API-Reference-parrot.eval.judge).

## Alias `Sandbox`

Re-exported from [`parrot.eval.sandbox.base.Sandbox`](API-Reference-parrot.eval.sandbox.base).

## Alias `Trajectory`

Re-exported from [`parrot.eval.models.Trajectory`](API-Reference-parrot.eval.models).

## Alias `judge_cache_key`

Re-exported from [`parrot.eval.judge.judge_cache_key`](API-Reference-parrot.eval.judge).

## Attribute `logger`

## Alias `register_metric`

Re-exported from [`parrot.eval.registry.register_metric`](API-Reference-parrot.eval.registry).
