# parrot_tools.interfaces.workday.handlers.time_off_eligibility

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/time_off_eligibility.py)

TimeOffEligibilityType — read handler for Get_Time_Off_Types.

Fetches the list of time-off types a worker is eligible to request from
Workday Absence Management and returns them as a list of
``TimeOffEligibility`` Pydantic models via the standard handler contract.

## Alias `TimeOffEligibility`

Re-exported from [`parrot_tools.interfaces.workday.models.time_off_eligibility.TimeOffEligibility`](API-Reference-parrot_tools.interfaces.workday.models.time_off_eligibility).

## Class `TimeOffEligibilityType`

Handler for ``Get_Time_Off_Types`` (Absence Management read op).

### Method `TimeOffEligibilityType.execute`

Fetch eligible time-off types for a worker.

`execute(*, worker_id: str, **kwargs: Any) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_id` | `str` |  | Workday Employee ID. |
| `**kwargs` | `Any` | `{}` |  |

Returns: `pd.DataFrame` — DataFrame with columns: time_off_type_id, name, description, unit.

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).
