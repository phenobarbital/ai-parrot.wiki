# parrot.integrations.core.queued.messages

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/core/queued/messages.py)

Shared texts for queued commands and job controls.

## Attribute `JOB_COMMANDS`

Type: `tuple[tuple[str, str], ...]`

## Alias `JobNotice`

Re-exported from [`parrot.integrations.core.queued.models.JobNotice`](API-Reference-parrot.integrations.core.queued.models).

## Alias `JobView`

Re-exported from [`parrot.integrations.core.queued.models.JobView`](API-Reference-parrot.integrations.core.queued.models).

## Alias `SubmitOutcome`

Re-exported from [`parrot.integrations.core.queued.models.SubmitOutcome`](API-Reference-parrot.integrations.core.queued.models).

## Function `format_ack`

Render acceptance, duplicate, or rejection with its job context.

`format_ack(outcome: SubmitOutcome) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `outcome` | `SubmitOutcome` |  |  |

Returns: `str`

## Function `format_cancel`

Render cancellation outcomes without revealing foreign job IDs.

`format_cancel(result: str, job_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `str` |  |  |
| `job_id` | `str` |  |  |

Returns: `str`

## Function `format_job_list`

Render the requester's recent jobs in supplied order.

`format_job_list(views: Sequence[JobView]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `views` | `Sequence[JobView]` |  |  |

Returns: `str`

## Function `format_job_view`

Render status, progress, timing, and bounded result details.

`format_job_view(view: JobView) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `view` | `JobView` |  |  |

Returns: `str`

## Function `format_notice_header`

Render terminal state, elapsed time, label, and job ID.

`format_notice_header(notice: JobNotice) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `notice` | `JobNotice` |  |  |

Returns: `str`
