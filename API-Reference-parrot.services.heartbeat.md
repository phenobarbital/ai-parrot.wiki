# parrot.services.heartbeat

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/services/heartbeat.py)

Heartbeat scheduler for periodic agent wake-ups.

APScheduler is an optional dependency — install with: pip install ai-parrot[scheduler]

## Alias `AgentTask`

Re-exported from [`parrot.services.models.AgentTask`](API-Reference-parrot.services.models).

## Alias `DeliveryConfig`

Re-exported from [`parrot.services.models.DeliveryConfig`](API-Reference-parrot.services.models).

## Alias `HeartbeatConfig`

Re-exported from [`parrot.services.models.HeartbeatConfig`](API-Reference-parrot.services.models).

## Class `HeartbeatScheduler`

Schedules periodic agent heartbeats via APScheduler.

On each trigger, creates an ``AgentTask`` and submits it via the
provided callback (typically ``AgentService.submit_task``).

Requires ``pip install ai-parrot[scheduler]``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task_callback` | `Callable[[AgentTask], Coroutine]` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `registered_count` | `int` | Number of registered heartbeats. |

### Method `HeartbeatScheduler.register`

Register a heartbeat for an agent.

`register(config: HeartbeatConfig) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `HeartbeatConfig` |  | Heartbeat configuration with cron or interval. |

Returns: `Optional[str]` — APScheduler job ID, or None if config is disabled.

### Method `HeartbeatScheduler.start`

Start the APScheduler.

`start() -> None`

### Method `HeartbeatScheduler.stop`

Stop the APScheduler.

`stop() -> None`

## Alias `TaskPriority`

Re-exported from [`parrot.services.models.TaskPriority`](API-Reference-parrot.services.models).

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).
