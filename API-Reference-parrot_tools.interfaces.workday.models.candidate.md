# parrot_tools.interfaces.workday.models.candidate

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/models/candidate.py)

## Class `Candidate`

Pydantic model for a Workday Candidate record.
Based on Get_Candidates operation from Recruiting API v45.0
https://community.workday.com/sites/default/files/file-hosting/productionapi/Recruiting/v45.0/Get_Candidates.html

NOTE: Get_Candidates returns LIMITED data compared to Get_Applicants.
Many fields available in Get_Applicants are NOT available here.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate_id` | `Optional[str]` | `None` |  |
| `candidate_wid` | `Optional[str]` | `None` |  |
| `applications` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `applicant_id` | `Optional[str]` | `None` |  |
| `applicant_wid` | `Optional[str]` | `None` |  |
| `associate_id` | `Optional[str]` | `None` |  |
| `worker_wid` | `Optional[str]` | `None` |  |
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
| `veterans_status` | `Optional[str]` | `None` |  |
| `disability_status` | `Optional[str]` | `None` |  |
| `disability_status_date` | `Optional[str]` | `None` |  |
| `gender_wid` | `Optional[str]` | `None` |  |
| `ethnicity_wid` | `Optional[str]` | `None` |  |
| `veterans_status_wid` | `Optional[str]` | `None` |  |
| `disability_status_wid` | `Optional[str]` | `None` |  |
| `email` | `Optional[str]` | `None` |  |
| `emails` | `Optional[List[str]]` | `None` |  |
| `personal_email` | `Optional[str]` | `None` |  |
| `corporate_email` | `Optional[str]` | `None` |  |
| `phone` | `Optional[str]` | `None` |  |
| `phones` | `Optional[List[str]]` | `None` |  |
| `phone_device_type_id` | `Optional[str]` | `None` |  |
| `phone_device_type_wid` | `Optional[str]` | `None` |  |
| `country_phone_code_id` | `Optional[str]` | `None` |  |
| `country_phone_code_wid` | `Optional[str]` | `None` |  |
| `address` | `Optional[str]` | `None` |  |
| `address_line_1` | `Optional[str]` | `None` |  |
| `address_city` | `Optional[str]` | `None` |  |
| `address_state` | `Optional[str]` | `None` |  |
| `address_postal_code` | `Optional[str]` | `None` |  |
| `address_country` | `Optional[str]` | `None` |  |
| `job_application_id` | `Optional[str]` | `None` |  |
| `job_application_wid` | `Optional[str]` | `None` |  |
| `job_requisition_id` | `Optional[str]` | `None` |  |
| `job_requisition_title` | `Optional[str]` | `None` |  |
| `application_date` | `Optional[str]` | `None` |  |
| `applied_date` | `Optional[str]` | `None` |  |
| `application_timestamp` | `Optional[str]` | `None` |  |
| `candidate_status` | `Optional[str]` | `None` |  |
| `candidate_stage` | `Optional[str]` | `None` |  |
| `candidate_stage_wid` | `Optional[str]` | `None` |  |
| `recruiting_step` | `Optional[str]` | `None` |  |
| `source` | `Optional[str]` | `None` |  |
| `source_wid` | `Optional[str]` | `None` |  |
| `recruiter_id` | `Optional[str]` | `None` |  |
| `recruiter_name` | `Optional[str]` | `None` |  |
| `current_step` | `Optional[str]` | `None` |  |
| `current_step_date` | `Optional[str]` | `None` |  |
| `current_step_timestamp` | `Optional[str]` | `None` |  |
| `disqualified` | `Optional[bool]` | `None` |  |
| `disqualification_reason` | `Optional[str]` | `None` |  |
| `candidate_stage_desc` | `Optional[str]` | `None` |  |
| `status_display` | `Optional[str]` | `None` |  |
| `workflow_step_id` | `Optional[str]` | `None` |  |
| `workflow_step_desc` | `Optional[str]` | `None` |  |
| `workflow_step_wid` | `Optional[str]` | `None` |  |
| `disposition_code` | `Optional[str]` | `None` |  |
| `disposition_desc` | `Optional[str]` | `None` |  |
| `do_not_hire` | `Optional[bool]` | `None` |  |
| `withdrawn` | `Optional[bool]` | `None` |  |
| `prospect` | `Optional[bool]` | `None` |  |
| `confidential` | `Optional[bool]` | `None` |  |
| `prospect_status` | `Optional[str]` | `None` |  |
| `prospect_type` | `Optional[str]` | `None` |  |
| `referral_consent_given` | `Optional[bool]` | `None` |  |
| `added_by_worker_id` | `Optional[str]` | `None` |  |
| `added_by_worker_name` | `Optional[str]` | `None` |  |
| `schools` | `Optional[List[str]]` | `None` |  |
| `degrees` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `education_history` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `years_of_experience` | `Optional[int]` | `None` |  |
| `previous_employers` | `Optional[List[str]]` | `None` |  |
| `work_experience` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `skills` | `Optional[List[str]]` | `None` |  |
| `competencies` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `language` | `Optional[str]` | `None` |  |
| `languages` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `resume_attached` | `Optional[bool]` | `None` |  |
| `resume_filename` | `Optional[str]` | `None` |  |
| `resume_mime_type` | `Optional[str]` | `None` |  |
| `pdf_path` | `Optional[str]` | `None` |  |
| `cover_letter_attached` | `Optional[bool]` | `None` |  |
| `documents` | `Optional[List[str]]` | `None` |  |
| `attachments` | `Optional[List[Dict[str, Any]]]` | `None` |  |

### Class `Candidate.Config`

Pydantic configuration
