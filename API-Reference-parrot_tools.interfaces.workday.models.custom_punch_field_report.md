# parrot_tools.interfaces.workday.models.custom_punch_field_report

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/models/custom_punch_field_report.py)

Pydantic models for Workday Custom Punch - Field Report.

This report provides detailed punch/time entry information with calculated fields,
wages, and override information.

## Class `CustomPunchFieldReportEntry`

Model for a single entry in the Custom Punch - Field Report.

This report includes time block information, worker details, punch times,
calculated quantities, and wage information.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `time_block_id` | `Optional[str]` | `None` |  |
| `time_block_name` | `Optional[str]` | `None` |  |
| `reference_id` | `Optional[str]` | `None` |  |
| `worker_id` | `Optional[str]` | `None` |  |
| `worker_name` | `Optional[str]` | `None` |  |
| `worker_group` | `Optional[WorkerGroup]` | `None` |  |
| `primary_position_id` | `Optional[str]` | `None` |  |
| `primary_position_name` | `Optional[str]` | `None` |  |
| `default_cost_center_id` | `Optional[str]` | `None` |  |
| `default_cost_center_name` | `Optional[str]` | `None` |  |
| `override_cost_center_id` | `Optional[str]` | `None` |  |
| `override_cost_center_name` | `Optional[str]` | `None` |  |
| `default_location_id` | `Optional[str]` | `None` |  |
| `default_location_name` | `Optional[str]` | `None` |  |
| `override_location_id` | `Optional[str]` | `None` |  |
| `override_location_name` | `Optional[str]` | `None` |  |
| `reported_date` | `Optional[date]` | `None` |  |
| `in_time` | `Optional[str]` | `None` |  |
| `out_time` | `Optional[str]` | `None` |  |
| `time_entry_code_id` | `Optional[str]` | `None` |  |
| `time_entry_code_name` | `Optional[str]` | `None` |  |
| `calculated_tag_ids` | `List[str]` |  |  |
| `calculated_tag_names` | `List[str]` |  |  |
| `units_id` | `Optional[str]` | `None` |  |
| `units_name` | `Optional[str]` | `None` |  |
| `calculated_quantity` | `Optional[float]` | `None` |  |
| `override_rate` | `Optional[float]` | `None` |  |
| `test_override_rate` | `Optional[float]` | `None` |  |
| `total_wages` | `Optional[float]` | `None` |  |
| `raw_data` | `dict` |  |  |

## Class `WorkerGroup`

Worker group information containing employee details.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `employee_id` | `Optional[str]` | `None` |  |
| `worker_status` | `Optional[str]` | `None` |  |
| `pay_rate` | `Optional[float]` | `None` |  |
