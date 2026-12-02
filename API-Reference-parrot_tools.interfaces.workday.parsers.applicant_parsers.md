# parrot_tools.interfaces.workday.parsers.applicant_parsers

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/parsers/applicant_parsers.py)

## Function `extract_id_by_type`

Helper function to extract ID value by type from ID list

`extract_id_by_type(id_list: Any, id_type: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `id_list` | `Any` |  |  |
| `id_type` | `str` |  |  |

Returns: `Optional[str]`

## Function `parse_applicant_background_check_data`

Parse Background Check data for Applicant

`parse_applicant_background_check_data(applicant_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `applicant_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_applicant_contact_data`

Parse Contact Information for Applicant

`parse_applicant_contact_data(applicant_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `applicant_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_applicant_document_data`

Parse Document/Attachment data for Applicant

`parse_applicant_document_data(applicant_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `applicant_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_applicant_education_data`

Parse Education data for Applicant

`parse_applicant_education_data(applicant_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `applicant_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_applicant_experience_data`

Parse Experience data for Applicant

`parse_applicant_experience_data(applicant_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `applicant_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_applicant_identification_data`

Parse Identification data for Applicant

`parse_applicant_identification_data(applicant_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `applicant_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_applicant_organization_data`

Parse Organization/Location data for Applicant

`parse_applicant_organization_data(applicant_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `applicant_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_applicant_personal_data`

Parse Personal Data for Applicant

`parse_applicant_personal_data(applicant_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `applicant_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_applicant_recruitment_data`

Parse Recruitment specific data for Applicant

`parse_applicant_recruitment_data(applicant_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `applicant_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_applicant_reference`

Parse Applicant Reference data

`parse_applicant_reference(applicant_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `applicant_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_applicant_skills_data`

Parse Skills and Competencies data for Applicant

`parse_applicant_skills_data(applicant_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `applicant_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `safe_get_dict`

Safely get a value from data, handling cases where data might be a list.
If data is a list, try to get from the first dict item.

`safe_get_dict(data: Any, key: str, default: Any = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Any` |  |  |
| `key` | `str` |  |  |
| `default` | `Any` | `None` |  |

Returns: `Any`

## Function `to_date_string`

Convert datetime/date objects to ISO format string (YYYY-MM-DD)

`to_date_string(value: Any) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

Returns: `Optional[str]`
