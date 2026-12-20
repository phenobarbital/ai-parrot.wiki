# parrot_tools.interfaces.workday.handlers.job_postings

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/job_postings.py)

## Alias `JobPosting`

Re-exported from [`parrot_tools.interfaces.workday.models.job_posting.JobPosting`](API-Reference-parrot_tools.interfaces.workday.models.job_posting).

## Class `JobPostingType`

Handler for the Workday Get_Job_Postings operation.

### Method `JobPostingType.execute`

Execute the Get_Job_Postings operation and return a pandas DataFrame.

Supported parameters:
- job_posting_id: Specific job posting ID to fetch (uses Request_References)
- job_posting_id_type: Type of job posting ID (WID, Job_Posting_ID, etc.)
- job_requisition_id: Filter by job requisition
- job_posting_site_id: Filter by posting site
- posting_status: Filter by status (e.g., "Posted", "Removed")
- posted_from_date: Filter by posting date from
- posted_to_date: Filter by posting date to

`execute(**kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Returns: `pd.DataFrame`

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).

## Alias `parse_job_posting_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.job_posting_parsers.parse_job_posting_data`](API-Reference-parrot_tools.interfaces.workday.parsers.job_posting_parsers).
