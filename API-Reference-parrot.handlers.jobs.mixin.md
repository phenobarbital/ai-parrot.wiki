# parrot.handlers.jobs.mixin

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/handlers/jobs/mixin.py)

JobManagerMixin: A mixin class to add asynchronous job execution capabilities to views.

This mixin provides:
- A decorator to enqueue functions to be executed by a job manager
- GET method override to check and retrieve job results by job_id

## Class `AsyncJobManagerMixin`

Async-native mixin for aiohttp views with job manager functionality.

Unlike the sync JobManagerMixin (designed for RQ), this version:
- Works natively with aiohttp's async request handlers
- Supports both your asyncio JobManager and RQ Queue
- Provides async get() method
- Handles aiohttp request objects

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `job_manager` | `Optional[Any]` |  |
| `job_id_param` | `str` |  |

### Method `AsyncJobManagerMixin.as_job`

Decorator to enqueue an async method for job execution.

`as_job(queue: str = 'default', timeout: Optional[int] = None, result_ttl: Optional[int] = 500, return_job_id: bool = True, async_execution: bool = True) -> Callable`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `queue` | `str` | `'default'` | Queue name for job execution |
| `timeout` | `Optional[int]` | `None` | Maximum execution time in seconds |
| `result_ttl` | `Optional[int]` | `500` | Time to live for job results |
| `return_job_id` | `bool` | `True` | If True, returns job_id immediately |
| `async_execution` | `bool` | `True` | If True, expects async function |

Returns: `Callable` — Decorated async function

### Method `AsyncJobManagerMixin.get`

Async GET method to handle job status requests.

If request contains job_id parameter, returns job status/result.
Otherwise, delegates to parent GET method or returns default response.

`get() -> web.Response`

Returns: `web.Response` — web.Response with job status or default response

### Method `AsyncJobManagerMixin.get_async_methods`

Get all methods decorated with @as_job.

`get_async_methods() -> Dict[str, Dict[str, Any]]`

Returns: `Dict[str, Dict[str, Any]]` — Dictionary mapping method names to configurations

## Alias `JobManager`

Re-exported from [`parrot.handlers.jobs.job.JobManager`](API-Reference-parrot.handlers.jobs.job).

## Class `JobManagerMixin`

Mixin class to add job manager functionality to any BaseView.

This mixin allows view methods to be executed asynchronously via a job manager,
and provides automatic handling of job status/result retrieval via GET requests.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `job_manager` | `Optional[Any]` | An instance of JobManager that handles async job execution |
| `job_id_param` | `str` | The query parameter name for job IDs (default: 'job_id') |

### Method `JobManagerMixin.as_job`

Decorator to enqueue a method to be executed by the job manager.

`as_job(queue: str = 'default', timeout: Optional[int] = None, result_ttl: Optional[int] = 500, return_job_id: bool = True) -> Callable`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `queue` | `str` | `'default'` | The queue name for job execution (default: 'default') |
| `timeout` | `Optional[int]` | `None` | Maximum execution time in seconds |
| `result_ttl` | `Optional[int]` | `500` | Time to live for job results in seconds |
| `return_job_id` | `bool` | `True` | If True, returns job_id; if False, returns job result |

Returns: `Callable` — Decorated function that enqueues the job and returns job_id

### Method `JobManagerMixin.get`

Override GET method to handle job_id parameter.

If request contains job_id parameter, retrieves and returns job status/result.
Otherwise, delegates to the original GET method of the view.

`get(request, *args, **kwargs)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` |  |  | The HTTP request object |
| `*args` |  | `()` | Additional positional arguments |
| `**kwargs` |  | `{}` | Additional keyword arguments |

### Method `JobManagerMixin.get_async_methods`

Get all methods decorated with @as_job in the class.

`get_async_methods() -> Dict[str, Dict[str, Any]]`

Returns: `Dict[str, Dict[str, Any]]` — Dictionary mapping method names to their job configurations
