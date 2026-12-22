# parrot.scheduler.manager

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/scheduler/manager.py)

Agent scheduler layer for AI-Parrot (FEAT-644).

Target-agnostic scheduling lives in :mod:`parrot.scheduler.base`; this module keeps the agent-specific
pieces: the ``@schedule`` / report decorators, :class:`AgentResolver`, :class:`CrewResolver` and
:class:`AgentSchedulerManager`.

## Class `AgentSchedulerManager`

SchedulerManager plus agent/crew resolution, ``@schedule`` bot scanning and BotManager auto-wiring.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot_manager` | `Any` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `AgentSchedulerManager.register_bot_schedules`

Resolve report-decorator env timing, then ``register_object_schedules(bot, bot.name)``.

`register_bot_schedules(bot: Any) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot` | `Any` |  | Bot instance whose ``@schedule`` methods are scanned. |

Returns: `int` — Number of schedules registered.

### Method `AgentSchedulerManager.on_startup`

Base startup, then BotManager fallback (``app['bot_manager']``) and bot schedule registration.

`on_startup(app: web.Application, conn: Callable[..., Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |
| `conn` | `Callable[..., Any]` |  |  |

## Alias `ScheduleType`

Re-exported from [`parrot.scheduler.base.ScheduleType`](API-Reference-parrot.scheduler.base).

## Function `schedule`

Decorator to mark agent methods for scheduling.

`schedule(schedule_type: ScheduleType = ScheduleType.DAILY, *, success_callback: Optional[Callable] = None, send_result: Optional[Dict[str, Any]] = None, callbacks: Optional[List[Dict[str, Any]]] = None, **schedule_config)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schedule_type` | `ScheduleType` | `ScheduleType.DAILY` |  |
| `success_callback` | `Optional[Callable]` | `None` |  |
| `send_result` | `Optional[Dict[str, Any]]` | `None` |  |
| `callbacks` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `**schedule_config` |  | `{}` |  |

## Attribute `schedule_daily_report`

## Attribute `schedule_weekly_report`
