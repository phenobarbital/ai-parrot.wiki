# parrot.eval.runner

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/eval/runner.py)

EvalRunner + EvalReport for the Generic Agent Evaluation Harness.

FEAT-217 — Module 9.

``EvalRunner`` orchestrates the full evaluation loop:
  - Runs ``k`` attempts per task.
  - For each attempt: acquire sandbox → reset → bind agent → rollout →
    snapshot → evaluate → release.
  - Aggregates ``pass^k`` (all-k-pass fraction) and ``pass@1`` (attempt-1
    mean) plus per-tag breakdowns and latency/cost percentiles.
  - Retains raw ``Trajectory`` per attempt (spec D5).
  - Emits eval lifecycle events via ``EventBus`` when configured.
  - Persists the report via ``EvalReportSink`` when configured.

## Alias `AbstractEvaluator`

Re-exported from [`parrot.eval.evaluators.base.AbstractEvaluator`](API-Reference-parrot.eval.evaluators.base).

## Alias `AgentFactory`

Re-exported from [`parrot.eval.sandbox.base.AgentFactory`](API-Reference-parrot.eval.sandbox.base).

## Alias `EvalDataset`

Re-exported from [`parrot.eval.models.EvalDataset`](API-Reference-parrot.eval.models).

## Class `EvalReport`

Aggregated results of one evaluation run.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | Unique identifier for this run (set by ``EvalRunner`` or the persistence sink). |
| `dataset_name` | `str` |  | Name of the evaluated ``EvalDataset``. |
| `config` | `EvalRunConfig` |  | ``EvalRunConfig`` used for the run. |
| `pass_k` | `float \| None` | `None` | ``pass^k`` — fraction of tasks where ALL k attempts passed. This is the headline reliability metric. |
| `pass_at_1` | `float \| None` | `None` | ``pass@1`` — mean of (attempt-1 passed) across all tasks. |
| `results` | `list[EvalResult]` |  | All ``EvalResult`` objects (one per (task, attempt) pair). |
| `per_tag` | `dict[str, float]` |  | Per-tag ``pass^k`` breakdown. |
| `p50_latency_ms` | `float \| None` | `None` | Median rollout latency across all attempts. |
| `p95_latency_ms` | `float \| None` | `None` | 95th-percentile rollout latency across all attempts. |
| `p50_setup_latency_ms` | `float \| None` | `None` | Median agent setup latency. |
| `p95_setup_latency_ms` | `float \| None` | `None` | 95th-percentile agent setup latency. |
| `p50_cost_usd` | `float \| None` | `None` | Median cost per attempt. |
| `p95_cost_usd` | `float \| None` | `None` | 95th-percentile cost per attempt. |
| `total_tasks` | `int` | `0` | Total number of tasks in the dataset. |
| `total_attempts` | `int` | `0` | Total number of (task, attempt) pairs executed. |
| `errors` | `dict[str, list[str]]` |  | Mapping of ``task_id`` → list of error messages. |

## Alias `EvalResult`

Re-exported from [`parrot.eval.models.EvalResult`](API-Reference-parrot.eval.models).

## Class `EvalRunConfig`

Configuration for a single evaluation run.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `k` | `int` | `1` | Number of attempts per task.  ``pass^k`` = all-k-pass fraction. Use ``k=1`` locally; ``k=4`` for CI release gates. |
| `max_concurrency` | `int` | `8` | Maximum concurrent (task, attempt) pairs. |
| `sandbox_pool_size` | `int` | `4` | Pool size for pooled sandboxes (e.g. Docker). Not used for ``InMemoryStateSandbox`` (always fresh per attempt). |
| `fail_fast` | `bool` | `False` | Stop the run on the first failed task. |
| `seed` | `int \| None` | `None` | Optional RNG seed for task ordering and user simulator. Best-effort; does not guarantee agent output determinism. |

## Class `EvalRunner`

Orchestrates an evaluation run across all tasks in a dataset.

Each (task, attempt) pair is executed under a ``asyncio.Semaphore``
with bound concurrency.  ``pass^k`` and ``pass@1`` are computed from
the aggregated results.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset` | `EvalDataset` |  | The ``EvalDataset`` to evaluate. |
| `agent_factory` | `AgentFactory` |  | Callable that receives a ``Sandbox`` and returns a bound ``AbstractBot`` instance (fresh per attempt). |
| `rollout` | `RolloutStrategy` |  | ``RolloutStrategy`` to drive the agent. |
| `evaluator` | `AbstractEvaluator` |  | ``AbstractEvaluator`` to score the trajectory. |
| `sandbox_provider` | `SandboxProvider` |  | ``SandboxProvider`` that acquires sandboxes. |
| `config` | `EvalRunConfig` |  | ``EvalRunConfig`` controlling concurrency and ``k``. |
| `event_bus` | `'EventBus \| None'` | `None` | Optional ``EventBus`` for lifecycle events (TASK-1426). |
| `event_registry` | `'EventRegistry \| None'` | `None` |  |
| `sink` | `Any \| None` | `None` | Optional ``EvalReportSink`` for persistence (TASK-1427). |

### Method `EvalRunner.run`

Execute the full evaluation run.

`run() -> EvalReport`

Returns: `EvalReport` — ``EvalReport`` with all results, aggregated metrics, and retained raw trajectories.

## Alias `EvalTask`

Re-exported from [`parrot.eval.models.EvalTask`](API-Reference-parrot.eval.models).

## Alias `EventRegistry`

Re-exported from [`parrot.core.events.lifecycle.EventRegistry`](API-Reference-parrot.core.events.lifecycle).

## Alias `RolloutStrategy`

Re-exported from [`parrot.eval.rollout.RolloutStrategy`](API-Reference-parrot.eval.rollout).

## Alias `Sandbox`

Re-exported from [`parrot.eval.sandbox.base.Sandbox`](API-Reference-parrot.eval.sandbox.base).

## Alias `SandboxProvider`

Re-exported from [`parrot.eval.sandbox.base.SandboxProvider`](API-Reference-parrot.eval.sandbox.base).

## Alias `SandboxSpec`

Re-exported from [`parrot.eval.sandbox.base.SandboxSpec`](API-Reference-parrot.eval.sandbox.base).

## Alias `Trajectory`

Re-exported from [`parrot.eval.models.Trajectory`](API-Reference-parrot.eval.models).

## Attribute `logger`
