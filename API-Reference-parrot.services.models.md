# parrot.services.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/services/models.py)

Pydantic models and configuration for AgentService.

## Class `AgentServiceConfig`

Top-level configuration for AgentService.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_url` | `str` | `'redis://localhost:6379'` |  |
| `redis_db` | `int` | `0` |  |
| `max_workers` | `int` | `10` |  |
| `recover_tasks_on_start` | `bool` | `True` |  |
| `cleanup_bots_on_stop` | `bool` | `False` |  |
| `task_stream` | `str` | `'parrot:agent_tasks'` |  |
| `result_stream` | `str` | `'parrot:agent_results'` |  |
| `consumer_group` | `str` | `'agent_service'` |  |
| `consumer_name` | `Optional[str]` | `None` |  |
| `heartbeats` | `List[HeartbeatConfig]` |  |  |
| `task_timeout_seconds` | `int` | `300` |  |
| `shutdown_timeout_seconds` | `int` | `30` |  |
| `log_level` | `str` | `'INFO'` |  |

## Class `AgentTask`

A task to be executed by an agent.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  |  |
| `agent_name` | `str` |  |  |
| `prompt` | `str` |  |  |
| `priority` | `int` | `TaskPriority.NORMAL` |  |
| `status` | `TaskStatus` | `TaskStatus.PENDING` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |
| `method_name` | `Optional[str]` | `None` |  |
| `delivery` | `DeliveryConfig` |  |  |
| `metadata` | `Dict[str, Any]` |  |  |
| `created_at` | `datetime` |  |  |
| `scheduled_at` | `Optional[datetime]` | `None` |  |
| `crew_name` | `Optional[str]` | `None` |  |
| `execution_mode` | `Optional[str]` | `None` |  |

### Class `AgentTask.Config`

## Class `DeliveryChannel`

Supported delivery channels for task results.

## Class `DeliveryConfig`

Channel-specific delivery parameters.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `DeliveryChannel` | `DeliveryChannel.LOG` |  |
| `webhook_url` | `Optional[str]` | `None` |  |
| `telegram_bot_token` | `Optional[str]` | `None` |  |
| `telegram_chat_id` | `Optional[int]` | `None` |  |
| `teams_webhook_url` | `Optional[str]` | `None` |  |
| `email_recipients` | `Optional[List[str]]` | `None` |  |
| `email_subject` | `Optional[str]` | `None` |  |
| `response_stream` | `Optional[str]` | `None` |  |
| `extra` | `Dict[str, Any]` |  |  |

## Class `HeartbeatConfig`

Configuration for periodic agent heartbeats.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |
| `cron_expression` | `Optional[str]` | `None` |  |
| `interval_seconds` | `Optional[int]` | `None` |  |
| `prompt_template` | `str` | `'Perform your scheduled check.'` |  |
| `delivery` | `DeliveryConfig` |  |  |
| `enabled` | `bool` | `True` |  |
| `metadata` | `Dict[str, Any]` |  |  |

## Class `TaskPriority`

Task priority levels (lower = higher priority).

## Class `TaskResult`

Result of an agent task execution.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  |  |
| `agent_name` | `str` |  |  |
| `success` | `bool` |  |  |
| `output` | `Optional[str]` | `None` |  |
| `error` | `Optional[str]` | `None` |  |
| `execution_time_ms` | `float` | `0.0` |  |
| `metadata` | `Dict[str, Any]` |  |  |
| `completed_at` | `datetime` |  |  |

## Class `TaskStatus`

Task lifecycle states.
