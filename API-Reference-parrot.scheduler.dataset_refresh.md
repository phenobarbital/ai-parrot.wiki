# parrot.scheduler.dataset_refresh

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/scheduler/dataset_refresh.py)

Application lifecycle adapter for process-local dataset refresh polling.

## Alias `CatalogSnapshotCache`

Re-exported from [`parrot.tools.dataset_manager.catalog_snapshots.CatalogSnapshotCache`](API-Reference-parrot.tools.dataset_manager.catalog_snapshots).

## Class `DatasetRefreshScheduler`

Borrow an existing scheduler and service; own only one polling job.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `DatasetRefreshService \| CatalogSnapshotCache` |  | The dataset refresh service or catalog snapshot cache to poll. |
| `scheduler` | `SchedulerManager` |  | The scheduler manager that runs the polling job. |
| `name` | `str` |  | Application-unique name; the job id is ``auto_{name}_refresh_due``. |

### Method `DatasetRefreshScheduler.install`

Attach ordered lifecycle hooks; call it after ``scheduler.setup(app)``.

Startup is appended after the scheduler's own handler (so the scheduler runs first) and
shutdown is inserted at the front (so polling and claims stop before the scheduler does).
``app.cleanup_ctx`` is never used: aiohttp enters it before every startup handler, when the
scheduler is not running yet.

`install(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp application the scheduler was set up on. |

Raises:

- `RuntimeError` — If the scheduler was not set up on ``app``, or this adapter is already
installed on a different application.

### Method `DatasetRefreshScheduler.start`

Register one stable process-local polling job on a running scheduler.

Idempotent after a successful start. Also usable by a headless host.

`start() -> None`

Raises:

- `RuntimeError` — If the scheduler is not running, the job id is already taken, or the
registration count is not exactly one (the owned partial registration is removed).

### Method `DatasetRefreshScheduler.refresh_due`

Dispatch due bindings or cache refreshes without awaiting their source fetches.

`refresh_due() -> None`

### Method `DatasetRefreshScheduler.stop`

Remove the owned polling job and drain the service, leaving borrowed resources open.

Idempotent; tolerates a scheduler that already stopped. The service is closed even when
the job was never registered or its removal failed.

`stop() -> None`

## Alias `DatasetRefreshService`

Re-exported from [`parrot.tools.dataset_manager.refresh.DatasetRefreshService`](API-Reference-parrot.tools.dataset_manager.refresh).

## Alias `ScheduleType`

Re-exported from [`parrot.scheduler.base.ScheduleType`](API-Reference-parrot.scheduler.base).

## Alias `SchedulerManager`

Re-exported from [`parrot.scheduler.base.SchedulerManager`](API-Reference-parrot.scheduler.base).

## Alias `schedule`

Re-exported from [`parrot.scheduler.manager.schedule`](API-Reference-parrot.scheduler.manager).
