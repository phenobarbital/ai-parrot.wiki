# parrot.handlers.jobs.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/handlers/jobs/models.py)

## Class `Job`

Represents an asynchronous execution job.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  |  |
| `obj_id` | `str` |  |  |
| `query` | `Union[str, Dict[str, str]]` |  |  |
| `status` | `JobStatus` | `JobStatus.PENDING` |  |
| `result` | `Optional[Any]` | `None` |  |
| `error` | `Optional[str]` | `None` |  |
| `created_at` | `datetime` | `(lambda: datetime.now(timezone.utc))()` |  |
| `started_at` | `Optional[datetime]` | `None` |  |
| `completed_at` | `Optional[datetime]` | `None` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |
| `execution_mode` | `Optional[str]` | `None` |  |
| `metadata` | `Dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  |  |
| `obj_id` | `str` |  |  |
| `query` | `Union[str, Dict[str, str]]` |  |  |
| `status` | `JobStatus` | `JobStatus.PENDING` |  |
| `result` | `Optional[Any]` | `None` |  |
| `error` | `Optional[str]` | `None` |  |
| `created_at` | `datetime` | `field(default_factory=lambda: datetime.now(timezone.utc))` |  |
| `started_at` | `Optional[datetime]` | `None` |  |
| `completed_at` | `Optional[datetime]` | `None` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |
| `execution_mode` | `Optional[str]` | `None` |  |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `str` | Job ID (RQ uses 'id', yours uses 'job_id'). |
| `elapsed_time` | `Optional[float]` | Calculate elapsed time in seconds. |
| `is_finished` | `bool` | Check if job completed successfully. |
| `is_failed` | `bool` | Check if job failed. |
| `is_started` | `bool` | Check if job has started. |
| `is_queued` | `bool` | Check if job is queued. |
| `exc_info` | `Optional[str]` | Exception info (RQ uses 'exc_info', yours uses 'error'). |
| `ended_at` | `Optional[datetime]` | When job ended (RQ uses 'ended_at', yours uses 'completed_at'). |
| `meta` | `Dict[str, Any]` | Job metadata (for progress tracking, etc.). |

### Method `Job.get_status`

Get job status as string.

RQ uses get_status() method, yours has status as attribute.

`get_status() -> str`

Returns: `str`

### Method `Job.to_dict`

Convert to dictionary.

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `Job.refresh`

Refresh job data (RQ jobs have this method).

For your in-memory JobManager, this is a no-op since
we're working with the same object reference.

`refresh()`

## Class `JobStatus`

Status of async job execution.
