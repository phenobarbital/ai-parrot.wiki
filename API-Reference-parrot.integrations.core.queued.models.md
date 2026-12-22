# parrot.integrations.core.queued.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/core/queued/models.py)

Platform-neutral queued command value contracts.

## Class `CommandUsageError`

Indicate that preparation rejected input without creating a job.

## Attribute `Deliver`

## Class `JobNotice`

Terminal job information delivered to the originating conversation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  |  |
| `command` | `str` |  |  |
| `label` | `str` |  |  |
| `status` | `Literal['completed', 'failed', 'cancelled', 'timed_out']` |  |  |
| `result` | `Any` | `None` |  |
| `error` | `Optional[str]` | `None` |  |
| `elapsed_s` | `float` | `0.0` |  |

## Class `JobView`

Requester-visible snapshot of a queued command job.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  |  |
| `command` | `str` |  |  |
| `label` | `str` |  |  |
| `status` | `Literal['queued', 'running', 'completed', 'failed', 'cancelled', 'expired']` |  |  |
| `progress` | `Optional[str]` | `None` |  |
| `created_at` | `datetime` |  |  |
| `started_at` | `Optional[datetime]` | `None` |  |
| `completed_at` | `Optional[datetime]` | `None` |  |
| `error` | `Optional[str]` | `None` |  |
| `summary` | `Optional[str]` | `None` |  |

## Attribute `ParseMode`

## Class `PreparedCommand`

Arguments and display metadata produced before job admission.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `args` | `tuple[Any, ...]` | `()` |  |
| `kwargs` | `dict[str, Any]` |  |  |
| `label` | `str` | `''` |  |
| `dedup_key` | `Optional[str]` | `None` |  |

## Class `QueuedCommand`

A discovered bound command and its optional preparation hook.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `QueuedCommandSpec` |  |  |
| `method_name` | `str` |  |  |
| `method` | `Callable[..., Any]` |  |  |
| `prepare` | `Optional[Callable[..., Any]]` | `None` |  |

## Class `QueuedCommandSpec`

Configuration attached to a queued command method.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  |  |
| `description` | `str` |  |  |
| `parse_mode` | `ParseMode` | `'raw'` |  |
| `aliases` | `tuple[str, ...]` | `()` |  |
| `prepare` | `Optional[str]` | `None` |  |
| `max_runtime` | `float` | `1800.0` |  |
| `max_queue_wait` | `float` | `1800.0` |  |
| `max_concurrent` | `int` | `2` |  |
| `concurrency_group` | `Optional[str]` | `None` |  |

## Class `Requester`

Platform-neutral identity and delivery location for a requester.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `platform` | `Literal['telegram', 'msteams', 'slack']` |  |  |
| `user_id` | `str` |  |  |
| `chat_id` | `str` |  |  |
| `thread_id` | `Optional[str]` | `None` |  |
| `message_id` | `Optional[str]` | `None` |  |
| `display_name` | `Optional[str]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `actor` | `str` | Return the platform-scoped identity used for job ownership. |

## Class `SubmitOutcome`

Immediate outcome of attempting to submit a queued command.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `Literal['accepted', 'duplicate', 'rejected']` |  |  |
| `job_id` | `Optional[str]` | `None` |  |
| `label` | `str` | `''` |  |
| `message` | `str` |  |  |
