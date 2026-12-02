# parrot_tools.interfaces.workday.parsers.worker_parsers

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/parsers/worker_parsers.py)

## Function `parse_benefits_and_roles`

Parse benefit enrollments, roles, and worker documents.

`parse_benefits_and_roles(worker_data: Dict[str, Any], worker_id: Optional[str] = None, document_directory: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_data` | `Dict[str, Any]` |  | Worker data dictionary |
| `worker_id` | `Optional[str]` | `None` | Worker/Employee ID for organizing saved files |
| `document_directory` | `Optional[str]` | `None` | Base directory to save document files |

Returns: `Dict[str, Any]` — Dictionary with benefits, roles, and document information

## Function `parse_business_site`

Parse business site summary data.

`parse_business_site(worker_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_compensation_data`

Parse the compensation details of the worker.

`parse_compensation_data(worker_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_contact_data`

Parse the contact information (email, address, phone) of the worker.
Prioritizes personal addresses over business addresses.

`parse_contact_data(worker_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_employment_data`

Parse employment-related details (position, hours, job profile).

`parse_employment_data(worker_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_identification_data`

Parse identification details (national ID, license, custom IDs).

`parse_identification_data(worker_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_international_assignment_data`

Parse international assignment summary data.

`parse_international_assignment_data(worker_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_management_chain_data`

Parse management chain data from Worker_Management_Chain_Data.

`parse_management_chain_data(worker_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_payroll_and_tax_data`

Parse payroll and tax related data from Position_Data.

`parse_payroll_and_tax_data(worker_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_personal_data`

Parse the personal information of the worker.

`parse_personal_data(worker_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_position_management_chain_data`

Parse management chain data from Position_Management_Chains_Data.
This is different from Worker_Management_Chain_Data and contains the actual management chain.

`parse_position_management_chain_data(worker_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_position_organizations`

Parse position organization data from Position_Organizations_Data.
This includes support roles and detailed organization hierarchies.

`parse_position_organizations(worker_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_worker_organization_data`

Parse worker organization information from worker data

`parse_worker_organization_data(worker_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_worker_reference`

Extracts the main Worker_Reference WID from a Worker SOAP response.
Ignores nested references in roles, managers, or organizations.

`parse_worker_reference(worker_response: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_response` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

## Function `parse_worker_status`

Parse worker status details (active, hire/termination dates, eligibility),
asegurando no romper si algún _Reference es None.

`parse_worker_status(worker_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_data` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`
