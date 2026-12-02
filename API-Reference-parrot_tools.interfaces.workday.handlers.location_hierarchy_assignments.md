# parrot_tools.interfaces.workday.handlers.location_hierarchy_assignments

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/location_hierarchy_assignments.py)

Get_Location_Hierarchy_Organization_Assignments operation handler.

This module handles the Get_Location_Hierarchy_Organization_Assignments operation
which retrieves organization assignments for location hierarchies.

## Class `LocationHierarchyAssignmentsType`

Handler for Get_Location_Hierarchy_Organization_Assignments operation.

Retrieves organization assignments for location hierarchies.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` |  |  |  |
| `max_retries` | `int` | `5` |  |
| `retry_delay` | `float` | `2.0` |  |
| `**kwargs` |  | `{}` |  |

### Method `LocationHierarchyAssignmentsType.execute`

Execute Get_Location_Hierarchy_Organization_Assignments operation.

`execute(**kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` | Additional parameters including: - location_hierarchy_ids: List of location hierarchy IDs to fetch - location_hierarchy_id_type: Type of ID (WID, Organization_Reference_ID) - as_of_effective_date: Date for effective data - as_of_entry_datetime: Date/time for entry data - page: Page number for pagination - count: Number of results per page |

Returns: `pd.DataFrame` — pandas DataFrame containing the location hierarchy organization assignments

### Method `LocationHierarchyAssignmentsType.get_assignments_by_location_hierarchy`

Get organization assignments for a specific location hierarchy.

`get_assignments_by_location_hierarchy(location_hierarchy_id: str, id_type: str = 'Organization_Reference_ID') -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `location_hierarchy_id` | `str` |  | The location hierarchy ID to fetch |
| `id_type` | `str` | `'Organization_Reference_ID'` | Type of ID (WID, Organization_Reference_ID) |

Returns: `pd.DataFrame` — DataFrame with organization assignments for the location hierarchy

### Method `LocationHierarchyAssignmentsType.get_all_assignments`

Get all location hierarchy organization assignments.

`get_all_assignments(**kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` | Additional parameters for filtering |

Returns: `pd.DataFrame` — DataFrame with all location hierarchy organization assignments

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).

## Attribute `logger`

## Alias `parse_location_hierarchy_assignment`

Re-exported from [`parrot_tools.interfaces.workday.parsers.location_hierarchy_assignments_parsers.parse_location_hierarchy_assignment`](API-Reference-parrot_tools.interfaces.workday.parsers.location_hierarchy_assignments_parsers).

## Alias `safe_serialize`

Re-exported from [`parrot_tools.interfaces.workday.utils.safe_serialize`](API-Reference-parrot_tools.interfaces.workday.utils).
