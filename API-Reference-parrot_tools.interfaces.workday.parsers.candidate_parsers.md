# parrot_tools.interfaces.workday.parsers.candidate_parsers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/parsers/candidate_parsers.py)

## Function `ensure_list`

Ensure value is a list

`ensure_list(value: Any) -> List`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

Returns: `List`

## Function `extract_id_by_type`

Helper function to extract ID value by type from ID list

`extract_id_by_type(id_list: Any, id_type: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `id_list` | `Any` |  |  |
| `id_type` | `str` |  |  |

Returns: `Optional[str]`

## Attribute `logger`

## Function `parse_candidate_applications`

Devuelve todas las postulaciones del candidato como una lista en 'applications'.
- Soporta Candidate_Job_Applied_To_Data y Job_Applied_To_Data.
- Conserva timestamps completos (no truncados) tal como vienen del SOAP.
- Incluye WIDs e IDs de Job Application y Job Requisition.
- Expone Disposition, Workflow Step, Source y descriptores cuando existan.

`parse_candidate_applications(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_assessment_data`

Parse Assessment/Rating data for Candidate

`parse_candidate_assessment_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_background_check_data`

Parse Background Check data for Candidate

`parse_candidate_background_check_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_contact_data`

Parse Contact Information for Candidate - based on actual Workday XML structure

`parse_candidate_contact_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_document_data`

Parse Document/Attachment data for Candidate.

`parse_candidate_document_data(candidate_data: Dict[str, Any], candidate_id: Optional[str] = None, pdf_directory: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  | Candidate data dictionary |
| `candidate_id` | `Optional[str]` | `None` | Candidate ID for organizing PDF files |
| `pdf_directory` | `Optional[str]` | `None` | Base directory to save PDF files |

Returns: `Dict[str, Any]` — Dictionary with document info including attachments list (JSONB ready) and legacy fields - attachments: List of dicts with filename, path, mime_type, source, attachment_id - Files with same name are overwritten (saved once)

## Function `parse_candidate_education_data`

Parse Education data for Candidate.
In Get_Candidates, education comes from Job_Application_Data -> Resume_Data -> Education_Data

`parse_candidate_education_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_experience_data`

Parse Experience data for Candidate.
In Get_Candidates, experience comes from Job_Application_Data -> Resume_Data -> Experience_Data

`parse_candidate_experience_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_identification_data`

Parse Identification data for Candidate

`parse_candidate_identification_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_interview_data`

Parse Interview data for Candidate

`parse_candidate_interview_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_language_data`

Parse Language data for Candidate

`parse_candidate_language_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_metadata`

Parse metadata like created date, modified date, tags

`parse_candidate_metadata(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_offer_data`

Parse Offer data for Candidate

`parse_candidate_offer_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_organization_data`

Parse Organization/Location data for Candidate

`parse_candidate_organization_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_personal_data`

Parse Personal Data for Candidate - based on actual Workday XML structure

`parse_candidate_personal_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_prospect_data`

Parse Prospect Data for Candidate

`parse_candidate_prospect_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_recruitment_data`

Parse Recruitment-specific data for Candidate (campos "planos" a partir de la
postulación más reciente). Soporta Candidate_Job_Applied_To_Data y Job_Applied_To_Data.

`parse_candidate_recruitment_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_reference`

Parse Candidate Reference data and related references (Pre-Hire, Worker).

`parse_candidate_reference(candidate_raw: Dict[str, Any], candidate_data: Dict[str, Any] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_raw` | `Dict[str, Any]` |  | The top-level Candidate dict (contains Candidate_Reference) |
| `candidate_data` | `Dict[str, Any]` | `None` | The Candidate_Data dict (contains Pre-Hire_Reference and Worker_Reference) |

Returns: `Dict[str, Any]`

## Function `parse_candidate_reference_data`

Parse Reference (employment references) data for Candidate

`parse_candidate_reference_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_skills_data`

Parse Skills, Competencies and Languages data for Candidate.

NOTE: Skills and Languages come from Resume_Data (inside Job_Application_Data),
NOT directly from candidate_data.

`parse_candidate_skills_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_candidate_status_data`

Parse Status Data for Candidate (Do Not Hire, Withdrawn)

`parse_candidate_status_data(candidate_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `safe_get_reference`

Safely get a _Reference field that might be a dict, list, or None.
Returns the first item if it's a list, or the dict if it's a dict, or empty dict.

`safe_get_reference(data: Dict[str, Any], key: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |
| `key` | `str` |  |  |

Returns: `Dict[str, Any]`

## Function `save_attachment`

Save attachment file from base64 content to disk.

`save_attachment(file_content_base64: str, filename: str, candidate_id: str, storage_path: Optional[str] = None) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_content_base64` | `str` |  | Base64 encoded file content |
| `filename` | `str` |  | Original filename |
| `candidate_id` | `str` |  | Candidate ID for organizing files |
| `storage_path` | `Optional[str]` | `None` | Base directory path to save files (defaults to /tmp/workday_attachments)          Files will be saved to: {storage_path}/{candidate_id}/{filename} |

Returns: `Optional[str]` — Path to saved file or None if failed

## Function `to_date_string`

Convert datetime/date objects to ISO format string (YYYY-MM-DD)

`to_date_string(value: Any) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

Returns: `Optional[str]`
