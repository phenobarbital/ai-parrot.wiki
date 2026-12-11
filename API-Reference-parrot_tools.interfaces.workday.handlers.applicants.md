# parrot_tools.interfaces.workday.handlers.applicants

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/applicants.py)

## Alias `Applicant`

Re-exported from [`parrot_tools.interfaces.workday.models.applicant.Applicant`](API-Reference-parrot_tools.interfaces.workday.models.applicant).

## Class `ApplicantType`

Handler for the Workday Get_Applicants operation from Recruiting API.

Based on Workday Recruiting API v44.2:
https://community.workday.com/sites/default/files/file-hosting/productionapi/Recruiting/v44.2/Get_Applicants.html

Returns information for pre-hires/applicants. This is used to get candidates
that have not been converted to Workers yet (pre-hires with future hire dates).

### Method `ApplicantType.execute`

Execute the Get_Applicants operation and return a pandas DataFrame.

`execute(**kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Returns: `pd.DataFrame`

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).

## Alias `parse_applicant_background_check_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.applicant_parsers.parse_applicant_background_check_data`](API-Reference-parrot_tools.interfaces.workday.parsers.applicant_parsers).

## Alias `parse_applicant_contact_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.applicant_parsers.parse_applicant_contact_data`](API-Reference-parrot_tools.interfaces.workday.parsers.applicant_parsers).

## Alias `parse_applicant_document_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.applicant_parsers.parse_applicant_document_data`](API-Reference-parrot_tools.interfaces.workday.parsers.applicant_parsers).

## Alias `parse_applicant_education_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.applicant_parsers.parse_applicant_education_data`](API-Reference-parrot_tools.interfaces.workday.parsers.applicant_parsers).

## Alias `parse_applicant_experience_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.applicant_parsers.parse_applicant_experience_data`](API-Reference-parrot_tools.interfaces.workday.parsers.applicant_parsers).

## Alias `parse_applicant_identification_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.applicant_parsers.parse_applicant_identification_data`](API-Reference-parrot_tools.interfaces.workday.parsers.applicant_parsers).

## Alias `parse_applicant_organization_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.applicant_parsers.parse_applicant_organization_data`](API-Reference-parrot_tools.interfaces.workday.parsers.applicant_parsers).

## Alias `parse_applicant_personal_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.applicant_parsers.parse_applicant_personal_data`](API-Reference-parrot_tools.interfaces.workday.parsers.applicant_parsers).

## Alias `parse_applicant_recruitment_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.applicant_parsers.parse_applicant_recruitment_data`](API-Reference-parrot_tools.interfaces.workday.parsers.applicant_parsers).

## Alias `parse_applicant_reference`

Re-exported from [`parrot_tools.interfaces.workday.parsers.applicant_parsers.parse_applicant_reference`](API-Reference-parrot_tools.interfaces.workday.parsers.applicant_parsers).

## Alias `parse_applicant_skills_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.applicant_parsers.parse_applicant_skills_data`](API-Reference-parrot_tools.interfaces.workday.parsers.applicant_parsers).

## Alias `safe_serialize`

Re-exported from [`parrot_tools.interfaces.workday.utils.safe_serialize`](API-Reference-parrot_tools.interfaces.workday.utils).
