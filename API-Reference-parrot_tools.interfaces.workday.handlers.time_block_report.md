# parrot_tools.interfaces.workday.handlers.time_block_report

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/time_block_report.py)

Type handler for Workday Extract Time Blocks Navigator Custom Report.

## Class `TimeBlockReportType`

Handler for the Extract Time Blocks Navigator custom report.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` |  |  |  |

### Method `TimeBlockReportType.execute`

Execute the Extract Time Blocks Navigator report using REST API.

Supported parameters:
- supervisory_organization: Supervisory organization ID (or list of IDs)
- worker: Worker ID (or list of IDs)
- start_date: Start date for the report (YYYY-MM-DD)
- end_date: End date for the report (YYYY-MM-DD)

`execute(**kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Returns: `pd.DataFrame` — DataFrame with all time block report entries

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).

## Alias `safe_serialize`

Re-exported from [`parrot_tools.interfaces.workday.utils.safe_serialize`](API-Reference-parrot_tools.interfaces.workday.utils).
