# parrot.services.agent_service

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/services/agent_service.py)

AgentService — standalone asyncio runtime for autonomous AI agents.

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](ref:parrot.bots.abstract).

## Class `AgentService`

Standalone asyncio runtime for autonomous AI agents.

Composes:
- ``TaskQueue`` for priority-aware task management
- ``WorkerPool`` for bounded concurrent execution
- ``HeartbeatScheduler`` for periodic agent wake-ups
- ``RedisTaskListener`` for IPC with the web server
- ``DeliveryRouter`` for routing results to delivery channels

Agent resolution uses ``BotManager.get_bot()`` — the same mechanism
used by ``TelegramBotManager`` and ``AutonomousOrchestrator``.

Usage::

    from parrot.services import AgentService, AgentServiceConfig

    config = AgentServiceConfig(redis_url="redis://localhost:6379")
    service = AgentService(config, bot_manager)
    await service.start()
    # ... runs until stop() is called
    await service.stop()

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `AgentServiceConfig` |  |  |
| `bot_manager` | `BotManager` |  |  |

### Method `AgentService.start`

Initialize all components and begin processing.

`start() -> None`

### Method `AgentService.stop`

Graceful shutdown of all components.

`stop() -> None`

### Method `AgentService.submit_task`

Submit a task for execution.

`submit_task(task: AgentTask) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task` | `AgentTask` |  | The agent task to execute. |

Returns: `str` — The task ID (existing one if agent is already active).

### Method `AgentService.get_status`

Return service status for monitoring.

`get_status() -> dict`

Returns: `dict`

## Alias `AgentServiceConfig`

Re-exported from [`parrot.services.models.AgentServiceConfig`](ref:parrot.services.models).

## Alias `AgentTask`

Re-exported from [`parrot.services.models.AgentTask`](ref:parrot.services.models).

## Alias `BotManager`

Re-exported from [`parrot.manager.BotManager`](ref:parrot.manager).

## Alias `DeliveryChannel`

Re-exported from [`parrot.services.models.DeliveryChannel`](ref:parrot.services.models).

## Alias `DeliveryRouter`

Re-exported from [`parrot.services.delivery.DeliveryRouter`](ref:parrot.services.delivery).

## Alias `HeartbeatScheduler`

Re-exported from [`parrot.services.heartbeat.HeartbeatScheduler`](ref:parrot.services.heartbeat).

## Alias `RedisTaskListener`

Re-exported from [`parrot.services.redis_listener.RedisTaskListener`](ref:parrot.services.redis_listener).

## Alias `TaskQueue`

Re-exported from [`parrot.services.task_queue.TaskQueue`](ref:parrot.services.task_queue).

## Alias `TaskResult`

Re-exported from [`parrot.services.models.TaskResult`](ref:parrot.services.models).

## Alias `TaskStatus`

Re-exported from [`parrot.services.models.TaskStatus`](ref:parrot.services.models).

## Alias `WorkerPool`

Re-exported from [`parrot.services.worker_pool.WorkerPool`](ref:parrot.services.worker_pool).
