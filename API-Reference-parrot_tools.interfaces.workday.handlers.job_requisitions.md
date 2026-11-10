# parrot_tools.interfaces.workday.handlers.job_requisitions

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/job_requisitions.py)

## Alias `JobRequisition`

Re-exported from [`parrot_tools.interfaces.workday.models.job_requisition.JobRequisition`](API-Reference-parrot_tools.interfaces.workday.models.job_requisition).

## Class `JobRequisitionType`

Handler for the Workday Get_Job_Requisitions operation.

### Method `JobRequisitionType.execute`

Execute the Get_Job_Requisitions operation and return a pandas DataFrame.

Supported parameters:
- job_requisition_id: Specific job requisition ID to fetch (uses Request_References)
- job_requisition_id_type: Type of job requisition ID (WID, Job_Requisition_ID, etc.)
- job_requisition_status: Filter by status (e.g., "Open", "Filled", "Closed")
- supervisory_organization_id: Filter by supervisory organization
- location_id: Filter by location
- updated_from_date: Filter by updates from this date
- updated_to_date: Filter by updates to this date

`execute(**kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Returns: `pd.DataFrame`

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).

## Alias `parse_job_requisition_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.job_requisition_parsers.parse_job_requisition_data`](API-Reference-parrot_tools.interfaces.workday.parsers.job_requisition_parsers).
