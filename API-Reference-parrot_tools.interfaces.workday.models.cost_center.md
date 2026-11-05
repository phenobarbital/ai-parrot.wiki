# parrot_tools.interfaces.workday.models.cost_center

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/models/cost_center.py)

## Class `CostCenter`

Complete cost center model based on Workday Get_Cost_Centers API documentation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cost_center_id` | `str \| None` | `None` |  |
| `cost_center_wid` | `str \| None` | `None` |  |
| `cost_center_name` | `str \| None` | `None` |  |
| `cost_center_code` | `str \| None` | `None` |  |
| `organization_id` | `str \| None` | `None` |  |
| `organization_name` | `str \| None` | `None` |  |
| `organization_code` | `str \| None` | `None` |  |
| `include_organization_code_in_name` | `bool \| str \| None` | `None` |  |
| `organization_active` | `bool \| str \| None` | `None` |  |
| `organization_visibility` | `str \| None` | `None` |  |
| `external_url` | `str \| None` | `None` |  |
| `organization_type` | `str \| None` | `None` |  |
| `organization_type_id` | `str \| None` | `None` |  |
| `organization_subtype` | `str \| None` | `None` |  |
| `organization_subtype_id` | `str \| None` | `None` |  |
| `effective_date` | `str \| None` | `None` |  |
| `availability_date` | `str \| None` | `None` |  |
| `last_updated_datetime` | `str \| None` | `None` |  |
| `inactive_date` | `str \| None` | `None` |  |
| `inactive` | `bool \| str \| None` | `None` |  |
| `container_organization_id` | `str \| None` | `None` |  |
| `container_organization_name` | `str \| None` | `None` |  |
| `container_organization_wid` | `str \| None` | `None` |  |
| `worktags` | `list[str] \| None` |  |  |
| `integration_ids` | `list[str] \| None` |  |  |
| `external_integration_id` | `str \| None` | `None` |  |
| `manager_reference` | `str \| None` | `None` |  |
| `manager_name` | `str \| None` | `None` |  |
| `manager_id` | `str \| None` | `None` |  |
| `hierarchy_data` | `dict \| None` | `None` |  |
| `superior_organization_id` | `str \| None` | `None` |  |
| `superior_organization_name` | `str \| None` | `None` |  |
| `budget_reference` | `str \| None` | `None` |  |
| `cost_center_type` | `str \| None` | `None` |  |
| `org_parent_organization_id` | `str \| None` | `None` |  |
| `org_parent_organization_name` | `str \| None` | `None` |  |
| `org_parent_organization_type` | `str \| None` | `None` |  |
| `org_roles` | `list[str] \| None` | `None` |  |
| `org_external_ids` | `list[str] \| None` | `None` |  |
| `org_last_updated` | `str \| None` | `None` |  |
| `org_hierarchy_chain` | `str \| None` | `None` |  |

### Method `CostCenter.parse_boolean_fields`

Convert boolean-like values to proper booleans.

`parse_boolean_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `CostCenter.parse_list_fields`

Ensure list fields are properly parsed.

`parse_list_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `CostCenter.parse_date_fields`

Convert date objects to string format.

`parse_date_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Class `CostCenter.Config`
