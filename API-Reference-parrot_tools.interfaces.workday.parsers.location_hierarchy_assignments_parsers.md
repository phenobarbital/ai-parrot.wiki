# parrot_tools.interfaces.workday.parsers.location_hierarchy_assignments_parsers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/parsers/location_hierarchy_assignments_parsers.py)

Parsers for Location Hierarchy Organization Assignments data.

## Alias `LocationHierarchyAssignment`

Re-exported from [`parrot_tools.interfaces.workday.models.location_hierarchy_assignments.LocationHierarchyAssignment`](API-Reference-parrot_tools.interfaces.workday.models.location_hierarchy_assignments).

## Alias `LocationHierarchyReference`

Re-exported from [`parrot_tools.interfaces.workday.models.location_hierarchy_assignments.LocationHierarchyReference`](API-Reference-parrot_tools.interfaces.workday.models.location_hierarchy_assignments).

## Alias `OrganizationAssignment`

Re-exported from [`parrot_tools.interfaces.workday.models.location_hierarchy_assignments.OrganizationAssignment`](API-Reference-parrot_tools.interfaces.workday.models.location_hierarchy_assignments).

## Alias `OrganizationReference`

Re-exported from [`parrot_tools.interfaces.workday.models.location_hierarchy_assignments.OrganizationReference`](API-Reference-parrot_tools.interfaces.workday.models.location_hierarchy_assignments).

## Alias `OrganizationTypeReference`

Re-exported from [`parrot_tools.interfaces.workday.models.location_hierarchy_assignments.OrganizationTypeReference`](API-Reference-parrot_tools.interfaces.workday.models.location_hierarchy_assignments).

## Alias `ensure_list`

Re-exported from [`parrot_tools.interfaces.workday.utils.ensure_list`](API-Reference-parrot_tools.interfaces.workday.utils).

## Attribute `logger`

## Function `parse_location_hierarchy_assignment`

Parse location hierarchy organization assignment data.

`parse_location_hierarchy_assignment(assignment_data: Dict[str, Any]) -> LocationHierarchyAssignment`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `assignment_data` | `Dict[str, Any]` |  | Raw assignment data from the API (already Location_Hierarchy_Organization_Assignments_Data) |

Returns: `LocationHierarchyAssignment` — Parsed LocationHierarchyAssignment object

## Function `parse_location_hierarchy_assignments_data`

Main parser function for location hierarchy assignments data.

`parse_location_hierarchy_assignments_data(raw_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw_data` | `Dict[str, Any]` |  | Raw data from the API response |

Returns: `Dict[str, Any]` — Dictionary with parsed assignments and metadata

## Function `parse_location_hierarchy_assignments_response`

Parse the complete location hierarchy assignments response.

`parse_location_hierarchy_assignments_response(response_data: Dict[str, Any]) -> List[LocationHierarchyAssignment]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response_data` | `Dict[str, Any]` |  | Raw response data from the API |

Returns: `List[LocationHierarchyAssignment]` — List of parsed LocationHierarchyAssignment objects

## Function `parse_location_hierarchy_reference`

Parse location hierarchy reference data.

`parse_location_hierarchy_reference(reference_data: Dict[str, Any]) -> LocationHierarchyReference`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reference_data` | `Dict[str, Any]` |  | Raw location hierarchy reference data |

Returns: `LocationHierarchyReference` — Parsed LocationHierarchyReference object

## Function `parse_organization_assignment`

Parse organization assignment by type data.

`parse_organization_assignment(assignment_data: Dict[str, Any]) -> OrganizationAssignment`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `assignment_data` | `Dict[str, Any]` |  | Raw organization assignment data |

Returns: `OrganizationAssignment` — Parsed OrganizationAssignment object

## Function `parse_organization_reference`

Parse organization reference data.

`parse_organization_reference(org_data: Dict[str, Any]) -> OrganizationReference`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `org_data` | `Dict[str, Any]` |  | Raw organization reference data |

Returns: `OrganizationReference` — Parsed OrganizationReference object

## Function `parse_organization_type_reference`

Parse organization type reference data.

`parse_organization_type_reference(type_data: Dict[str, Any]) -> OrganizationTypeReference`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `type_data` | `Dict[str, Any]` |  | Raw organization type reference data |

Returns: `OrganizationTypeReference` — Parsed OrganizationTypeReference object

## Function `parse_response_results`

Parse response results (pagination info).

`parse_response_results(response_data: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response_data` | `Dict[str, Any]` |  | Raw response data from the API |

Returns: `Dict[str, Any]` — Dictionary with pagination information
