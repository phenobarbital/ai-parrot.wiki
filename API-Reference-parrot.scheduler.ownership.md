# parrot.scheduler.ownership

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/scheduler/ownership.py)

Ownership helpers for rows in ``navigator.service_scheduler``.

## Alias `clean_str`

Re-exported from [`parrot.scheduler.sanitize.clean_str`](API-Reference-parrot.scheduler.sanitize).

## Function `is_owned`

Return whether an unowned row or a row owned by this server may run.

`is_owned(row_owner: str | None, owner: str | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `row_owner` | `str \| None` |  |  |
| `owner` | `str \| None` |  |  |

Returns: `bool`

## Function `owner_column_exists`

Return whether the scheduler table has its optional ``owner`` column.

`owner_column_exists(conn: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |

Returns: `bool`

## Function `read_owner`

Read one schedule's owner, returning ``None`` before the column exists.

`read_owner(conn: Any, schedule_id: uuid.UUID) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `schedule_id` | `uuid.UUID` |  |  |

Returns: `str | None`

## Function `scheduler_owner`

Return the configured scheduler owner, or ``None`` when it is blank or a null token.

`scheduler_owner() -> str | None`

Returns: `str | None`

## Function `stamp_owner`

Stamp one schedule with its owner when configured and supported.

`stamp_owner(conn: Any, schedule_id: uuid.UUID, owner: str | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `Any` |  |  |
| `schedule_id` | `uuid.UUID` |  |  |
| `owner` | `str \| None` |  |  |

Returns: `bool`

Raises:

- `RuntimeError` — If column inspection or the update fails, or no row was updated.
