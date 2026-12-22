# parrot_tools.interfaces.workday.parsers.job_posting_parsers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/parsers/job_posting_parsers.py)

Job Posting parsers for Workday Get_Job_Postings operation.

## Function `parse_integration_id_data`

Parse Integration ID Data from Job Posting response.

`parse_integration_id_data(integration_data: Union[List, Dict, None]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `integration_data` | `Union[List, Dict, None]` |  | Integration ID data from the response |

Returns: `Dict[str, Any]` — Dictionary with parsed integration data

## Function `parse_job_posting_data`

Parse complete Job Posting data from Workday response.

`parse_job_posting_data(job_posting: Dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_posting` | `Dict` |  | Job Posting data from Get_Job_Postings response |

Returns: `Dict[str, Any]` — Dictionary with all parsed job posting information

## Function `parse_job_posting_reference`

Parse Job Posting Reference to extract WID and ID.

`parse_job_posting_reference(jp_ref: Dict) -> Dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `jp_ref` | `Dict` |  | Job Posting Reference data |

Returns: `Dict[str, str]` — Dictionary with job_posting_wid, job_posting_id, and job_posting_name

## Function `parse_job_posting_sites`

Parse Job Posting Sites data.

`parse_job_posting_sites(sites_data: Union[List, Dict, None]) -> Dict[str, List[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sites_data` | `Union[List, Dict, None]` |  | Job Posting Sites data from response |

Returns: `Dict[str, List[str]]` — Dictionary with lists of site names and IDs

## Function `parse_job_profile_data`

Parse Job Profile Reference data.

`parse_job_profile_data(job_profile_ref: Dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_profile_ref` | `Dict` |  | Job Profile Reference from the response |

Returns: `Dict[str, Any]` — Dictionary with parsed job profile information

## Function `parse_job_requisition_reference`

Parse Job Requisition Reference from Job Posting.

`parse_job_requisition_reference(jr_ref: Dict) -> Dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `jr_ref` | `Dict` |  | Job Requisition Reference data |

Returns: `Dict[str, str]` — Dictionary with job_requisition_wid, job_requisition_id, and job_requisition_name

## Function `parse_location_data`

Parse Location Reference data.

`parse_location_data(location_ref: Dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `location_ref` | `Dict` |  | Location Reference from the response |

Returns: `Dict[str, Any]` — Dictionary with parsed location information

## Function `parse_qualifications_data`

Parse Qualifications data (competencies).

`parse_qualifications_data(qualifications_data: Union[List, Dict, None]) -> Dict[str, List[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `qualifications_data` | `Union[List, Dict, None]` |  | Qualifications data from the response |

Returns: `Dict[str, List[str]]` — Dictionary with lists of competencies

## Function `parse_supervisory_organization_data`

Parse Supervisory Organization Reference data.

`parse_supervisory_organization_data(org_ref: Dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `org_ref` | `Dict` |  | Organization Reference from the response |

Returns: `Dict[str, Any]` — Dictionary with parsed organization information

## Function `parse_worker_type_data`

Parse Worker Type Reference data.

`parse_worker_type_data(worker_type_ref: Dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_type_ref` | `Dict` |  | Worker Type Reference from the response |

Returns: `Dict[str, Any]` — Dictionary with parsed worker type information
