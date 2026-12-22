# parrot.scheduler.accounting_jobs

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/scheduler/accounting_jobs.py)

Daily live validation of accounting models (FEAT-713 M9). The host registers it on its scheduler.

## Class `AccountingValidationJobs`

Scheduler target; the factory must return the SAME toolkit instance that serves queries.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `toolkit_factory` | `Callable[[], Any]` |  |  |

### Method `AccountingValidationJobs.validate_accounting_models`

Run live validation on the served toolkit and return the report as a dict.

Lazily imports ``parrot.semantic.accounting.live`` so the server imports
without ``ai-parrot-semantic`` installed.

`validate_accounting_models() -> dict`

Returns: `dict`

## Alias `ScheduleType`

Re-exported from [`parrot.scheduler.base.ScheduleType`](API-Reference-parrot.scheduler.base).

## Alias `SchedulerManager`

Re-exported from [`parrot.scheduler.base.SchedulerManager`](API-Reference-parrot.scheduler.base).

## Function `register_accounting_schedules`

Register the daily accounting validation job on *scheduler*.

`register_accounting_schedules(scheduler: SchedulerManager, toolkit_factory: Callable[[], Any]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scheduler` | `SchedulerManager` |  | The host's scheduler manager. |
| `toolkit_factory` | `Callable[[], Any]` |  | Returns the toolkit instance that serves queries. |

Returns: `int` — Number of jobs registered.

## Alias `schedule`

Re-exported from [`parrot.scheduler.manager.schedule`](API-Reference-parrot.scheduler.manager).
