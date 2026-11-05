# parrot_tools.interfaces.workday.models.time_block

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/models/time_block.py)

## Class `TimeBlock`

Pydantic model for a Workday calculated time block record.
`raw_data` holds the full SOAP response dict for any extra fields.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `time_block_id` | `str \| None` | `None` |  |
| `time_block_wid` | `str \| None` | `None` |  |
| `worker_id` | `str \| None` | `None` |  |
| `worker_name` | `str \| None` | `None` |  |
| `calculated_date` | `date \| None` | `None` |  |
| `calculated_in_time` | `datetime \| None` | `None` |  |
| `calculated_out_time` | `datetime \| None` | `None` |  |
| `shift_date` | `date \| None` | `None` |  |
| `calculated_quantity` | `float \| None` | `None` |  |
| `status` | `str \| None` | `None` |  |
| `is_deleted` | `bool \| None` | `None` |  |
| `calculation_tags` | `list[str] \| None` | `None` |  |
| `last_updated` | `datetime \| None` | `None` |  |
| `worktags` | `dict[str, Any] \| None` | `None` |  |
| `raw_data` | `dict[str, Any]` |  |  |

### Class `TimeBlock.Config`
