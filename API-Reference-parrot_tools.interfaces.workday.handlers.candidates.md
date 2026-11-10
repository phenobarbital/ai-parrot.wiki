# parrot_tools.interfaces.workday.handlers.candidates

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/candidates.py)

## Alias `Candidate`

Re-exported from [`parrot_tools.interfaces.workday.models.candidate.Candidate`](API-Reference-parrot_tools.interfaces.workday.models.candidate).

## Class `CandidateType`

Handler para la operación Get_Candidates del Workday Recruiting API (v45.0).
Devuelve información de candidatos en el pipeline de recruiting.

### Method `CandidateType.execute`

Ejecuta Get_Candidates y devuelve un DataFrame.

Args (opcional):
    candidate_id: ID específico de candidato
    job_requisition_id: filtrar por requisición
    applied_from_date: filtrar aplicaciones desde fecha
    applied_to_date: filtrar aplicaciones hasta fecha
    created_from_date: filtrar creados desde fecha
    created_to_date: filtrar creados hasta fecha
    pdf_directory: ruta base donde guardar PDFs (si hay adjuntos)
    exclude_all_attachments: excluir todos los adjuntos (CVs, etc.) por defecto False

`execute(**kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Returns: `pd.DataFrame`

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).

## Alias `parse_candidate_applications`

Re-exported from [`parrot_tools.interfaces.workday.parsers.candidate_parsers.parse_candidate_applications`](API-Reference-parrot_tools.interfaces.workday.parsers.candidate_parsers).

## Alias `parse_candidate_contact_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.candidate_parsers.parse_candidate_contact_data`](API-Reference-parrot_tools.interfaces.workday.parsers.candidate_parsers).

## Alias `parse_candidate_document_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.candidate_parsers.parse_candidate_document_data`](API-Reference-parrot_tools.interfaces.workday.parsers.candidate_parsers).

## Alias `parse_candidate_education_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.candidate_parsers.parse_candidate_education_data`](API-Reference-parrot_tools.interfaces.workday.parsers.candidate_parsers).

## Alias `parse_candidate_experience_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.candidate_parsers.parse_candidate_experience_data`](API-Reference-parrot_tools.interfaces.workday.parsers.candidate_parsers).

## Alias `parse_candidate_language_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.candidate_parsers.parse_candidate_language_data`](API-Reference-parrot_tools.interfaces.workday.parsers.candidate_parsers).

## Alias `parse_candidate_personal_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.candidate_parsers.parse_candidate_personal_data`](API-Reference-parrot_tools.interfaces.workday.parsers.candidate_parsers).

## Alias `parse_candidate_prospect_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.candidate_parsers.parse_candidate_prospect_data`](API-Reference-parrot_tools.interfaces.workday.parsers.candidate_parsers).

## Alias `parse_candidate_recruitment_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.candidate_parsers.parse_candidate_recruitment_data`](API-Reference-parrot_tools.interfaces.workday.parsers.candidate_parsers).

## Alias `parse_candidate_reference`

Re-exported from [`parrot_tools.interfaces.workday.parsers.candidate_parsers.parse_candidate_reference`](API-Reference-parrot_tools.interfaces.workday.parsers.candidate_parsers).

## Alias `parse_candidate_skills_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.candidate_parsers.parse_candidate_skills_data`](API-Reference-parrot_tools.interfaces.workday.parsers.candidate_parsers).

## Alias `parse_candidate_status_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.candidate_parsers.parse_candidate_status_data`](API-Reference-parrot_tools.interfaces.workday.parsers.candidate_parsers).

## Alias `safe_serialize`

Re-exported from [`parrot_tools.interfaces.workday.utils.safe_serialize`](API-Reference-parrot_tools.interfaces.workday.utils).
