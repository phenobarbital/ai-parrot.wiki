# parrot.integrations.core.queued.context

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/core/queued/context.py)

Context-local access to a running command job.

## Class `CommandJobContext`

The current command's job identity and progress owner.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `job_id` | `str` |  |  |
| `command` | `str` |  |  |
| `requester` | `Requester` |  |  |
| `service` | `Any` |  |  |

## Attribute `LOGGER`

## Alias `Requester`

Re-exported from [`parrot.integrations.core.queued.models.Requester`](API-Reference-parrot.integrations.core.queued.models).

## Attribute `current_command_job`

Type: `ContextVar[Optional[CommandJobContext]]`

## Function `current_job_id`

Return the running job ID, or ``None`` outside queued execution.

`current_job_id() -> Optional[str]`

Returns: `Optional[str]`

## Function `report_command_progress`

Record progress for the current queued command without raising.

`report_command_progress(message: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  |  |
