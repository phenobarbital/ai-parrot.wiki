# parrot.eval

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/eval/__init__.py)

Generic Agent Evaluation Harness — public surface.

FEAT-217. All public names for the ``parrot.eval`` package are re-exported
from here so callers can do:

    from parrot.eval import EvalRunner, EvalTask, Trajectory, StateBasedEvaluator

``EvalTask.model_rebuild()`` is called here once ``SandboxSpec`` is available
to resolve the forward reference in the ``sandbox_spec`` field.

## Alias `AbstractEvaluator`

Re-exported from [`parrot.eval.evaluators.base.AbstractEvaluator`](API-Reference-parrot.eval.evaluators.base).

## Alias `AgentFactory`

Re-exported from [`parrot.eval.sandbox.base.AgentFactory`](API-Reference-parrot.eval.sandbox.base).

## Alias `BaselineStore`

Re-exported from [`parrot.eval.regression.BaselineStore`](API-Reference-parrot.eval.regression).

## Alias `CompositeEvaluator`

Re-exported from [`parrot.eval.evaluators.composite.CompositeEvaluator`](API-Reference-parrot.eval.evaluators.composite).

## Alias `ContainsMatch`

Re-exported from [`parrot.eval.evaluators.text.ContainsMatch`](API-Reference-parrot.eval.evaluators.text).

## Alias `ConversationalRollout`

Re-exported from [`parrot.eval.rollout.ConversationalRollout`](API-Reference-parrot.eval.rollout).

## Alias `DatabaseToolkitBinder`

Re-exported from [`parrot.eval.sandbox.state.DatabaseToolkitBinder`](API-Reference-parrot.eval.sandbox.state).

## Alias `DatasetLoader`

Re-exported from [`parrot.eval.datasets.DatasetLoader`](API-Reference-parrot.eval.datasets).

## Alias `DictStateBackend`

Re-exported from [`parrot.eval.sandbox.state.DictStateBackend`](API-Reference-parrot.eval.sandbox.state).

## Alias `EvalDataset`

Re-exported from [`parrot.eval.models.EvalDataset`](API-Reference-parrot.eval.models).

## Alias `EvalReport`

Re-exported from [`parrot.eval.runner.EvalReport`](API-Reference-parrot.eval.runner).

## Alias `EvalReportSink`

Re-exported from [`parrot.eval.sink.EvalReportSink`](API-Reference-parrot.eval.sink).

## Alias `EvalResult`

Re-exported from [`parrot.eval.models.EvalResult`](API-Reference-parrot.eval.models).

## Alias `EvalRolloutCompleted`

Re-exported from [`parrot.eval.events.EvalRolloutCompleted`](API-Reference-parrot.eval.events).

## Alias `EvalRolloutFailed`

Re-exported from [`parrot.eval.events.EvalRolloutFailed`](API-Reference-parrot.eval.events).

## Alias `EvalRolloutStarted`

Re-exported from [`parrot.eval.events.EvalRolloutStarted`](API-Reference-parrot.eval.events).

## Alias `EvalRunCompleted`

Re-exported from [`parrot.eval.events.EvalRunCompleted`](API-Reference-parrot.eval.events).

## Alias `EvalRunConfig`

Re-exported from [`parrot.eval.runner.EvalRunConfig`](API-Reference-parrot.eval.runner).

## Alias `EvalRunStarted`

Re-exported from [`parrot.eval.events.EvalRunStarted`](API-Reference-parrot.eval.events).

## Alias `EvalRunner`

Re-exported from [`parrot.eval.runner.EvalRunner`](API-Reference-parrot.eval.runner).

## Alias `EvalTask`

Re-exported from [`parrot.eval.models.EvalTask`](API-Reference-parrot.eval.models).

## Alias `ExactMatch`

Re-exported from [`parrot.eval.evaluators.text.ExactMatch`](API-Reference-parrot.eval.evaluators.text).

## Alias `ExecResult`

Re-exported from [`parrot.eval.sandbox.base.ExecResult`](API-Reference-parrot.eval.sandbox.base).

## Alias `GroundednessMetric`

Re-exported from [`parrot.eval.evaluators.groundedness.GroundednessMetric`](API-Reference-parrot.eval.evaluators.groundedness).

## Alias `HFDatasetLoader`

Re-exported from [`parrot.eval.datasets.HFDatasetLoader`](API-Reference-parrot.eval.datasets).

## Alias `InMemoryBaselineStore`

Re-exported from [`parrot.eval.regression.InMemoryBaselineStore`](API-Reference-parrot.eval.regression).

## Alias `InMemoryJudgeCache`

Re-exported from [`parrot.eval.judge.InMemoryJudgeCache`](API-Reference-parrot.eval.judge).

## Alias `InMemoryStateSandbox`

Re-exported from [`parrot.eval.sandbox.state.InMemoryStateSandbox`](API-Reference-parrot.eval.sandbox.state).

## Alias `InMemoryStateSandboxProvider`

Re-exported from [`parrot.eval.sandbox.state.InMemoryStateSandboxProvider`](API-Reference-parrot.eval.sandbox.state).

## Alias `JSONLDatasetLoader`

Re-exported from [`parrot.eval.datasets.JSONLDatasetLoader`](API-Reference-parrot.eval.datasets).

## Alias `JiraToolkitBinder`

Re-exported from [`parrot.eval.sandbox.state.JiraToolkitBinder`](API-Reference-parrot.eval.sandbox.state).

## Alias `JudgeCache`

Re-exported from [`parrot.eval.judge.JudgeCache`](API-Reference-parrot.eval.judge).

## Alias `JudgeCriterion`

Re-exported from [`parrot.eval.judge.JudgeCriterion`](API-Reference-parrot.eval.judge).

## Alias `JudgeVerdict`

Re-exported from [`parrot.eval.judge.JudgeVerdict`](API-Reference-parrot.eval.judge).

## Alias `LLMJudgeMetric`

Re-exported from [`parrot.eval.evaluators.llm_judge.LLMJudgeMetric`](API-Reference-parrot.eval.evaluators.llm_judge).

## Alias `LLMUserSimulator`

Re-exported from [`parrot.eval.rollout.LLMUserSimulator`](API-Reference-parrot.eval.rollout).

## Alias `Metric`

Re-exported from [`parrot.eval.evaluators.base.Metric`](API-Reference-parrot.eval.evaluators.base).

## Alias `MetricScore`

Re-exported from [`parrot.eval.models.MetricScore`](API-Reference-parrot.eval.models).

## Alias `NoopSandbox`

Re-exported from [`parrot.eval.sandbox.base.NoopSandbox`](API-Reference-parrot.eval.sandbox.base).

## Alias `NoopSandboxProvider`

Re-exported from [`parrot.eval.sandbox.base.NoopSandboxProvider`](API-Reference-parrot.eval.sandbox.base).

## Alias `PostgresBaselineStore`

Re-exported from [`parrot.eval.regression.PostgresBaselineStore`](API-Reference-parrot.eval.regression).

## Alias `PostgresEvalSink`

Re-exported from [`parrot.eval.sink.PostgresEvalSink`](API-Reference-parrot.eval.sink).

## Alias `PostgresJudgeCache`

Re-exported from [`parrot.eval.judge.PostgresJudgeCache`](API-Reference-parrot.eval.judge).

## Alias `RegressionVerdict`

Re-exported from [`parrot.eval.regression.RegressionVerdict`](API-Reference-parrot.eval.regression).

## Alias `RolloutStrategy`

Re-exported from [`parrot.eval.rollout.RolloutStrategy`](API-Reference-parrot.eval.rollout).

## Alias `Rubric`

Re-exported from [`parrot.eval.judge.Rubric`](API-Reference-parrot.eval.judge).

## Alias `Sandbox`

Re-exported from [`parrot.eval.sandbox.base.Sandbox`](API-Reference-parrot.eval.sandbox.base).

## Alias `SandboxProvider`

Re-exported from [`parrot.eval.sandbox.base.SandboxProvider`](API-Reference-parrot.eval.sandbox.base).

## Alias `SandboxSpec`

Re-exported from [`parrot.eval.sandbox.base.SandboxSpec`](API-Reference-parrot.eval.sandbox.base).

## Alias `SingleTurnRollout`

Re-exported from [`parrot.eval.rollout.SingleTurnRollout`](API-Reference-parrot.eval.rollout).

## Alias `StateBackend`

Re-exported from [`parrot.eval.sandbox.state.StateBackend`](API-Reference-parrot.eval.sandbox.state).

## Alias `StateBasedEvaluator`

Re-exported from [`parrot.eval.evaluators.state_based.StateBasedEvaluator`](API-Reference-parrot.eval.evaluators.state_based).

## Alias `StateMatch`

Re-exported from [`parrot.eval.evaluators.state_based.StateMatch`](API-Reference-parrot.eval.evaluators.state_based).

## Alias `TokenF1`

Re-exported from [`parrot.eval.evaluators.text.TokenF1`](API-Reference-parrot.eval.evaluators.text).

## Alias `TokenUsage`

Re-exported from [`parrot.eval.models.TokenUsage`](API-Reference-parrot.eval.models).

## Alias `ToolCallRecord`

Re-exported from [`parrot.eval.models.ToolCallRecord`](API-Reference-parrot.eval.models).

## Alias `ToolkitBinder`

Re-exported from [`parrot.eval.sandbox.state.ToolkitBinder`](API-Reference-parrot.eval.sandbox.state).

## Alias `Trajectory`

Re-exported from [`parrot.eval.models.Trajectory`](API-Reference-parrot.eval.models).

## Alias `TurnRecord`

Re-exported from [`parrot.eval.models.TurnRecord`](API-Reference-parrot.eval.models).

## Alias `UserSimulator`

Re-exported from [`parrot.eval.rollout.UserSimulator`](API-Reference-parrot.eval.rollout).

## Alias `YAMLDatasetLoader`

Re-exported from [`parrot.eval.datasets.YAMLDatasetLoader`](API-Reference-parrot.eval.datasets).

## Alias `check_regression`

Re-exported from [`parrot.eval.regression.check_regression`](API-Reference-parrot.eval.regression).

## Alias `get_evaluator`

Re-exported from [`parrot.eval.registry.get_evaluator`](API-Reference-parrot.eval.registry).

## Alias `get_metric`

Re-exported from [`parrot.eval.registry.get_metric`](API-Reference-parrot.eval.registry).

## Alias `judge_cache_key`

Re-exported from [`parrot.eval.judge.judge_cache_key`](API-Reference-parrot.eval.judge).

## Alias `list_evaluators`

Re-exported from [`parrot.eval.registry.list_evaluators`](API-Reference-parrot.eval.registry).

## Alias `list_metrics`

Re-exported from [`parrot.eval.registry.list_metrics`](API-Reference-parrot.eval.registry).

## Alias `normalize_text`

Re-exported from [`parrot.eval.evaluators.text.normalize_text`](API-Reference-parrot.eval.evaluators.text).

## Alias `register_evaluator`

Re-exported from [`parrot.eval.registry.register_evaluator`](API-Reference-parrot.eval.registry).

## Alias `register_metric`

Re-exported from [`parrot.eval.registry.register_metric`](API-Reference-parrot.eval.registry).
