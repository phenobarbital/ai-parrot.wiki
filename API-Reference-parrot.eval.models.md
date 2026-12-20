# parrot.eval.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/eval/models.py)

Pydantic v2 data models for the Generic Agent Evaluation Harness.

FEAT-217 — All evaluation data contracts live here.  No behavior — pure data.
``SandboxSpec`` is defined in ``parrot.eval.sandbox.base`` and referenced
via a forward reference in ``EvalTask``; call ``EvalTask.model_rebuild()``
once ``SandboxSpec`` is importable (done in ``parrot/eval/__init__.py``).

## Class `EvalDataset`

A named collection of evaluation tasks.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Human-readable dataset name (used in reports and baselines). |
| `tasks` | `list[EvalTask]` |  | Ordered list of tasks to evaluate. |

## Class `EvalResult`

Evaluation outcome for a single (task, attempt) pair.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  | ID of the evaluated task. |
| `attempt` | `int` |  | Attempt index this result covers. |
| `scores` | `list[MetricScore]` |  | Per-metric scores. |
| `passed` | `bool` |  | Aggregate pass/fail: ``True`` iff all metrics passed. |
| `trajectory` | `Trajectory` |  | The trajectory used to produce this result. |

## Class `EvalTask`

A single evaluation task (input + ground-truth expectation).

Frozen so that dataset records are immutable after construction.
``sandbox_spec`` uses a forward reference resolved once
``SandboxSpec`` is importable.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  | Unique identifier for the task. |
| `inputs` | `dict[str, Any]` |  | Free-form input dict passed to the agent. |
| `expected` | `dict[str, Any] \| None` | `None` | Gold answer / goal state / test command (eval-type specific). |
| `sandbox_spec` | `'SandboxSpec \| None'` | `None` | Optional sandbox configuration for this task. |
| `user_scenario` | `str \| None` | `None` | Natural language scenario for the LLM user simulator. |
| `tags` | `list[str]` |  | Grouping labels for per-tag aggregation in the report. |
| `metadata` | `dict[str, Any]` |  | Arbitrary metadata attached to the task record. |

## Class `MetricScore`

Score for a single metric on one attempt.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Metric name (e.g. ``"state_match"``). |
| `value` | `float` |  | Normalized score in ``[0.0, 1.0]``; binary metrics use 0.0 or 1.0. |
| `passed` | `bool \| None` | `None` | Whether the metric threshold was met, when applicable. |
| `detail` | `dict[str, Any]` |  | Additional scoring detail (mismatches, forbidden entities, …). |

## Alias `SandboxSpec`

Re-exported from [`parrot.eval.sandbox.base.SandboxSpec`](API-Reference-parrot.eval.sandbox.base).

## Class `TokenUsage`

Aggregated token counts for a trajectory attempt.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `int` | `0` | Total prompt/input tokens consumed. |
| `completion` | `int` | `0` | Total completion/output tokens consumed. |
| `total` | `int` | `0` | Sum of prompt and completion tokens. |

## Class `ToolCallRecord`

Record of a single tool invocation during a trajectory turn.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Tool name called. |
| `arguments` | `dict[str, Any]` |  | Arguments passed to the tool. |
| `result` | `Any \| None` | `None` | Return value of the tool, if available. |
| `error` | `str \| None` | `None` | Error string if the tool raised, otherwise ``None``. |
| `latency_ms` | `float \| None` | `None` | Wall-clock time for the tool call in milliseconds. |

## Class `Trajectory`

Full record of one agent attempt on a task.

Retained raw in the report so old runs can be re-scored offline
without re-running the agent (spec D5).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  | ID of the ``EvalTask`` this trajectory covers. |
| `attempt` | `int` |  | Attempt index (1-based, up to ``k``). |
| `turns` | `list[TurnRecord]` |  | Ordered list of conversational turns. |
| `final_output` | `Any \| None` | `None` | Final agent response (text or structured output). |
| `final_state` | `dict[str, Any] \| None` | `None` | Snapshot of world state captured after the rollout. |
| `tokens` | `TokenUsage` |  | Aggregated token usage. |
| `cost_usd` | `float` | `0.0` | Estimated cost in US dollars. |
| `setup_latency_ms` | `float` | `0.0` | Time to instantiate and bind the agent. |
| `latency_ms` | `float` | `0.0` | Rollout-only wall-clock time. |
| `error` | `str \| None` | `None` | Exception string if the attempt failed, otherwise ``None``. |
| `trace_context` | `dict[str, str] \| None` | `None` | W3C traceparent/tracestate for distributed tracing. |
| `model` | `str \| None` | `None` | Model identifier of the last agent response, when known. |
| `response_metadata` | `dict[str, Any]` |  | ``AIMessage.metadata`` of the last agent response — guardrail reports, routing trace, and similar response context. |

## Class `TurnRecord`

A single conversational turn in a trajectory.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `role` | `Literal['user', 'agent', 'tool', 'system']` |  | Speaker role — ``"user"``, ``"agent"``, ``"tool"``, or ``"system"``. |
| `content` | `str \| None` | `None` | Text content of the turn (may be ``None`` for tool-only turns). |
| `tool_calls` | `list[ToolCallRecord]` |  | Tool invocations that occurred during this turn. |
| `timestamp` | `float` |  | Unix epoch timestamp when this turn was recorded. |
