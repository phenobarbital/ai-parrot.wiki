# parrot_tools.interfaces.workday.models.worker

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/models/worker.py)

## Class `ManagementChainLevel`

Model for a single level in the management chain

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_id` | `Optional[str]` |  |  |
| `organization_name` | `Optional[str]` |  |  |
| `manager_id` | `Optional[str]` |  |  |
| `manager_name` | `Optional[str]` |  |  |

## Class `Worker`

Pydantic model for a Workday worker record.
`raw_data` holds the full SOAP response dict for any extra fields.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_id` | `str` |  |  |
| `worker_wid` | `Optional[str]` |  |  |
| `user_id` | `Optional[str]` |  |  |
| `first_name` | `Optional[str]` |  |  |
| `middle_name` | `Optional[str]` |  |  |
| `last_name` | `Optional[str]` |  |  |
| `formatted_name` | `Optional[str]` |  |  |
| `reporting_name` | `Optional[str]` |  |  |
| `pref_formatted_name` | `Optional[str]` |  |  |
| `pref_reporting_name` | `Optional[str]` |  |  |
| `pronoun_id` | `Optional[str]` |  |  |
| `birth_date` | `Optional[str]` |  |  |
| `gender` | `Optional[str]` |  |  |
| `hispanic_or_latino` | `Optional[bool]` |  |  |
| `hispanic_or_latino_visual_survey` | `Optional[bool]` |  |  |
| `ethnicity` | `Optional[str]` |  |  |
| `tobacco_use` | `Optional[bool]` |  |  |
| `email` | `Optional[str]` |  |  |
| `emails` | `Optional[List[str]]` |  |  |
| `personal_email` | `Optional[str]` |  |  |
| `corporate_email` | `Optional[str]` |  |  |
| `email_usage_public` | `Optional[bool]` |  |  |
| `email_id` | `Optional[str]` |  |  |
| `address` | `Optional[str]` |  |  |
| `address_effective_date` | `Optional[str]` |  |  |
| `address_format_type` | `Optional[str]` |  |  |
| `defaulted_business_site_address` | `Optional[bool]` |  |  |
| `address_line` | `Optional[str]` |  |  |
| `address_line_descriptor` | `Optional[str]` |  |  |
| `municipality` | `Optional[str]` |  |  |
| `country_region_descriptor` | `Optional[str]` |  |  |
| `postal_code` | `Optional[str]` |  |  |
| `address_usage_public` | `Optional[bool]` |  |  |
| `address_number_of_days` | `Optional[int]` |  |  |
| `address_id` | `Optional[str]` |  |  |
| `state_code` | `Optional[str]` |  |  |
| `country_code` | `Optional[str]` |  |  |
| `phone` | `Optional[str]` |  |  |
| `phone_area_code` | `Optional[str]` |  |  |
| `phone_number_wo_area` | `Optional[str]` |  |  |
| `phone_traditional` | `Optional[str]` |  |  |
| `phone_national` | `Optional[str]` |  |  |
| `phone_international` | `Optional[str]` |  |  |
| `phone_tenant` | `Optional[str]` |  |  |
| `phone_device_type_id` | `Optional[str]` |  |  |
| `phone_usage_public` | `Optional[bool]` |  |  |
| `phone_id` | `Optional[str]` |  |  |
| `national_id` | `Optional[str]` |  |  |
| `national_id_type_code` | `Optional[str]` |  |  |
| `national_id_shared_reference` | `Optional[str]` |  |  |
| `national_id_verification_date` | `Optional[date]` |  |  |
| `national_id_verified_by` | `Optional[str]` |  |  |
| `license_id` | `Optional[str]` |  |  |
| `license_type_id` | `Optional[str]` |  |  |
| `license_state_code` | `Optional[str]` |  |  |
| `license_issued_date` | `Optional[str]` |  |  |
| `license_expiration_date` | `Optional[str]` |  |  |
| `custom_ids` | `Optional[Dict[str, Any]]` |  |  |
| `custom_id_shared_references` | `Optional[Dict[str, str]]` |  |  |
| `associate_oid` | `Optional[str]` |  |  |
| `adp_payroll_id` | `Optional[str]` |  |  |
| `adp_payroll_group` | `Optional[str]` |  |  |
| `old_corporate_email` | `Optional[str]` |  |  |
| `wage` | `Optional[float]` |  |  |
| `benefit_enrollments` | `Optional[List[str]]` |  |  |
| `roles` | `Optional[List[str]]` |  |  |
| `worker_documents` | `Optional[List[str]]` |  |  |
| `worker_documents_details` | `Optional[List[Dict[str, Any]]]` |  |  |
| `compensation_effective_date` | `Optional[str]` |  |  |
| `reason_references` | `Optional[Dict[str, str]]` |  |  |
| `compensation_guidelines` | `Optional[Dict[str, Any]]` |  |  |
| `salary_and_hourly` | `Optional[List[Dict[str, Any]]]` |  |  |
| `compensation_summary` | `Optional[Dict[str, Any]]` |  |  |
| `position_id` | `Optional[str]` |  |  |
| `position_title` | `Optional[str]` |  |  |
| `business_title` | `Optional[str]` |  |  |
| `start_date` | `Optional[date]` |  |  |
| `end_employment_date` | `Optional[date]` |  |  |
| `position_effective_date` | `Optional[date]` |  |  |
| `position_end_employment_reason` | `Optional[str]` |  |  |
| `worker_type` | `Optional[str]` |  |  |
| `position_time_type` | `Optional[str]` |  |  |
| `job_exempt` | `Optional[bool]` |  |  |
| `scheduled_weekly_hours` | `Optional[float]` |  |  |
| `default_weekly_hours` | `Optional[float]` |  |  |
| `full_time_equivalent_percentage` | `Optional[float]` |  |  |
| `working_time_value` | `Optional[float]` |  |  |
| `specify_paid_fte` | `Optional[bool]` |  |  |
| `paid_fte` | `Optional[float]` |  |  |
| `specify_working_fte` | `Optional[bool]` |  |  |
| `working_fte` | `Optional[float]` |  |  |
| `exclude_from_headcount` | `Optional[bool]` |  |  |
| `pay_rate_type` | `Optional[str]` |  |  |
| `job_profile_id` | `Optional[str]` |  |  |
| `job_profile_name` | `Optional[str]` |  |  |
| `management_level` | `Optional[str]` |  |  |
| `job_category` | `Optional[str]` |  |  |
| `job_family` | `Optional[List[str]]` |  |  |
| `job_classifications` | `Optional[List[Dict[str, Any]]]` |  |  |
| `work_shift_required` | `Optional[bool]` |  |  |
| `critical_job` | `Optional[bool]` |  |  |
| `active` | `Optional[bool]` |  |  |
| `active_status_date` | `Optional[date]` |  |  |
| `hire_date` | `Optional[date]` |  |  |
| `original_hire_date` | `Optional[date]` |  |  |
| `hire_reason` | `Optional[str]` |  |  |
| `first_day_of_work` | `Optional[date]` |  |  |
| `continuous_service_date` | `Optional[date]` |  |  |
| `seniority_date` | `Optional[date]` |  |  |
| `retired` | `Optional[bool]` |  |  |
| `days_unemployed` | `Optional[int]` |  |  |
| `months_continuous_prior_employment` | `Optional[int]` |  |  |
| `terminated` | `Optional[bool]` |  |  |
| `termination_date` | `Optional[date]` |  |  |
| `pay_through_date` | `Optional[date]` |  |  |
| `termination_reason` | `Optional[str]` |  |  |
| `termination_category` | `Optional[str]` |  |  |
| `termination_involuntary` | `Optional[bool]` |  |  |
| `eligible_for_hire` | `Optional[bool]` |  |  |
| `regrettable_termination` | `Optional[bool]` |  |  |
| `eligible_for_rehire` | `Optional[bool]` |  |  |
| `termination_last_day_of_work` | `Optional[date]` |  |  |
| `hire_rescinded` | `Optional[bool]` |  |  |
| `not_returning` | `Optional[bool]` |  |  |
| `return_unknown` | `Optional[bool]` |  |  |
| `rehire` | `Optional[bool]` |  |  |
| `business_site_name` | `Optional[str]` |  |  |
| `business_site_location_id` | `Optional[str]` |  |  |
| `business_site_location_type` | `Optional[str]` |  |  |
| `business_site_locale` | `Optional[str]` |  |  |
| `business_site_time_profile` | `Optional[str]` |  |  |
| `business_site_scheduled_hours` | `Optional[float]` |  |  |
| `business_site_address` | `Optional[Dict[str, Any]]` |  |  |
| `management_chain` | `Optional[List[ManagementChainLevel]]` |  |  |
| `direct_manager_id` | `Optional[str]` |  |  |
| `direct_manager_name` | `Optional[str]` |  |  |
| `matrix_management_chain` | `Optional[List[ManagementChainLevel]]` |  |  |
| `federal_withholding_fein` | `Optional[str]` |  |  |
| `workers_compensation_code` | `Optional[str]` |  |  |
| `payroll_frequency` | `Optional[str]` |  |  |
| `last_detected_manager_id` | `Optional[str]` |  |  |
| `last_detected_manager_name` | `Optional[str]` |  |  |
| `organizations` | `Optional[List[Dict[str, Any]]]` |  |  |
| `position_organizations` | `Optional[List[Dict[str, Any]]]` |  |  |
| `primary_organization_id` | `Optional[str]` |  |  |
| `primary_organization_name` | `Optional[str]` |  |  |
| `primary_organization_type` | `Optional[str]` |  |  |
| `primary_organization_code` | `Optional[str]` |  |  |
| `company_id` | `Optional[str]` |  |  |
| `company_name` | `Optional[str]` |  |  |
| `cost_center_id` | `Optional[str]` |  |  |
| `cost_center_name` | `Optional[str]` |  |  |
| `cost_center_hierarchy_name` | `Optional[str]` |  |  |
| `pay_group_id` | `Optional[str]` |  |  |
| `pay_group_name` | `Optional[str]` |  |  |
| `supervisory_organization_id` | `Optional[str]` |  |  |
| `supervisory_organization_name` | `Optional[str]` |  |  |
| `has_international_assignment` | `Optional[bool]` |  |  |
| `raw_data` | `Optional[Dict[str, Any]]` | `None` |  |

### Class `Worker.Config`
