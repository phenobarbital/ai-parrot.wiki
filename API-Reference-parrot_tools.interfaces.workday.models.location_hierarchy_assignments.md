# parrot_tools.interfaces.workday.models.location_hierarchy_assignments

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/models/location_hierarchy_assignments.py)

Pydantic models for Location Hierarchy Organization Assignments.

## Class `LocationHierarchyAssignment`

Model for location hierarchy organization assignment.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `location_hierarchy_id` | `Optional[str]` |  | Location hierarchy ID |
| `location_hierarchy_descriptor` | `Optional[str]` |  | Location hierarchy descriptor |
| `location_hierarchy_wid` | `Optional[str]` |  | Location hierarchy WID |
| `organization_assignments` | `List[OrganizationAssignment]` |  | Organization assignments by type |
| `replace_all` | `bool` |  | Whether to replace all assignments |
| `location_hierarchy_reference` | `Optional[Dict[str, Any]]` |  | Raw location hierarchy reference data |

## Class `LocationHierarchyAssignmentsResponse`

Model for the complete location hierarchy assignments response.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `assignments` | `List[LocationHierarchyAssignment]` |  | List of location hierarchy assignments |
| `total_results` | `Optional[int]` |  | Total number of results |
| `total_pages` | `Optional[int]` |  | Total number of pages |
| `page_results` | `Optional[int]` |  | Number of results in current page |
| `current_page` | `Optional[int]` |  | Current page number |

## Class `LocationHierarchyReference`

Model for location hierarchy reference.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `location_hierarchy_id` | `Optional[str]` |  | Location hierarchy ID |
| `location_hierarchy_descriptor` | `Optional[str]` |  | Location hierarchy descriptor |
| `location_hierarchy_wid` | `Optional[str]` |  | Location hierarchy WID |

## Class `OrganizationAssignment`

Model for organization assignment by type.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_type_id` | `Optional[str]` |  | Organization type ID |
| `organization_type_descriptor` | `Optional[str]` |  | Organization type descriptor |
| `allowed_organizations` | `List[OrganizationReference]` |  | List of allowed organizations |
| `delete` | `bool` |  | Whether to delete this assignment |

## Class `OrganizationReference`

Model for organization reference in assignments.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_id` | `Optional[str]` |  | Organization ID |
| `organization_descriptor` | `Optional[str]` |  | Organization descriptor |
| `organization_type` | `Optional[str]` |  | Type of organization reference |

## Class `OrganizationTypeReference`

Model for organization type reference.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_type_id` | `Optional[str]` |  | Organization type ID |
| `organization_type_descriptor` | `Optional[str]` |  | Organization type descriptor |
