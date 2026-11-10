# parrot_tools.interfaces.workday.models.time_off_balance

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/models/time_off_balance.py)

## Class `TimeOffBalance`

Pydantic model for a Workday Time Off Plan Balance record.
Represents the CURRENT balance information for a worker's time off plan.

Note: This model only includes fields actually returned by the
Get_Time_Off_Plan_Balances API operation per the v45.0 documentation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_id` | `Optional[str]` | `None` |  |
| `worker_name` | `Optional[str]` | `None` |  |
| `time_off_plan_id` | `Optional[str]` | `None` |  |
| `time_off_plan_name` | `Optional[str]` | `None` |  |
| `balance` | `Optional[float]` | `None` |  |
| `unit_of_time` | `Optional[str]` | `None` |  |
| `position_id` | `Optional[str]` | `None` |  |
| `position_title` | `Optional[str]` | `None` |  |
| `raw_data` | `Dict[str, Any]` |  |  |

### Class `TimeOffBalance.Config`
