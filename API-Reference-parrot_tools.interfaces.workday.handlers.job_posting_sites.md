# parrot_tools.interfaces.workday.handlers.job_posting_sites

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/job_posting_sites.py)

## Alias `JobPostingSite`

Re-exported from [`parrot_tools.interfaces.workday.models.job_posting_site.JobPostingSite`](API-Reference-parrot_tools.interfaces.workday.models.job_posting_site).

## Class `JobPostingSiteType`

Handler for the Workday Get_Job_Posting_Sites operation.

### Method `JobPostingSiteType.execute`

Execute the Get_Job_Posting_Sites operation and return a pandas DataFrame.

Supported parameters:
- job_posting_site_id: Specific job posting site ID to fetch (uses Request_References)
- job_posting_site_id_type: Type of job posting site ID (WID, Job_Posting_Site_ID, etc.)
- is_active: Filter by active status

`execute(**kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Returns: `pd.DataFrame`

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).

## Alias `parse_job_posting_site_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.job_posting_site_parsers.parse_job_posting_site_data`](API-Reference-parrot_tools.interfaces.workday.parsers.job_posting_site_parsers).
