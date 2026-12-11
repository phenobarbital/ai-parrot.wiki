# parrot_tools.interfaces.workday.handlers.worker_job_changes

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/worker_job_changes.py)

Worker job-changes handler (FEAT-706): as-of snapshots diffed per job event.

## Alias `COMPENSATION_EVENT_TYPES`

Re-exported from [`parrot_tools.interfaces.workday.models.worker_event.COMPENSATION_EVENT_TYPES`](API-Reference-parrot_tools.interfaces.workday.models.worker_event).

## Alias `FieldChange`

Re-exported from [`parrot_tools.interfaces.workday.models.worker_event.FieldChange`](API-Reference-parrot_tools.interfaces.workday.models.worker_event).

## Alias `INVALID_ID_FAULT`

Re-exported from [`parrot_tools.interfaces.workday.handlers.worker_event_history.INVALID_ID_FAULT`](API-Reference-parrot_tools.interfaces.workday.handlers.worker_event_history).

## Alias `JOB_CHANGE_EVENT_TYPES`

Re-exported from [`parrot_tools.interfaces.workday.models.worker_event.JOB_CHANGE_EVENT_TYPES`](API-Reference-parrot_tools.interfaces.workday.models.worker_event).

## Alias `JobChange`

Re-exported from [`parrot_tools.interfaces.workday.models.worker_event.JobChange`](API-Reference-parrot_tools.interfaces.workday.models.worker_event).

## Alias `JobSnapshot`

Re-exported from [`parrot_tools.interfaces.workday.models.worker_event.JobSnapshot`](API-Reference-parrot_tools.interfaces.workday.models.worker_event).

## Attribute `SNAPSHOT_RESPONSE_GROUP`

Type: `dict[str, bool]`

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).

## Alias `WorkerEvent`

Re-exported from [`parrot_tools.interfaces.workday.models.worker_event.WorkerEvent`](API-Reference-parrot_tools.interfaces.workday.models.worker_event).

## Class `WorkerJobChangesType`

Handle ``get_worker_job_changes`` through event history and as-of snapshots.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `snapshot_concurrency` | `int` |  |

### Method `WorkerJobChangesType.execute`

Return one change row per effective date in ascending order.

`execute(worker_id: str, worker_id_type: str | None = None, effective_from: date | str | None = None, effective_through: date | str | None = None, event_types: tuple[str, ...] | None = None, include_unchanged: bool = False, include_compensation: bool = False, **kwargs: Any) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_id` | `str` |  |  |
| `worker_id_type` | `str \| None` | `None` |  |
| `effective_from` | `date \| str \| None` | `None` |  |
| `effective_through` | `date \| str \| None` | `None` |  |
| `event_types` | `tuple[str, ...] \| None` | `None` |  |
| `include_unchanged` | `bool` | `False` |  |
| `include_compensation` | `bool` | `False` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `pd.DataFrame`

## Alias `build_event_date_range`

Re-exported from [`parrot_tools.interfaces.workday.handlers.worker_event_history.build_event_date_range`](API-Reference-parrot_tools.interfaces.workday.handlers.worker_event_history).

## Alias `build_event_history_worker_reference`

Re-exported from [`parrot_tools.interfaces.workday.handlers.worker_event_history.build_event_history_worker_reference`](API-Reference-parrot_tools.interfaces.workday.handlers.worker_event_history).

## Function `diff_snapshots`

Return changed snapshot fields, excluding metadata fields.

`diff_snapshots(before: JobSnapshot | None, after: JobSnapshot) -> list[FieldChange]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `before` | `JobSnapshot \| None` |  | Snapshot from the preceding date, if one exists. |
| `after` | `JobSnapshot` |  | Snapshot at the event's effective date. |

Returns: `list[FieldChange]` — Typed changes, or an empty list for a hire.

## Alias `ensure_list`

Re-exported from [`parrot_tools.interfaces.workday.utils.utils.ensure_list`](API-Reference-parrot_tools.interfaces.workday.utils.utils).

## Function `group_job_events`

Filter and group events by ascending effective date.

`group_job_events(events: list[WorkerEvent], event_types: tuple[str, ...]) -> dict[date, list[WorkerEvent]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `events` | `list[WorkerEvent]` |  | Event history rows to filter. |
| `event_types` | `tuple[str, ...]` |  | Exact event type names to retain. |

Returns: `dict[date, list[WorkerEvent]]` — Event groups keyed by ascending effective date.

## Alias `parse_business_site`

Re-exported from [`parrot_tools.interfaces.workday.parsers.worker_parsers.parse_business_site`](API-Reference-parrot_tools.interfaces.workday.parsers.worker_parsers).

## Alias `parse_compensation_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.worker_parsers.parse_compensation_data`](API-Reference-parrot_tools.interfaces.workday.parsers.worker_parsers).

## Alias `parse_employment_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.worker_parsers.parse_employment_data`](API-Reference-parrot_tools.interfaces.workday.parsers.worker_parsers).

## Function `parse_job_snapshot`

Compose existing worker parsers into one snapshot.

`parse_job_snapshot(worker: dict[str, Any], as_of: date, include_compensation: bool = False) -> JobSnapshot | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker` | `dict[str, Any]` |  | Serialized ``Get_Workers`` Worker element. |
| `as_of` | `date` |  | Effective date represented by the snapshot. |
| `include_compensation` | `bool` | `False` | Whether to compose compensation parser data. |

Returns: `JobSnapshot | None` — A snapshot, or ``None`` when the worker has no job data at ``as_of``.

## Alias `parse_management_chain_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.worker_parsers.parse_management_chain_data`](API-Reference-parrot_tools.interfaces.workday.parsers.worker_parsers).

## Alias `parse_worker_organization_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.worker_parsers.parse_worker_organization_data`](API-Reference-parrot_tools.interfaces.workday.parsers.worker_parsers).

## Alias `parse_worker_status`

Re-exported from [`parrot_tools.interfaces.workday.parsers.worker_parsers.parse_worker_status`](API-Reference-parrot_tools.interfaces.workday.parsers.worker_parsers).

## Alias `resolve_worker_reference`

Re-exported from [`parrot_tools.interfaces.workday.handlers.worker_event_history.resolve_worker_reference`](API-Reference-parrot_tools.interfaces.workday.handlers.worker_event_history).
