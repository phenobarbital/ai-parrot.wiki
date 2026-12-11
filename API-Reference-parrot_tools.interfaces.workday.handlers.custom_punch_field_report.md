# parrot_tools.interfaces.workday.handlers.custom_punch_field_report

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/custom_punch_field_report.py)

Type handler for Workday Custom Punch - Field Report.

This handler executes the Custom Punch - Field Report via SOAP to get all fields
that might not be available in the REST API response.

## Alias `CustomPunchFieldReportEntry`

Re-exported from [`parrot_tools.interfaces.workday.models.custom_punch_field_report.CustomPunchFieldReportEntry`](API-Reference-parrot_tools.interfaces.workday.models.custom_punch_field_report).

## Class `CustomPunchFieldReportType`

Handler for the Custom Punch - Field Report.

This report provides detailed punch/time entry information including:
- Worker and position details
- Punch in/out times
- Cost center and location (default and override)
- Calculated quantities and tags
- Wages and rates

### Method `CustomPunchFieldReportType.execute`

Execute the Custom Punch - Field Report.

Supported parameters:
- organizations: Organization ID (or list of IDs) - optional
- time_block_status: Time block status ID (or list of IDs) - optional
- worker: Worker ID (or list of IDs) - optional
- start_date: Start date for the report (YYYY-MM-DD) - required
- end_date: End date for the report (YYYY-MM-DD) - required

`execute(**kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Returns: `pd.DataFrame` — DataFrame with all custom punch field report entries

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).

## Alias `parse_custom_punch_field_report_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.custom_punch_field_report_parsers.parse_custom_punch_field_report_data`](API-Reference-parrot_tools.interfaces.workday.parsers.custom_punch_field_report_parsers).
