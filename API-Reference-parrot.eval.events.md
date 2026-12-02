# parrot.eval.events

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/eval/events.py)

Eval lifecycle events for the Generic Agent Evaluation Harness.

FEAT-217 — Module 11.

These events extend the FEAT-176 ``LifecycleEvent`` taxonomy with a new
orchestration-layer scope.  They are read-only (observers cannot abort a
run) and follow the model-B error-isolation guarantee of ``EventRegistry``
(subscribers that raise do NOT propagate exceptions into the runner).

Events are emitted via ``EventRegistry.emit()``; dual-emit to ``EventBus``
is per-subscriber opt-in (``forward_to_bus=True`` in ``subscribe()``).

One eval run = one distributed trace.  ``TraceContext.new_root()`` is
created at run start; ``TraceContext.child()`` is used per rollout attempt.

## Class `EvalRolloutCompleted`

Emitted after a (task, attempt) rollout completes successfully.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` | `''` |  |
| `task_id` | `str` | `''` |  |
| `attempt` | `int` | `1` |  |
| `passed` | `bool` | `False` |  |
| `latency_ms` | `float` | `0.0` |  |
| `setup_latency_ms` | `float` | `0.0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` | `''` | The parent run identifier. |
| `task_id` | `str` | `''` | The evaluated task. |
| `attempt` | `int` | `1` | Attempt index (1-based). |
| `passed` | `bool` | `False` | Whether the evaluator marked this attempt as passed. |
| `latency_ms` | `float` | `0.0` | Rollout wall-clock time in milliseconds. |
| `setup_latency_ms` | `float` | `0.0` | Agent setup time in milliseconds. |

## Class `EvalRolloutFailed`

Emitted when a (task, attempt) rollout raises an exception.

The run continues (model-B isolation); the failed attempt is recorded
as a failed ``EvalResult``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` | `''` |  |
| `task_id` | `str` | `''` |  |
| `attempt` | `int` | `1` |  |
| `error` | `str` | `''` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` | `''` | The parent run identifier. |
| `task_id` | `str` | `''` | The task that failed. |
| `attempt` | `int` | `1` | Attempt index (1-based). |
| `error` | `str` | `''` | String representation of the exception. |

## Class `EvalRolloutStarted`

Emitted just before a (task, attempt) rollout begins.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` | `''` |  |
| `task_id` | `str` | `''` |  |
| `attempt` | `int` | `1` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` | `''` | The parent run identifier. |
| `task_id` | `str` | `''` | The task being evaluated. |
| `attempt` | `int` | `1` | Attempt index (1-based). |

## Class `EvalRunCompleted`

Emitted when ``EvalRunner.run()`` finishes (whether or not all tasks
passed).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` | `''` |  |
| `dataset_name` | `str` | `''` |  |
| `pass_k` | `float \| None` | `None` |  |
| `pass_at_1` | `float \| None` | `None` |  |
| `total_tasks` | `int` | `0` |  |
| `total_attempts` | `int` | `0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` | `''` | Unique identifier for the evaluation run. |
| `dataset_name` | `str` | `''` | Name of the evaluated dataset. |
| `pass_k` | `float \| None` | `None` | ``pass^k`` headline metric (fraction of tasks where all k attempts passed).  ``None`` if no tasks were evaluated. |
| `pass_at_1` | `float \| None` | `None` | Mean of attempt-1 pass flags.  ``None`` if no results. |
| `total_tasks` | `int` | `0` | Total number of tasks. |
| `total_attempts` | `int` | `0` | Total number of (task, attempt) pairs executed. |

## Class `EvalRunStarted`

Emitted when ``EvalRunner.run()`` begins.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` | `''` |  |
| `dataset_name` | `str` | `''` |  |
| `k` | `int` | `1` |  |
| `total_tasks` | `int` | `0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` | `''` | Unique identifier for the evaluation run. |
| `dataset_name` | `str` | `''` | Name of the dataset being evaluated. |
| `k` | `int` | `1` | Number of attempts configured per task. |
| `total_tasks` | `int` | `0` | Number of tasks in the dataset. |

## Alias `LifecycleEvent`

Re-exported from [`parrot.core.events.lifecycle.LifecycleEvent`](API-Reference-parrot.core.events.lifecycle).
