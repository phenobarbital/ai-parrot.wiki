# parrot_tools.interfaces.workday.models.job_posting

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/models/job_posting.py)

## Class `JobPosting`

Job Posting model based on Workday Get_Job_Postings API.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `job_posting_id` | `Optional[str]` | `None` |  |
| `job_posting_wid` | `Optional[str]` | `None` |  |
| `job_posting_name` | `Optional[str]` | `None` |  |
| `job_requisition_id` | `Optional[str]` | `None` |  |
| `job_requisition_wid` | `Optional[str]` | `None` |  |
| `job_requisition_name` | `Optional[str]` | `None` |  |
| `job_posting_status` | `Optional[str]` | `None` |  |
| `job_posting_status_id` | `Optional[str]` | `None` |  |
| `job_posting_title` | `Optional[str]` | `None` |  |
| `job_description` | `Optional[str]` | `None` |  |
| `external_job_description` | `Optional[str]` | `None` |  |
| `posting_instructions` | `Optional[str]` | `None` |  |
| `external_url` | `Optional[str]` | `None` |  |
| `external_application_url` | `Optional[str]` | `None` |  |
| `posting_date` | `Optional[str]` | `None` |  |
| `removal_date` | `Optional[str]` | `None` |  |
| `job_posting_start_date` | `Optional[str]` | `None` |  |
| `job_posting_end_date` | `Optional[str]` | `None` |  |
| `expiration_date` | `Optional[str]` | `None` |  |
| `created_date` | `Optional[str]` | `None` |  |
| `last_updated_date` | `Optional[str]` | `None` |  |
| `recruiting_start_date` | `Optional[str]` | `None` |  |
| `target_hire_date` | `Optional[str]` | `None` |  |
| `job_posting_sites` | `Optional[List[str]]` |  |  |
| `job_posting_site_ids` | `Optional[List[str]]` |  |  |
| `location_id` | `Optional[str]` | `None` |  |
| `location_wid` | `Optional[str]` | `None` |  |
| `location_name` | `Optional[str]` | `None` |  |
| `supervisory_organization_id` | `Optional[str]` | `None` |  |
| `supervisory_organization_wid` | `Optional[str]` | `None` |  |
| `supervisory_organization_name` | `Optional[str]` | `None` |  |
| `job_profile_id` | `Optional[str]` | `None` |  |
| `job_profile_wid` | `Optional[str]` | `None` |  |
| `job_profile_name` | `Optional[str]` | `None` |  |
| `worker_type_id` | `Optional[str]` | `None` |  |
| `worker_type_wid` | `Optional[str]` | `None` |  |
| `worker_type_name` | `Optional[str]` | `None` |  |
| `position_worker_type_id` | `Optional[str]` | `None` |  |
| `position_worker_type_wid` | `Optional[str]` | `None` |  |
| `position_worker_type_name` | `Optional[str]` | `None` |  |
| `job_type_id` | `Optional[str]` | `None` |  |
| `job_type_wid` | `Optional[str]` | `None` |  |
| `job_type_name` | `Optional[str]` | `None` |  |
| `time_type_id` | `Optional[str]` | `None` |  |
| `time_type_name` | `Optional[str]` | `None` |  |
| `job_family_id` | `Optional[str]` | `None` |  |
| `job_family_wid` | `Optional[str]` | `None` |  |
| `job_family_name` | `Optional[str]` | `None` |  |
| `job_family_group_id` | `Optional[str]` | `None` |  |
| `job_family_group_wid` | `Optional[str]` | `None` |  |
| `job_family_group_name` | `Optional[str]` | `None` |  |
| `primary_job_posting_location_id` | `Optional[str]` | `None` |  |
| `primary_job_posting_location_wid` | `Optional[str]` | `None` |  |
| `primary_job_posting_location_name` | `Optional[str]` | `None` |  |
| `is_posted` | `Optional[Union[bool, str]]` | `None` |  |
| `is_internal` | `Optional[Union[bool, str]]` | `None` |  |
| `is_external` | `Optional[Union[bool, str]]` | `None` |  |
| `primary_posting` | `Optional[Union[bool, str]]` | `None` |  |
| `spotlight_job` | `Optional[Union[bool, str]]` | `None` |  |
| `available_for_recruiting` | `Optional[Union[bool, str]]` | `None` |  |
| `confidential_job_requisition` | `Optional[Union[bool, str]]` | `None` |  |
| `academic_tenure_eligible` | `Optional[Union[bool, str]]` | `None` |  |
| `number_of_openings` | `Optional[int]` | `None` |  |
| `positions_allocated` | `Optional[int]` | `None` |  |
| `positions_available` | `Optional[int]` | `None` |  |
| `forecasted_payout` | `Optional[Union[int, float, str]]` | `None` |  |
| `scheduled_weekly_hours` | `Optional[Union[int, float, str]]` | `None` |  |
| `external_job_path` | `Optional[str]` | `None` |  |
| `external_apply_url` | `Optional[str]` | `None` |  |
| `job_application_template_id` | `Optional[str]` | `None` |  |
| `job_application_template_wid` | `Optional[str]` | `None` |  |
| `job_application_template_name` | `Optional[str]` | `None` |  |
| `competencies` | `Optional[List[str]]` |  |  |
| `integration_ids` | `Optional[List[str]]` |  |  |
| `external_integration_id` | `Optional[str]` | `None` |  |

### Method `JobPosting.parse_boolean_fields`

Convert boolean-like values to proper booleans.

`parse_boolean_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `JobPosting.parse_list_fields`

Ensure list fields are properly parsed.

`parse_list_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `JobPosting.parse_integer_fields`

Convert integer-like values to proper integers.

`parse_integer_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `JobPosting.parse_numeric_fields`

Convert numeric-like values to proper numbers (int or float).

`parse_numeric_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `JobPosting.parse_date_fields`

Convert date objects to string format.

`parse_date_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Class `JobPosting.Config`
