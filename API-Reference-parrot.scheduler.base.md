# parrot.scheduler.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/scheduler/base.py)

Target-agnostic scheduler base (FEAT-644): resolver contract and registry.

## Class `NotEditableError`

A code-declared or external job cannot be mutated.

## Class `RegistryResolver`

``service`` kind: objects registered via ``register_target``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `TargetRegistry` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `str` |  |

### Method `RegistryResolver.resolve`

Return the registered object or ``None`` without raising.

`resolve(name: str, *, target_id: str | None = None) -> Any | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `target_id` | `str \| None` | `None` |  |

Returns: `Any | None`

### Method `RegistryResolver.derive_target_id`

Return no ID because services carry none.

`derive_target_id(target: Any) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `Any` |  |  |

Returns: `str | None`

### Method `RegistryResolver.build_call`

Validate the service method and build its arguments.

`build_call(target: Any, definition: JobDefinition, fire: FireContext) -> tuple[list[Any], dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `Any` |  |  |
| `definition` | `JobDefinition` |  |  |
| `fire` | `FireContext` |  |  |

Returns: `tuple[list[Any], dict[str, Any]]`

## Class `ScheduleType`

Schedule execution types.

## Class `SchedulerManager`

Target-agnostic scheduler: APScheduler + Postgres/Redis/code backends (FEAT-644).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `app` | `web.Application \| None` |  |
| `db` | `AsyncDB \| None` |  |
| `registered_name` | `str` |  |
| `redis_available` | `bool` | Return whether the Redis jobstore is attached. |

### Method `SchedulerManager.register_resolver`

Install or replace the resolver for ``resolver.kind``.

`register_resolver(resolver: TargetResolver) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resolver` | `TargetResolver` |  |  |

### Method `SchedulerManager.register_target`

Explicitly register a target consulted first by every resolver.

`register_target(name: str, obj: Any, *, kind: str = 'service', methods: Sequence[str] | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `obj` | `Any` |  |  |
| `kind` | `str` | `'service'` |  |
| `methods` | `Sequence[str] \| None` | `None` |  |

### Method `SchedulerManager.add_schedule`

Validate, persist or store, and schedule a target invocation.

`add_schedule(target_kind: str, target_name: str, schedule_type: str, schedule_config: dict[str, Any], *, backend: str = 'db', target_id: str | None = None, tenant: str | None = None, prompt: str | None = None, method_name: str | None = None, created_by: int | None = None, created_email: str | None = None, metadata: dict[str, Any] | None = None, send_result: dict[str, Any] | None = None, success_callback: Callable[..., Any] | None = None, callbacks: list[dict[str, Any]] | None = None, misfire_grace_time: int | None = None) -> JobDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target_kind` | `str` |  |  |
| `target_name` | `str` |  |  |
| `schedule_type` | `str` |  |  |
| `schedule_config` | `dict[str, Any]` |  |  |
| `backend` | `str` | `'db'` |  |
| `target_id` | `str \| None` | `None` |  |
| `tenant` | `str \| None` | `None` |  |
| `prompt` | `str \| None` | `None` |  |
| `method_name` | `str \| None` | `None` |  |
| `created_by` | `int \| None` | `None` |  |
| `created_email` | `str \| None` | `None` |  |
| `metadata` | `dict[str, Any] \| None` | `None` |  |
| `send_result` | `dict[str, Any] \| None` | `None` |  |
| `success_callback` | `Callable[..., Any] \| None` | `None` |  |
| `callbacks` | `list[dict[str, Any]] \| None` | `None` |  |
| `misfire_grace_time` | `int \| None` | `None` |  |

Returns: `JobDefinition`

Raises:

- `SchedulerConfigError` — If scheduler configuration is invalid.
- `ValueError` — If the target kind or target is unknown.

### Method `SchedulerManager.get_schedule`

Return a definition for editable or code schedules.

`get_schedule(schedule_id: str) -> JobDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schedule_id` | `str` |  |  |

Returns: `JobDefinition`

### Method `SchedulerManager.list_schedules`

Return database, Redis, and code schedule definitions.

`list_schedules() -> list[JobDefinition]`

Returns: `list[JobDefinition]`

### Method `SchedulerManager.list_jobs`

Return every scheduler job and database rows that have drifted.

`list_jobs() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

### Method `SchedulerManager.update_schedule`

Update an editable schedule and rebuild its APScheduler trigger.

`update_schedule(schedule_id: str, updates: dict[str, Any]) -> JobDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schedule_id` | `str` |  |  |
| `updates` | `dict[str, Any]` |  |  |

Returns: `JobDefinition`

### Method `SchedulerManager.pause_schedule`

Pause an owned schedule while preserving its definition.

`pause_schedule(schedule_id: str) -> JobDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schedule_id` | `str` |  |  |

Returns: `JobDefinition`

### Method `SchedulerManager.delete_schedule`

Delete a database or Redis schedule and its scheduler state.

`delete_schedule(schedule_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schedule_id` | `str` |  |  |

### Method `SchedulerManager.remove_schedule`

Backward-compatible alias of :meth:`delete_schedule`.

`remove_schedule(schedule_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schedule_id` | `str` |  |  |

### Method `SchedulerManager.load_schedules_from_db`

Load enabled database schedules into the default APScheduler jobstore.

`load_schedules_from_db() -> None`

### Method `SchedulerManager.register_object_schedules`

Register ``@schedule`` methods from an object as in-memory code jobs.

`register_object_schedules(obj: Any, name: str, *, coordinated: bool = True) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `obj` | `Any` |  | The object containing @schedule-decorated methods. |
| `name` | `str` |  | The target name for the registered jobs. |
| `coordinated` | `bool` | `True` | If True (default), jobs use the coordinated executor and require claim.         If False, jobs use the local executor and bypass coordination. |

Returns: `int` — The number of jobs registered.

### Method `SchedulerManager.unregister_object_schedules`

Remove this target's code jobs and records, returning the removed count.

Only jobs and records owned by the given target_name are removed.
Missing jobs or a stopped scheduler are tolerated.

`unregister_object_schedules(name: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The target name whose jobs should be removed. |

Returns: `int` — The number of jobs and records removed.

### Method `SchedulerManager.define_listeners`

Register scheduler lifecycle, status, and success listeners.

`define_listeners() -> None`

### Method `SchedulerManager.scheduler_status`

Log scheduler startup.

`scheduler_status(event: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `Any` |  |  |

### Method `SchedulerManager.scheduler_shutdown`

Log scheduler shutdown.

`scheduler_shutdown(event: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `Any` |  |  |

### Method `SchedulerManager.job_added`

Log a newly registered APScheduler job.

`job_added(event: JobExecutionEvent, *args: Any, **kwargs: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `JobExecutionEvent` |  |  |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `SchedulerManager.job_status`

Log failed, missed, or capacity-limited executions.

`job_status(event: JobExecutionEvent) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `JobExecutionEvent` |  |  |

### Method `SchedulerManager.job_success`

Schedule successful fire finalization and ignore intentional skips.

`job_success(event: JobExecutionEvent) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `JobExecutionEvent` |  |  |

Returns: `bool`

### Method `SchedulerManager.run_schedule_now`

Schedule one immediate fire for a database, Redis, or code job.

`run_schedule_now(schedule_id: str) -> JobDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schedule_id` | `str` |  |  |

Returns: `JobDefinition`

### Method `SchedulerManager.get_last_result`

Return backend-neutral run state for an owned schedule.

`get_last_result(schedule_id: str) -> RunState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schedule_id` | `str` |  |  |

Returns: `RunState`

### Method `SchedulerManager.start_headless`

Boot the scheduler without aiohttp in the required resource order.

`start_headless(*, dsn: Optional[str] = None, use_redis: bool = False, register_listeners: bool = True, coordination: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `Optional[str]` | `None` |  |
| `use_redis` | `bool` | `False` |  |
| `register_listeners` | `bool` | `True` |  |
| `coordination` | `Optional[str]` | `None` |  |

### Method `SchedulerManager.stop_headless`

Stop owned scheduler resources and remove the jobs registry entry.

`stop_headless(*, wait: bool = True) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wait` | `bool` | `True` |  |

### Method `SchedulerManager.setup`

Configure the scheduler pool and the five scheduler HTTP routes.

`setup(app: web.Application) -> web.Application`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |

Returns: `web.Application`

### Method `SchedulerManager.on_startup`

Set the application pool and start the base scheduler without bot scanning.

``SCHEDULER_REDIS`` (default ``True``) governs the Redis attachment: the ``redis`` jobstore, the
``RedisRunState`` client and the ``RedisFireCoordinator``. Multi-worker deployments must leave it on —
coordination is what keeps workers from double-firing. A single-worker or dev install that only uses
``backend="db"`` schedules can set it false and run without Redis at all (ledger 152e8ab53c60).

`on_startup(app: web.Application, conn: Callable[..., Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |
| `conn` | `Callable[..., Any]` |  |  |

### Method `SchedulerManager.on_shutdown`

Stop scheduler resources while leaving application-owned pools intact.

`on_shutdown(app: web.Application, conn: Callable[..., Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |
| `conn` | `Callable[..., Any]` |  |  |

### Method `SchedulerManager.restart_scheduler`

Safely restart APScheduler after refreshing database schedules.

`restart_scheduler() -> None`

### Method `SchedulerManager.restart_handler`

Restart the scheduler from its HTTP endpoint.

`restart_handler(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`

## Class `SchedulerRunNowConflictError`

A run-now execution is already active for the schedule.

## Class `SchedulerUnavailableError`

Coordination backend or jobstore is unavailable.

## Class `TargetMissingError`

The target is unavailable in this process.

## Class `TargetRegistry`

Manager-scoped explicit registrations, keyed by ``(kind, name)``.

### Method `TargetRegistry.register`

Register ``obj`` with an optional public-method allowlist.

`register(name: str, obj: Any, *, kind: str = 'service', methods: Sequence[str] | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `obj` | `Any` |  |  |
| `kind` | `str` | `'service'` |  |
| `methods` | `Sequence[str] \| None` | `None` |  |

### Method `TargetRegistry.unregister`

Remove a target and its allowlist if registered.

`unregister(name: str, *, kind: str = 'service') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `kind` | `str` | `'service'` |  |

### Method `TargetRegistry.get`

Return a registered target, or ``None`` when absent.

`get(name: str, *, kind: str = 'service') -> Any | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `kind` | `str` | `'service'` |  |

Returns: `Any | None`

### Method `TargetRegistry.allowed_methods`

Return the target method allowlist, if one was registered.

`allowed_methods(name: str, *, kind: str = 'service') -> frozenset[str] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `kind` | `str` | `'service'` |  |

Returns: `frozenset[str] | None`

## Class `TargetResolver`

Strategy resolving a ``target_kind`` to a live object.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `str` |  |

### Method `TargetResolver.resolve`

`resolve(name: str, *, target_id: str | None = None) -> Any | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `target_id` | `str \| None` | `None` |  |

Returns: `Any | None`

### Method `TargetResolver.derive_target_id`

`derive_target_id(target: Any) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `Any` |  |  |

Returns: `str | None`

### Method `TargetResolver.build_call`

`build_call(target: Any, definition: JobDefinition, fire: FireContext) -> tuple[list[Any], dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `Any` |  |  |
| `definition` | `JobDefinition` |  |  |
| `fire` | `FireContext` |  |  |

Returns: `tuple[list[Any], dict[str, Any]]`

## Function `apply_prompt_signature`

Inject ``prompt`` into a call according to its signature.

`apply_prompt_signature(method: Any, call_args: list[Any], call_kwargs: dict[str, Any], prompt: Any) -> tuple[list[Any], dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `Any` |  |  |
| `call_args` | `list[Any]` |  |  |
| `call_kwargs` | `dict[str, Any]` |  |  |
| `prompt` | `Any` |  |  |

Returns: `tuple[list[Any], dict[str, Any]]`

## Function `inject_fire_context`

Add fire context when the target signature accepts it.

`inject_fire_context(method: Any, call_kwargs: dict[str, Any], fire: FireContext) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `Any` |  |  |
| `call_kwargs` | `dict[str, Any]` |  |  |
| `fire` | `FireContext` |  |  |

Returns: `dict[str, Any]`

## Alias `utcnow`

Re-exported from [`parrot.scheduler.models.utcnow`](API-Reference-parrot.scheduler.models).
