# parrot_tools.interfaces.workday.models.time_off_eligibility

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/models/time_off_eligibility.py)

## Class `TimeOffEligibility`

Pydantic model for a Workday eligible time-off type.

Represents one time-off type a worker is eligible to request,
as returned by ``Get_Time_Off_Types`` (Absence Management WSDL).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `time_off_type_id` | `Optional[str]` | `None` |  |
| `name` | `Optional[str]` | `None` |  |
| `description` | `Optional[str]` | `None` |  |
| `unit` | `Optional[str]` | `None` |  |

### Class `TimeOffEligibility.Config`
