# parrot.autonomous.scheduler

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/autonomous/scheduler.py)

## Class `AgentTriggerConfig`

Configuración de trigger para un agente autónomo.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `TriggerMode` |  |  |
| `config` | `Dict[str, Any]` | `dict()` |  |
| `schedule_type` | `Optional[str]` | `None` |  |
| `schedule_params` | `Dict[str, Any]` | `dict()` |  |
| `event_patterns` | `list[str]` | `list()` |  |
| `webhook_path` | `Optional[str]` | `None` |  |
| `webhook_secret` | `Optional[str]` | `None` |  |
| `depends_on_agents` | `list[str]` | `list()` |  |
| `condition` | `Optional[Callable]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `TriggerMode` |  |  |
| `config` | `Dict[str, Any]` | `field(default_factory=dict)` |  |
| `schedule_type` | `Optional[str]` | `None` |  |
| `schedule_params` | `Dict[str, Any]` | `field(default_factory=dict)` |  |
| `event_patterns` | `list[str]` | `field(default_factory=list)` |  |
| `webhook_path` | `Optional[str]` | `None` |  |
| `webhook_secret` | `Optional[str]` | `None` |  |
| `depends_on_agents` | `list[str]` | `field(default_factory=list)` |  |
| `condition` | `Optional[Callable]` | `None` |  |

## Class `AutonomousJob`

Representa un job autónomo en cualquier modo.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  |  |
| `agent_name` | `str` |  |  |
| `crew_name` | `Optional[str]` | `None` |  |
| `trigger_config` | `AgentTriggerConfig` | `None` |  |
| `prompt_template` | `Optional[str]` | `None` |  |
| `context_builder` | `Optional[Callable]` | `None` |  |
| `success_callback` | `Optional[Callable]` | `None` |  |
| `error_callback` | `Optional[Callable]` | `None` |  |
| `metadata` | `Dict[str, Any]` | `dict()` |  |
| `created_at` | `datetime` | `datetime.now()` |  |
| `last_run` | `Optional[datetime]` | `None` |  |
| `run_count` | `int` | `0` |  |
| `last_result` | `Optional[Any]` | `None` |  |
| `last_error` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  |  |
| `agent_name` | `str` |  |  |
| `crew_name` | `Optional[str]` | `None` |  |
| `trigger_config` | `AgentTriggerConfig` | `None` |  |
| `prompt_template` | `Optional[str]` | `None` |  |
| `context_builder` | `Optional[Callable]` | `None` |  |
| `success_callback` | `Optional[Callable]` | `None` |  |
| `error_callback` | `Optional[Callable]` | `None` |  |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` |  |
| `created_at` | `datetime` | `field(default_factory=datetime.now)` |  |
| `last_run` | `Optional[datetime]` | `None` |  |
| `run_count` | `int` | `0` |  |
| `last_result` | `Optional[Any]` | `None` |  |
| `last_error` | `Optional[str]` | `None` |  |

## Class `TriggerMode`

Cómo se dispara la ejecución de un agente.
