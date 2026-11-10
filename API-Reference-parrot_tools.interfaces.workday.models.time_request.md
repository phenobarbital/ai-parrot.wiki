# parrot_tools.interfaces.workday.models.time_request

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/models/time_request.py)

## Class `TimeRequest`

Pydantic model for a Workday time request record.
`raw_data` holds the full SOAP response dict for any extra fields.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `time_request_id` | `Optional[str]` |  |  |
| `worker_id` | `Optional[str]` |  |  |
| `worker_name` | `Optional[str]` |  |  |
| `time_request_code_id` | `Optional[str]` |  |  |
| `time_request_code_name` | `Optional[str]` |  |  |
| `delete_time_request` | `Optional[bool]` |  |  |
| `start_date` | `Optional[date]` |  |  |
| `end_date` | `Optional[date]` |  |  |
| `start_time` | `Optional[time]` |  |  |
| `end_time` | `Optional[time]` |  |  |
| `total_hours` | `Optional[Decimal]` |  |  |
| `comment` | `Optional[str]` |  |  |
| `status` | `Optional[str]` |  |  |
| `worktags` | `Optional[Dict[str, Any]]` |  |  |
| `raw_data` | `Dict[str, Any]` |  |  |

### Class `TimeRequest.Config`
