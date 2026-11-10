# parrot_tools.interfaces.workday.models.job_requisition

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/models/job_requisition.py)

## Class `JobRequisition`

Complete job requisition model based on Workday Get_Job_Requisitions API documentation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `job_requisition_id` | `Optional[str]` | `None` |  |
| `job_requisition_wid` | `Optional[str]` | `None` |  |
| `job_requisition_name` | `Optional[str]` | `None` |  |
| `job_requisition_status` | `Optional[str]` | `None` |  |
| `job_requisition_status_id` | `Optional[str]` | `None` |  |
| `job_requisition_status_wid` | `Optional[str]` | `None` |  |
| `job_posting_title` | `Optional[str]` | `None` |  |
| `job_description` | `Optional[str]` | `None` |  |
| `recruiting_instructions` | `Optional[str]` | `None` |  |
| `academic_tenure_eligible` | `Optional[Union[bool, str]]` | `None` |  |
| `available_for_recruiting` | `Optional[Union[bool, str]]` | `None` |  |
| `confidential_job_requisition` | `Optional[Union[bool, str]]` | `None` |  |
| `spotlight_job` | `Optional[Union[bool, str]]` | `None` |  |
| `job_application_template_id` | `Optional[str]` | `None` |  |
| `job_application_template_wid` | `Optional[str]` | `None` |  |
| `job_application_template_name` | `Optional[str]` | `None` |  |
| `number_of_openings` | `Optional[int]` | `None` |  |
| `positions_allocated` | `Optional[int]` | `None` |  |
| `positions_filled` | `Optional[int]` | `None` |  |
| `positions_available` | `Optional[int]` | `None` |  |
| `recruiting_start_date` | `Optional[str]` | `None` |  |
| `target_hire_date` | `Optional[str]` | `None` |  |
| `earliest_hire_date` | `Optional[str]` | `None` |  |
| `job_profile_id` | `Optional[str]` | `None` |  |
| `job_profile_wid` | `Optional[str]` | `None` |  |
| `job_profile_name` | `Optional[str]` | `None` |  |
| `worker_type_id` | `Optional[str]` | `None` |  |
| `worker_type_wid` | `Optional[str]` | `None` |  |
| `worker_type_name` | `Optional[str]` | `None` |  |
| `position_worker_type_id` | `Optional[str]` | `None` |  |
| `position_worker_type_wid` | `Optional[str]` | `None` |  |
| `position_worker_type_name` | `Optional[str]` | `None` |  |
| `location_id` | `Optional[str]` | `None` |  |
| `location_wid` | `Optional[str]` | `None` |  |
| `location_name` | `Optional[str]` | `None` |  |
| `primary_job_posting_location_id` | `Optional[str]` | `None` |  |
| `primary_job_posting_location_wid` | `Optional[str]` | `None` |  |
| `primary_job_posting_location_name` | `Optional[str]` | `None` |  |
| `supervisory_organization_id` | `Optional[str]` | `None` |  |
| `supervisory_organization_wid` | `Optional[str]` | `None` |  |
| `supervisory_organization_name` | `Optional[str]` | `None` |  |
| `position_id` | `Optional[str]` | `None` |  |
| `position_wid` | `Optional[str]` | `None` |  |
| `position_title` | `Optional[str]` | `None` |  |
| `time_type_id` | `Optional[str]` | `None` |  |
| `time_type_wid` | `Optional[str]` | `None` |  |
| `time_type_name` | `Optional[str]` | `None` |  |
| `job_family_id` | `Optional[str]` | `None` |  |
| `job_family_name` | `Optional[str]` | `None` |  |
| `created_date` | `Optional[str]` | `None` |  |
| `last_updated_date` | `Optional[str]` | `None` |  |
| `effective_date` | `Optional[str]` | `None` |  |
| `competencies` | `Optional[List[str]]` |  |  |
| `certifications` | `Optional[List[str]]` |  |  |
| `education_requirements` | `Optional[List[str]]` |  |  |
| `language_skills` | `Optional[List[str]]` |  |  |
| `work_experience` | `Optional[List[str]]` |  |  |
| `training_requirements` | `Optional[List[str]]` |  |  |
| `primary_location_id` | `Optional[str]` | `None` |  |
| `primary_location_wid` | `Optional[str]` | `None` |  |
| `primary_location_name` | `Optional[str]` | `None` |  |
| `integration_ids` | `Optional[List[str]]` |  |  |
| `external_integration_id` | `Optional[str]` | `None` |  |
| `employment_type_id` | `Optional[str]` | `None` |  |
| `employment_type_name` | `Optional[str]` | `None` |  |
| `is_posted` | `Optional[Union[bool, str]]` | `None` |  |
| `posting_date` | `Optional[str]` | `None` |  |
| `removal_date` | `Optional[str]` | `None` |  |
| `hiring_manager_id` | `Optional[str]` | `None` |  |
| `hiring_manager_wid` | `Optional[str]` | `None` |  |
| `hiring_manager_name` | `Optional[str]` | `None` |  |
| `recruiter_id` | `Optional[str]` | `None` |  |
| `recruiter_wid` | `Optional[str]` | `None` |  |
| `recruiter_name` | `Optional[str]` | `None` |  |
| `recruiters` | `Optional[List[dict]]` |  |  |
| `company_id` | `Optional[str]` | `None` |  |
| `company_wid` | `Optional[str]` | `None` |  |
| `company_name` | `Optional[str]` | `None` |  |
| `cost_center_id` | `Optional[str]` | `None` |  |
| `cost_center_wid` | `Optional[str]` | `None` |  |
| `cost_center_name` | `Optional[str]` | `None` |  |
| `primary_compensation_basis` | `Optional[Union[int, str]]` | `None` |  |
| `compensation_package_id` | `Optional[str]` | `None` |  |
| `compensation_package_wid` | `Optional[str]` | `None` |  |
| `compensation_package_name` | `Optional[str]` | `None` |  |
| `compensation_grade_id` | `Optional[str]` | `None` |  |
| `compensation_grade_wid` | `Optional[str]` | `None` |  |
| `compensation_grade_name` | `Optional[str]` | `None` |  |
| `compensation_grade_profile_id` | `Optional[str]` | `None` |  |
| `compensation_grade_profile_wid` | `Optional[str]` | `None` |  |
| `compensation_grade_profile_name` | `Optional[str]` | `None` |  |
| `pay_plan_id` | `Optional[str]` | `None` |  |
| `pay_plan_wid` | `Optional[str]` | `None` |  |
| `pay_plan_name` | `Optional[str]` | `None` |  |
| `pay_rate_amount` | `Optional[Union[int, float, str]]` | `None` |  |
| `pay_rate_currency` | `Optional[str]` | `None` |  |
| `pay_rate_frequency` | `Optional[str]` | `None` |  |
| `internal_questionnaire_id` | `Optional[str]` | `None` |  |
| `internal_questionnaire_wid` | `Optional[str]` | `None` |  |
| `internal_questionnaire_name` | `Optional[str]` | `None` |  |
| `external_questionnaire_id` | `Optional[str]` | `None` |  |
| `external_questionnaire_wid` | `Optional[str]` | `None` |  |
| `external_questionnaire_name` | `Optional[str]` | `None` |  |
| `scheduled_weekly_hours` | `Optional[Union[int, float, str]]` | `None` |  |

### Method `JobRequisition.parse_boolean_fields`

Convert boolean-like values to proper booleans.

`parse_boolean_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `JobRequisition.parse_list_fields`

Ensure list fields are properly parsed.

`parse_list_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `JobRequisition.parse_integer_fields`

Convert integer-like values to proper integers.

`parse_integer_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `JobRequisition.parse_numeric_fields`

Convert numeric-like values to proper numbers (int or float).

`parse_numeric_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `JobRequisition.parse_date_fields`

Convert date objects to string format.

`parse_date_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Class `JobRequisition.Config`
