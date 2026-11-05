# parrot_tools.interfaces.workday.handlers.custom_punch_field_report_rest

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/custom_punch_field_report_rest.py)

REST handler for the Custom Punch - Field Report (RaaS).

Uses the Workday customreport2 endpoint (basic auth) and returns a flattened
DataFrame from the XML response.

## Alias `CustomPunchFieldReportEntry`

Re-exported from [`parrot_tools.interfaces.workday.models.custom_punch_field_report.CustomPunchFieldReportEntry`](API-Reference-parrot_tools.interfaces.workday.models.custom_punch_field_report).

## Class `CustomPunchFieldReportRestType`

Fetch the Custom Punch - Field Report via REST (customreport2).

Required params:
- start_date: Start date (YYYY-MM-DD or YYYY-MM-DD-HH:MM)
- end_date:   End date   (same format as start)

Optional params: organizations, time_block_status, worker (passed through
as query params if provided).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` |  |  |  |

### Method `CustomPunchFieldReportRestType.execute`

Execute the REST custom report and return a DataFrame.
If save_raw_response_path is provided, the raw XML response is written there.

`execute(save_raw_response_path: Optional[str] = None, **query_params) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `save_raw_response_path` | `Optional[str]` | `None` |  |
| `**query_params` |  | `{}` |  |

Returns: `pd.DataFrame`

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).

## Alias `parse_custom_punch_field_report_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.custom_punch_field_report_parsers.parse_custom_punch_field_report_data`](API-Reference-parrot_tools.interfaces.workday.parsers.custom_punch_field_report_parsers).
