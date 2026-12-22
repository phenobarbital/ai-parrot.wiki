# parrot_tools.interfaces.workday.parsers.job_posting_site_parsers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/parsers/job_posting_site_parsers.py)

Job Posting Site parsers for Workday Get_Job_Posting_Sites operation.

## Function `parse_integration_id_data`

Parse Integration ID Data from Job Posting Site response.

`parse_integration_id_data(integration_data: Union[List, Dict, None]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `integration_data` | `Union[List, Dict, None]` |  | Integration ID data from the response |

Returns: `Dict[str, Any]` — Dictionary with parsed integration data

## Function `parse_job_posting_site_data`

Parse complete Job Posting Site data from Workday response.

`parse_job_posting_site_data(job_posting_site: Dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_posting_site` | `Dict` |  | Job Posting Site data from Get_Job_Posting_Sites response |

Returns: `Dict[str, Any]` — Dictionary with all parsed job posting site information

## Function `parse_job_posting_site_reference`

Parse Job Posting Site Reference to extract WID and ID.

`parse_job_posting_site_reference(site_ref: Dict) -> Dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `site_ref` | `Dict` |  | Job Posting Site Reference data |

Returns: `Dict[str, str]` — Dictionary with job_posting_site_wid, job_posting_site_id, and job_posting_site_name

## Function `parse_site_type_data`

Parse Site Type Reference data.

`parse_site_type_data(site_type_ref: Dict) -> Dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `site_type_ref` | `Dict` |  | Site Type Reference from the response |

Returns: `Dict[str, str]` — Dictionary with site_type_id and site_type
