# parrot.flows.dev_loop.sdd_coder.jobs

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/jobs.py)

In-memory job registry for the sdd_coder MCP server (spec §3 M4; AC-12, AC-21).

## Alias `CoderJob`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.CoderJob`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Class `JobTable`

Registry of running/finished ``CoderJob`` snapshots for ONE server process.

### Method `JobTable.create`

Register + schedule immediately (asyncio.create_task); return the initial snapshot.

`execution_id` is mandatory and keyword-only (FEAT-559): the caller
(the execution pool) owns identity, this table only threads it
through -- it is never minted implicitly here -- so running-task
queries and journaled snapshots stay execution-scoped (spec AC-6,
AC-11).

`create(feature_id: str, task_ids: List[str], runner: Callable[[], Awaitable[List[TaskResult]]], *, execution_id: str) -> CoderJob`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feature_id` | `str` |  |  |
| `task_ids` | `List[str]` |  |  |
| `runner` | `Callable[[], Awaitable[List[TaskResult]]]` |  |  |
| `execution_id` | `str` |  |  |

Returns: `CoderJob`

### Method `JobTable.running_task_ids`

Task ids owned by jobs still in state 'running'.

`execution_id` scopes the query to one execution (FEAT-559): pass it
for the normal `task_already_running` check so two jobs with the same
task id in different executions never collide. Omit it (``None``,
the default) only for the explicit all-job, cross-execution
inspection used at shutdown / orphan detection.

`running_task_ids(execution_id: Optional[str] = None) -> set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `execution_id` | `Optional[str]` | `None` |  |

Returns: `set[str]`

### Method `JobTable.get`

Raises KeyError when unknown (toolkit maps it to job_not_found).

`get(job_id: str) -> CoderJob`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  |  |

Returns: `CoderJob`

### Method `JobTable.snapshot`

`snapshot(job_id: str) -> CoderJob`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  |  |

Returns: `CoderJob`

### Method `JobTable.wait`

Await completion up to timeout_s; ALWAYS returns a snapshot (state stays 'running' on timeout).

`wait(job_id: str, timeout_s: float) -> CoderJob`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  |  |
| `timeout_s` | `float` |  |  |

Returns: `CoderJob`

## Alias `TaskResult`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.TaskResult`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).
