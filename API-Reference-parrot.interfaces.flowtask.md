# parrot.interfaces.flowtask

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/interfaces/flowtask.py)

Flowtask Interface - Mixin for managing Flowtask DAG tasks.

Provides async methods for interacting with the Flowtask API:
- Execute tasks locally or remotely via REST API
- Launch long-running tasks on workers
- Submit ad-hoc tasks from JSON/YAML definitions
- Query task and job status
- List available programs and tasks

Flowtask (github.com/phenobarbital/flowtask) is a plugin-based,
component-driven task execution framework that runs DAG-based workflows
defined in JSON, YAML, or TOML files.

## Class `FlowtaskInterface`

Interface for managing Flowtask DAG tasks.

Mix this into a bot or service class to gain async helpers for:

- **run_task** / **run_task_remote** — execute a task locally or via API.
- **dispatch_task** — enqueue a task on a Flowtask worker.
- **submit_task_code** — send an ad-hoc JSON/YAML task definition.
- **get_job_status** — poll a running/queued job.
- **list_programs** / **list_tasks** — discover available programs & tasks.
- **cancel_job** — cancel a queued or running job.

All remote methods require the ``TASK_DOMAIN`` environment variable.

### Method `FlowtaskInterface.run_task_remote`

Execute a Flowtask task via the remote API.

`run_task_remote(request: Union[TaskExecutionRequest, Dict[str, Any]]) -> TaskResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `Union[TaskExecutionRequest, Dict[str, Any]]` |  | A ``TaskExecutionRequest`` or equivalent dict. |

Returns: `TaskResult` — ``TaskResult`` with execution outcome.

### Method `FlowtaskInterface.run_task_local`

Execute a Flowtask task locally using the flowtask library.

Requires the ``flowtask`` package to be installed.

`run_task_local(request: Union[TaskExecutionRequest, Dict[str, Any]]) -> TaskResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `Union[TaskExecutionRequest, Dict[str, Any]]` |  | A ``TaskExecutionRequest`` or equivalent dict. |

Returns: `TaskResult` — ``TaskResult`` with execution outcome.

### Method `FlowtaskInterface.dispatch_task`

Dispatch a task to a Flowtask worker for background execution.

The task is always enqueued (long_running) and returns a job ID
that can be polled with ``get_job_status``.

`dispatch_task(request: Union[WorkerTaskRequest, Dict[str, Any]]) -> TaskResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `Union[WorkerTaskRequest, Dict[str, Any]]` |  | A ``WorkerTaskRequest`` or equivalent dict. |

Returns: `TaskResult` — ``TaskResult`` with status=QUEUED and the assigned job_id.

### Method `FlowtaskInterface.submit_task_code`

Submit an ad-hoc task definition as a JSON or YAML string.

The task definition is sent to the Flowtask API for immediate
execution. This is useful for dynamically generated pipelines.

`submit_task_code(request: Union[TaskCodeRequest, Dict[str, Any]]) -> TaskResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `Union[TaskCodeRequest, Dict[str, Any]]` |  | A ``TaskCodeRequest`` or equivalent dict. |

Returns: `TaskResult` — ``TaskResult`` with execution outcome.

### Method `FlowtaskInterface.submit_task_code_local`

Execute an ad-hoc task definition locally via the flowtask library.

`submit_task_code_local(request: Union[TaskCodeRequest, Dict[str, Any]]) -> TaskResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `Union[TaskCodeRequest, Dict[str, Any]]` |  | A ``TaskCodeRequest`` or equivalent dict. |

Returns: `TaskResult` — ``TaskResult`` with execution outcome.

### Method `FlowtaskInterface.get_job_status`

Query the status of a queued/running Flowtask job.

`get_job_status(job_id: str) -> JobInfo`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  | The job identifier returned by dispatch_task. |

Returns: `JobInfo` — ``JobInfo`` with current status.

### Method `FlowtaskInterface.cancel_job`

Cancel a queued or running Flowtask job.

`cancel_job(job_id: str) -> TaskResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  | The job identifier to cancel. |

Returns: `TaskResult` — ``TaskResult`` indicating cancellation outcome.

### Method `FlowtaskInterface.list_programs`

List available Flowtask programs.

`list_programs() -> List[str]`

Returns: `List[str]` — List of program name strings.

### Method `FlowtaskInterface.list_tasks`

List tasks available under a given program.

`list_tasks(program: str) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `program` | `str` |  | Program name/slug. |

Returns: `List[Dict[str, Any]]` — List of task descriptors (dicts with at least 'name' key).

### Method `FlowtaskInterface.get_task_info`

Get detailed information about a specific task definition.

`get_task_info(program: str, task_name: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `program` | `str` |  | Program name/slug. |
| `task_name` | `str` |  | Task name. |

Returns: `Dict[str, Any]` — Task definition details as a dict.

## Class `JobInfo`

Lightweight info about a queued/running job.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  | Unique job identifier. |
| `program` | `str` | `''` | Program name. |
| `task_name` | `str` | `''` | Task name. |
| `status` | `TaskStatus` |  | Current job status. |
| `queued_at` | `Optional[datetime]` | `None` |  |
| `started_at` | `Optional[datetime]` | `None` |  |
| `finished_at` | `Optional[datetime]` | `None` |  |
| `worker` | `Optional[str]` | `None` | Assigned worker. |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

## Class `TaskCodeFormat`

Supported formats for ad-hoc task definitions.

## Class `TaskCodeRequest`

Request model for submitting an ad-hoc task from a JSON/YAML string.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `task_code` | `str` |  | The task definition as a JSON or YAML string. |
| `format` | `TaskCodeFormat` | `TaskCodeFormat.YAML` | Format of *task_code*. |
| `parameters` | `Optional[Dict[str, Any]]` | `None` | Optional runtime parameters merged into the payload. |

## Class `TaskExecutionRequest`

Request model for executing a Flowtask task.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `program` | `str` |  | Program name/slug that owns the task (e.g. 'nextstop'). |
| `task_name` | `str` |  | Name of the task to execute (e.g. 'employees_report'). |
| `long_running` | `bool` | `False` | When True the task is enqueued to a worker and the API returns immediately with a job ID (HTTP 202). |
| `parameters` | `Optional[Dict[str, Any]]` | `None` | Optional runtime parameters forwarded to the task. |
| `timeout` | `float` | `300.0` | HTTP timeout in seconds (applies when long_running=False). |

## Class `TaskResult`

Response model for a completed task execution.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `TaskStatus` |  | Final status of the task. |
| `program` | `str` | `''` | Program name. |
| `task_name` | `str` | `''` | Task name. |
| `task_id` | `Optional[str]` | `None` | Unique execution/job identifier. |
| `result` | `Optional[Any]` | `None` | Task output data (format varies by task). |
| `error` | `Optional[str]` | `None` | Error message if the task failed. |
| `stacktrace` | `Optional[str]` | `None` | Python traceback on failure. |
| `stats` | `Optional[Dict[str, Any]]` | `None` | Execution statistics (duration, row counts, etc.). |
| `metadata` | `Optional[Dict[str, Any]]` | `None` | Additional metadata returned by the API. |

## Class `TaskStatus`

Possible statuses of a Flowtask task/job.

## Class `WorkerTaskRequest`

Request model for dispatching a task to a Flowtask worker.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `program` | `str` |  | Program name/slug. |
| `task_name` | `str` |  | Name of the task to dispatch. |
| `worker` | `Optional[str]` | `None` | Target worker name/ID. None lets the scheduler pick. |
| `priority` | `int` | `5` | Job priority (1 = highest, 10 = lowest). |
| `parameters` | `Optional[Dict[str, Any]]` | `None` | Optional runtime parameters. |
| `schedule_at` | `Optional[datetime]` | `None` | Schedule the job for a future time (UTC). None = immediate. |
