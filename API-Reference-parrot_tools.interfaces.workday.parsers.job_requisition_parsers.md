# parrot_tools.interfaces.workday.parsers.job_requisition_parsers

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/parsers/job_requisition_parsers.py)

Job Requisition parsers for Workday Get_Job_Requisitions operation.

## Alias `extract_by_type`

Re-exported from [`parrot_tools.interfaces.workday.utils.extract_by_type`](API-Reference-parrot_tools.interfaces.workday.utils).

## Function `parse_compensation_data`

Parse Requisition Compensation Data.

`parse_compensation_data(compensation_data: Dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `compensation_data` | `Dict` |  | Requisition Compensation Data from the response |

Returns: `Dict[str, Any]` — Dictionary with parsed compensation information

## Function `parse_hiring_manager_data`

Parse Hiring Manager Reference data.

`parse_hiring_manager_data(manager_ref: Dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager_ref` | `Dict` |  | Worker Reference from the response |

Returns: `Dict[str, Any]` — Dictionary with parsed hiring manager information

## Function `parse_integration_id_data`

Parse Integration ID Data from Job Requisition response.

`parse_integration_id_data(integration_data: Union[List, Dict, None]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `integration_data` | `Union[List, Dict, None]` |  | Integration ID data from the response |

Returns: `Dict[str, Any]` — Dictionary with parsed integration data

## Function `parse_job_profile_data`

Parse Job Profile Reference data.

`parse_job_profile_data(job_profile_ref: Dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_profile_ref` | `Dict` |  | Job Profile Reference from the response |

Returns: `Dict[str, Any]` — Dictionary with parsed job profile information

## Function `parse_job_requisition_data`

Parse complete Job Requisition data from Workday response.

`parse_job_requisition_data(job_requisition: Dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_requisition` | `Dict` |  | Job Requisition data from Get_Job_Requisitions response |

Returns: `Dict[str, Any]` — Dictionary with all parsed job requisition information

## Function `parse_job_requisition_reference`

Parse Job Requisition Reference to extract WID and ID.

`parse_job_requisition_reference(jr_ref: Dict) -> Dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `jr_ref` | `Dict` |  | Job Requisition Reference data |

Returns: `Dict[str, str]` — Dictionary with job_requisition_wid and job_requisition_id

## Function `parse_jr_location_data`

Parse Location Reference data for Job Requisitions.

`parse_jr_location_data(location_ref: Dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `location_ref` | `Dict` |  | Location Reference from the response |

Returns: `Dict[str, Any]` — Dictionary with parsed location information (simplified for job requisitions)

## Function `parse_organization_assignments_data`

Parse Organization Assignments Data (Company, Cost Center, etc.).

`parse_organization_assignments_data(org_assignments: Dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `org_assignments` | `Dict` |  | Organization Assignments Data from the response |

Returns: `Dict[str, Any]` — Dictionary with parsed organization assignments

## Function `parse_position_data`

Parse Position Reference data.

`parse_position_data(position_ref: Dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `position_ref` | `Dict` |  | Position Reference from the response |

Returns: `Dict[str, Any]` — Dictionary with parsed position information

## Function `parse_qualifications_data`

Parse Qualifications data (competencies, certifications, education, etc.).

`parse_qualifications_data(qualifications_data: Union[List, Dict, None]) -> Dict[str, List[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `qualifications_data` | `Union[List, Dict, None]` |  | Qualifications data from the response |

Returns: `Dict[str, List[str]]` — Dictionary with lists of qualifications

## Function `parse_questionnaire_references`

Parse Questionnaire Reference data.

`parse_questionnaire_references(questionnaire_data: Dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `questionnaire_data` | `Dict` |  | Questionnaire Reference data from the response |

Returns: `Dict[str, Any]` — Dictionary with parsed questionnaire information

## Function `parse_recruiter_data`

Parse Recruiter Reference data (single recruiter).

`parse_recruiter_data(recruiter_ref: Dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `recruiter_ref` | `Dict` |  | Worker Reference from the response |

Returns: `Dict[str, Any]` — Dictionary with parsed recruiter information

## Function `parse_role_assignment_data`

Parse Role Assignment Data to extract recruiters and other role assignees.

`parse_role_assignment_data(role_assignment_data: Union[List, Dict, None]) -> Dict[str, List[Dict[str, str]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `role_assignment_data` | `Union[List, Dict, None]` |  | Role Assignment Data from the response |

Returns: `Dict[str, List[Dict[str, str]]]` — Dictionary with lists of recruiters and other role assignments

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

## Function `safe_get_nested`

Safely get nested dictionary values.

`safe_get_nested(data: Dict, *keys, default=None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict` |  | Dictionary to traverse |
| `*keys` |  | `()` | Keys to traverse |
| `default` |  | `None` | Default value if key path doesn't exist |

Returns: `Any` — Value at key path or default
