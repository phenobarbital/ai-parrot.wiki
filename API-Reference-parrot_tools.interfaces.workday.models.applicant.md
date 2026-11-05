# parrot_tools.interfaces.workday.models.applicant

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/models/applicant.py)

## Class `Applicant`

Pydantic model for a Workday Applicant/Pre-hire record.
Based on Get_Applicants operation from Recruiting API v44.2
https://community.workday.com/sites/default/files/file-hosting/productionapi/Recruiting/v44.2/Get_Applicants.html

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `applicant_id` | `Optional[str]` | `None` |  |
| `applicant_wid` | `Optional[str]` | `None` |  |
| `first_name` | `Optional[str]` | `None` |  |
| `middle_name` | `Optional[str]` | `None` |  |
| `last_name` | `Optional[str]` | `None` |  |
| `formatted_name` | `Optional[str]` | `None` |  |
| `legal_name` | `Optional[str]` | `None` |  |
| `preferred_name` | `Optional[str]` | `None` |  |
| `birth_date` | `Optional[str]` | `None` |  |
| `gender` | `Optional[str]` | `None` |  |
| `hispanic_or_latino` | `Optional[bool]` | `None` |  |
| `ethnicity` | `Optional[str]` | `None` |  |
| `tobacco_use` | `Optional[bool]` | `None` |  |
| `email` | `Optional[str]` | `None` |  |
| `emails` | `Optional[List[str]]` | `None` |  |
| `personal_email` | `Optional[str]` | `None` |  |
| `corporate_email` | `Optional[str]` | `None` |  |
| `email_usage_public` | `Optional[bool]` | `None` |  |
| `email_id` | `Optional[str]` | `None` |  |
| `phone` | `Optional[str]` | `None` |  |
| `phones` | `Optional[List[str]]` | `None` |  |
| `address` | `Optional[str]` | `None` |  |
| `address_city` | `Optional[str]` | `None` |  |
| `address_state` | `Optional[str]` | `None` |  |
| `address_postal_code` | `Optional[str]` | `None` |  |
| `address_country` | `Optional[str]` | `None` |  |
| `job_requisition_id` | `Optional[str]` | `None` |  |
| `job_requisition_title` | `Optional[str]` | `None` |  |
| `application_date` | `Optional[str]` | `None` |  |
| `candidate_status` | `Optional[str]` | `None` |  |
| `candidate_stage` | `Optional[str]` | `None` |  |
| `source` | `Optional[str]` | `None` |  |
| `recruiter_id` | `Optional[str]` | `None` |  |
| `recruiter_name` | `Optional[str]` | `None` |  |
| `is_pre_hire` | `Optional[bool]` | `None` |  |
| `expected_hire_date` | `Optional[str]` | `None` |  |
| `original_hire_date` | `Optional[str]` | `None` |  |
| `position_title` | `Optional[str]` | `None` |  |
| `business_title` | `Optional[str]` | `None` |  |
| `location` | `Optional[str]` | `None` |  |
| `location_id` | `Optional[str]` | `None` |  |
| `supervisory_organization` | `Optional[str]` | `None` |  |
| `supervisory_organization_id` | `Optional[str]` | `None` |  |
| `company` | `Optional[str]` | `None` |  |
| `company_id` | `Optional[str]` | `None` |  |
| `cost_center` | `Optional[str]` | `None` |  |
| `cost_center_id` | `Optional[str]` | `None` |  |
| `highest_education_level` | `Optional[str]` | `None` |  |
| `schools` | `Optional[List[str]]` | `None` |  |
| `years_of_experience` | `Optional[int]` | `None` |  |
| `previous_employers` | `Optional[List[str]]` | `None` |  |
| `skills` | `Optional[List[str]]` | `None` |  |
| `competencies` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `national_id` | `Optional[str]` | `None` |  |
| `national_id_type` | `Optional[str]` | `None` |  |
| `passport_number` | `Optional[str]` | `None` |  |
| `license_id` | `Optional[str]` | `None` |  |
| `license_state` | `Optional[str]` | `None` |  |
| `license_type` | `Optional[str]` | `None` |  |
| `license_expiration_date` | `Optional[str]` | `None` |  |
| `associate_oid` | `Optional[str]` | `None` |  |
| `adp_payroll_id` | `Optional[str]` | `None` |  |
| `adp_payroll_group` | `Optional[str]` | `None` |  |
| `old_corporate_email` | `Optional[str]` | `None` |  |
| `icims_id` | `Optional[str]` | `None` |  |
| `mso_dealer_code` | `Optional[str]` | `None` |  |
| `netsuite_internal_id` | `Optional[str]` | `None` |  |
| `background_check_status` | `Optional[str]` | `None` |  |
| `background_check_date` | `Optional[str]` | `None` |  |
| `references` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `resume_attached` | `Optional[bool]` | `None` |  |
| `documents` | `Optional[List[str]]` | `None` |  |
| `custom_fields` | `Optional[Dict[str, Any]]` | `None` |  |
| `raw_data` | `Optional[Dict[str, Any]]` |  |  |

### Class `Applicant.Config`
