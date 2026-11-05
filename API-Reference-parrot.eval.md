# parrot.eval

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/eval/__init__.py)

Generic Agent Evaluation Harness — public surface.

FEAT-217. All public names for the ``parrot.eval`` package are re-exported
from here so callers can do:

    from parrot.eval import EvalRunner, EvalTask, Trajectory, StateBasedEvaluator

``EvalTask.model_rebuild()`` is called here once ``SandboxSpec`` is available
to resolve the forward reference in the ``sandbox_spec`` field.

## Alias `AbstractEvaluator`

Re-exported from [`parrot.eval.evaluators.base.AbstractEvaluator`](ref:parrot.eval.evaluators.base).

## Alias `AgentFactory`

Re-exported from [`parrot.eval.sandbox.base.AgentFactory`](ref:parrot.eval.sandbox.base).

## Alias `BaselineStore`

Re-exported from [`parrot.eval.regression.BaselineStore`](ref:parrot.eval.regression).

## Alias `CompositeEvaluator`

Re-exported from [`parrot.eval.evaluators.composite.CompositeEvaluator`](ref:parrot.eval.evaluators.composite).

## Alias `ContainsMatch`

Re-exported from [`parrot.eval.evaluators.text.ContainsMatch`](ref:parrot.eval.evaluators.text).

## Alias `ConversationalRollout`

Re-exported from [`parrot.eval.rollout.ConversationalRollout`](ref:parrot.eval.rollout).

## Alias `DatabaseToolkitBinder`

Re-exported from [`parrot.eval.sandbox.state.DatabaseToolkitBinder`](ref:parrot.eval.sandbox.state).

## Alias `DatasetLoader`

Re-exported from [`parrot.eval.datasets.DatasetLoader`](ref:parrot.eval.datasets).

## Alias `DictStateBackend`

Re-exported from [`parrot.eval.sandbox.state.DictStateBackend`](ref:parrot.eval.sandbox.state).

## Alias `EvalDataset`

Re-exported from [`parrot.eval.models.EvalDataset`](ref:parrot.eval.models).

## Alias `EvalReport`

Re-exported from [`parrot.eval.runner.EvalReport`](ref:parrot.eval.runner).

## Alias `EvalReportSink`

Re-exported from [`parrot.eval.sink.EvalReportSink`](ref:parrot.eval.sink).

## Alias `EvalResult`

Re-exported from [`parrot.eval.models.EvalResult`](ref:parrot.eval.models).

## Alias `EvalRolloutCompleted`

Re-exported from [`parrot.eval.events.EvalRolloutCompleted`](ref:parrot.eval.events).

## Alias `EvalRolloutFailed`

Re-exported from [`parrot.eval.events.EvalRolloutFailed`](ref:parrot.eval.events).

## Alias `EvalRolloutStarted`

Re-exported from [`parrot.eval.events.EvalRolloutStarted`](ref:parrot.eval.events).

## Alias `EvalRunCompleted`

Re-exported from [`parrot.eval.events.EvalRunCompleted`](ref:parrot.eval.events).

## Alias `EvalRunConfig`

Re-exported from [`parrot.eval.runner.EvalRunConfig`](ref:parrot.eval.runner).

## Alias `EvalRunStarted`

Re-exported from [`parrot.eval.events.EvalRunStarted`](ref:parrot.eval.events).

## Alias `EvalRunner`

Re-exported from [`parrot.eval.runner.EvalRunner`](ref:parrot.eval.runner).

## Alias `EvalTask`

Re-exported from [`parrot.eval.models.EvalTask`](ref:parrot.eval.models).

## Alias `ExactMatch`

Re-exported from [`parrot.eval.evaluators.text.ExactMatch`](ref:parrot.eval.evaluators.text).

## Alias `ExecResult`

Re-exported from [`parrot.eval.sandbox.base.ExecResult`](ref:parrot.eval.sandbox.base).

## Alias `GroundednessMetric`

Re-exported from [`parrot.eval.evaluators.groundedness.GroundednessMetric`](ref:parrot.eval.evaluators.groundedness).

## Alias `HFDatasetLoader`

Re-exported from [`parrot.eval.datasets.HFDatasetLoader`](ref:parrot.eval.datasets).

## Alias `InMemoryBaselineStore`

Re-exported from [`parrot.eval.regression.InMemoryBaselineStore`](ref:parrot.eval.regression).

## Alias `InMemoryJudgeCache`

Re-exported from [`parrot.eval.judge.InMemoryJudgeCache`](ref:parrot.eval.judge).

## Alias `InMemoryStateSandbox`

Re-exported from [`parrot.eval.sandbox.state.InMemoryStateSandbox`](ref:parrot.eval.sandbox.state).

## Alias `InMemoryStateSandboxProvider`

Re-exported from [`parrot.eval.sandbox.state.InMemoryStateSandboxProvider`](ref:parrot.eval.sandbox.state).

## Alias `JSONLDatasetLoader`

Re-exported from [`parrot.eval.datasets.JSONLDatasetLoader`](ref:parrot.eval.datasets).

## Alias `JiraToolkitBinder`

Re-exported from [`parrot.eval.sandbox.state.JiraToolkitBinder`](ref:parrot.eval.sandbox.state).

## Alias `JudgeCache`

Re-exported from [`parrot.eval.judge.JudgeCache`](ref:parrot.eval.judge).

## Alias `JudgeCriterion`

Re-exported from [`parrot.eval.judge.JudgeCriterion`](ref:parrot.eval.judge).

## Alias `JudgeVerdict`

Re-exported from [`parrot.eval.judge.JudgeVerdict`](ref:parrot.eval.judge).

## Alias `LLMJudgeMetric`

Re-exported from [`parrot.eval.evaluators.llm_judge.LLMJudgeMetric`](ref:parrot.eval.evaluators.llm_judge).

## Alias `LLMUserSimulator`

Re-exported from [`parrot.eval.rollout.LLMUserSimulator`](ref:parrot.eval.rollout).

## Alias `Metric`

Re-exported from [`parrot.eval.evaluators.base.Metric`](ref:parrot.eval.evaluators.base).

## Alias `MetricScore`

Re-exported from [`parrot.eval.models.MetricScore`](ref:parrot.eval.models).

## Alias `NoopSandbox`

Re-exported from [`parrot.eval.sandbox.base.NoopSandbox`](ref:parrot.eval.sandbox.base).

## Alias `NoopSandboxProvider`

Re-exported from [`parrot.eval.sandbox.base.NoopSandboxProvider`](ref:parrot.eval.sandbox.base).

## Alias `PostgresBaselineStore`

Re-exported from [`parrot.eval.regression.PostgresBaselineStore`](ref:parrot.eval.regression).

## Alias `PostgresEvalSink`

Re-exported from [`parrot.eval.sink.PostgresEvalSink`](ref:parrot.eval.sink).

## Alias `PostgresJudgeCache`

Re-exported from [`parrot.eval.judge.PostgresJudgeCache`](ref:parrot.eval.judge).

## Alias `RegressionVerdict`

Re-exported from [`parrot.eval.regression.RegressionVerdict`](ref:parrot.eval.regression).

## Alias `RolloutStrategy`

Re-exported from [`parrot.eval.rollout.RolloutStrategy`](ref:parrot.eval.rollout).

## Alias `Rubric`

Re-exported from [`parrot.eval.judge.Rubric`](ref:parrot.eval.judge).

## Alias `Sandbox`

Re-exported from [`parrot.eval.sandbox.base.Sandbox`](ref:parrot.eval.sandbox.base).

## Alias `SandboxProvider`

Re-exported from [`parrot.eval.sandbox.base.SandboxProvider`](ref:parrot.eval.sandbox.base).

## Alias `SandboxSpec`

Re-exported from [`parrot.eval.sandbox.base.SandboxSpec`](ref:parrot.eval.sandbox.base).

## Alias `SingleTurnRollout`

Re-exported from [`parrot.eval.rollout.SingleTurnRollout`](ref:parrot.eval.rollout).

## Alias `StateBackend`

Re-exported from [`parrot.eval.sandbox.state.StateBackend`](ref:parrot.eval.sandbox.state).

## Alias `StateBasedEvaluator`

Re-exported from [`parrot.eval.evaluators.state_based.StateBasedEvaluator`](ref:parrot.eval.evaluators.state_based).

## Alias `StateMatch`

Re-exported from [`parrot.eval.evaluators.state_based.StateMatch`](ref:parrot.eval.evaluators.state_based).

## Alias `TokenF1`

Re-exported from [`parrot.eval.evaluators.text.TokenF1`](ref:parrot.eval.evaluators.text).

## Alias `TokenUsage`

Re-exported from [`parrot.eval.models.TokenUsage`](ref:parrot.eval.models).

## Alias `ToolCallRecord`

Re-exported from [`parrot.eval.models.ToolCallRecord`](ref:parrot.eval.models).

## Alias `ToolkitBinder`

Re-exported from [`parrot.eval.sandbox.state.ToolkitBinder`](ref:parrot.eval.sandbox.state).

## Alias `Trajectory`

Re-exported from [`parrot.eval.models.Trajectory`](ref:parrot.eval.models).

## Alias `TurnRecord`

Re-exported from [`parrot.eval.models.TurnRecord`](ref:parrot.eval.models).

## Alias `UserSimulator`

Re-exported from [`parrot.eval.rollout.UserSimulator`](ref:parrot.eval.rollout).

## Alias `YAMLDatasetLoader`

Re-exported from [`parrot.eval.datasets.YAMLDatasetLoader`](ref:parrot.eval.datasets).

## Alias `check_regression`

Re-exported from [`parrot.eval.regression.check_regression`](ref:parrot.eval.regression).

## Alias `get_evaluator`

Re-exported from [`parrot.eval.registry.get_evaluator`](ref:parrot.eval.registry).

## Alias `get_metric`

Re-exported from [`parrot.eval.registry.get_metric`](ref:parrot.eval.registry).

## Alias `judge_cache_key`

Re-exported from [`parrot.eval.judge.judge_cache_key`](ref:parrot.eval.judge).

## Alias `list_evaluators`

Re-exported from [`parrot.eval.registry.list_evaluators`](ref:parrot.eval.registry).

## Alias `list_metrics`

Re-exported from [`parrot.eval.registry.list_metrics`](ref:parrot.eval.registry).

## Alias `normalize_text`

Re-exported from [`parrot.eval.evaluators.text.normalize_text`](ref:parrot.eval.evaluators.text).

## Alias `register_evaluator`

Re-exported from [`parrot.eval.registry.register_evaluator`](ref:parrot.eval.registry).

## Alias `register_metric`

Re-exported from [`parrot.eval.registry.register_metric`](ref:parrot.eval.registry).
