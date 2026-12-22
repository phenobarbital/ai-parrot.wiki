# parrot.scheduler.jobs

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/scheduler/jobs.py)

Picklable APScheduler entrypoints for the scheduler (FEAT-631).

APScheduler persists a job's callable as a textual ``module:function`` reference.
A bound method of :class:`AgentSchedulerManager` cannot be persisted (it pickles the
manager, which holds the scheduler), so every job points at one of the module-level
coroutines below. They carry only ``str`` kwargs and resolve the live manager from a
process-local registry at fire time.

## Attribute `SKIPPED`

Returned by a trampoline when a fire was intentionally skipped (row gone, disabled or
rescheduled). ``AgentSchedulerManager.job_success`` treats it as a no-op.

Type: `Final[object]`

## Alias `SchedulerManager`

Re-exported from [`parrot.scheduler.base.SchedulerManager`](API-Reference-parrot.scheduler.base).

## Function `get_manager`

Return the manager registered under ``name``.

`get_manager(name: str) -> 'SchedulerManager'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `'SchedulerManager'`

Raises:

- `LookupError` — no manager with that name is registered in this process.

## Attribute `logger`

## Function `register_manager`

Register ``manager`` under ``manager.registered_name``; the last registration wins.

`register_manager(manager: 'SchedulerManager') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `'SchedulerManager'` |  |  |

## Function `run_auto_schedule`

Entrypoint for decorator-registered ``auto_*`` jobs (delegates to ``_run_auto_task``).

`run_auto_schedule(manager_name: str, job_id: str, run_now: bool = False) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager_name` | `str` |  |  |
| `job_id` | `str` |  |  |
| `run_now` | `bool` | `False` |  |

Returns: `Any`

## Function `run_db_schedule`

Entrypoint for DB-backed schedules (delegates to ``_run_db_schedule``).

`run_db_schedule(manager_name: str, schedule_id: str, fingerprint: str) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager_name` | `str` |  |  |
| `schedule_id` | `str` |  |  |
| `fingerprint` | `str` |  |  |

Returns: `Any`

## Function `run_db_schedule_now`

Entrypoint for run-now one-shots; always releases the cross-worker run-now guard.

`run_db_schedule_now(manager_name: str, schedule_id: str) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager_name` | `str` |  |  |
| `schedule_id` | `str` |  |  |

Returns: `Any`

## Function `run_redis_job`

Entrypoint for ``backend='redis'`` jobs (data-only, versioned kwargs — FEAT-644 S8).

`run_redis_job(manager_name: str, schedule_id: str, definition_version: int, definition: Dict[str, Any]) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager_name` | `str` |  |  |
| `schedule_id` | `str` |  |  |
| `definition_version` | `int` |  |  |
| `definition` | `Dict[str, Any]` |  |  |

Returns: `Any`

## Function `run_redis_job_now`

Run-now one-shot for a redis job; always releases the run-now guard.

`run_redis_job_now(manager_name: str, schedule_id: str) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager_name` | `str` |  |  |
| `schedule_id` | `str` |  |  |

Returns: `Any`

## Function `unregister_manager`

Remove the registration for ``name``; a missing name is not an error.

`unregister_manager(name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
