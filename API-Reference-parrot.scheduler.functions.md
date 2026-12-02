# parrot.scheduler.functions

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/scheduler/functions/__init__.py)

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Class `BaseSchedulerCallback`

Base class for scheduler callbacks executed after successful jobs.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Optional[Dict[str, Any]]` | `None` |  |
| `logger` |  | `None` |  |

### Method `BaseSchedulerCallback.describe`

`describe() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `BaseSchedulerCallback.process_output`

Normalize an AIMessage-like response into text, markdown and data.

`process_output(result: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Any` |  |  |

Returns: `Dict[str, Any]`

### Method `BaseSchedulerCallback.run`

`run(result: Any, *, schedule_id: str, target_name: str, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Any` |  |  |
| `schedule_id` | `str` |  |  |
| `target_name` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `Dict[str, Any]`

## Attribute `CALLBACK_REGISTRY`

Type: `Dict[str, Type[BaseSchedulerCallback]]`

## Class `CreateFileCallback`

### Method `CreateFileCallback.run`

`run(result: Any, *, schedule_id: str, target_name: str, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Any` |  |  |
| `schedule_id` | `str` |  |  |
| `target_name` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `Dict[str, Any]`

## Alias `NotificationMixin`

Re-exported from [`parrot.notifications.NotificationMixin`](API-Reference-parrot.notifications).

## Class `SaveDataCallback`

### Method `SaveDataCallback.run`

`run(result: Any, *, schedule_id: str, target_name: str, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Any` |  |  |
| `schedule_id` | `str` |  |  |
| `target_name` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `Dict[str, Any]`

## Class `SendEmailReportCallback`

### Method `SendEmailReportCallback.run`

`run(result: Any, *, schedule_id: str, target_name: str, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Any` |  |  |
| `schedule_id` | `str` |  |  |
| `target_name` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `Dict[str, Any]`

## Class `SendNotifyReportCallback`

### Method `SendNotifyReportCallback.run`

`run(result: Any, *, schedule_id: str, target_name: str, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Any` |  |  |
| `schedule_id` | `str` |  |  |
| `target_name` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `Dict[str, Any]`

## Function `build_scheduler_callback`

`build_scheduler_callback(definition: Dict[str, Any], logger=None) -> BaseSchedulerCallback`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `Dict[str, Any]` |  |  |
| `logger` |  | `None` |  |

Returns: `BaseSchedulerCallback`

## Function `list_supported_callbacks`

`list_supported_callbacks() -> List[Dict[str, Any]]`

Returns: `List[Dict[str, Any]]`
