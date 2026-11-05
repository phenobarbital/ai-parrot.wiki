# parrot_tools.interfaces.workday.models.organizations

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/models/organizations.py)

## Class `Organization`

Complete organization model based on actual Workday payload.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_id` | `str \| None` | `None` |  |
| `organization_name` | `str \| None` | `None` |  |
| `organization_code` | `str \| None` | `None` |  |
| `organization_type` | `str \| None` | `None` |  |
| `organization_subtype` | `str \| None` | `None` |  |
| `reference_id` | `str \| None` | `None` |  |
| `name` | `str \| None` | `None` |  |
| `description` | `str \| None` | `None` |  |
| `organization_code_data` | `str \| None` | `None` |  |
| `include_manager_in_name` | `bool \| str \| None` | `None` |  |
| `include_organization_code_in_name` | `bool \| str \| None` | `None` |  |
| `organization_type_id` | `str \| None` | `None` |  |
| `organization_subtype_id` | `str \| None` | `None` |  |
| `availability_date` | `str \| None` | `None` |  |
| `last_updated_datetime` | `str \| None` | `None` |  |
| `inactive_date` | `str \| None` | `None` |  |
| `inactive` | `bool \| str \| None` | `None` |  |
| `manager_reference` | `str \| None` | `None` |  |
| `manager_name` | `str \| None` | `None` |  |
| `manager_id` | `str \| None` | `None` |  |
| `parent_organization_id` | `str \| None` | `None` |  |
| `parent_organization_name` | `str \| None` | `None` |  |
| `hierarchy_level` | `str \| None` | `None` |  |
| `is_top_level` | `bool \| str \| None` | `None` |  |
| `staffing_model` | `str \| None` | `None` |  |
| `location_reference` | `str \| None` | `None` |  |
| `staffing_restrictions` | `list[str] \| None` | `None` |  |
| `available_for_hire` | `bool \| str \| None` | `None` |  |
| `hiring_freeze` | `bool \| str \| None` | `None` |  |
| `roles` | `list[str] \| None` | `None` |  |
| `external_ids` | `list[str] \| None` | `None` |  |
| `leadership_reference` | `list[str] \| None` | `None` |  |
| `organization_owner_reference` | `str \| None` | `None` |  |
| `organization_visibility_reference` | `str \| None` | `None` |  |
| `external_url_reference` | `str \| None` | `None` |  |

### Method `Organization.validate_boolean_fields`

`validate_boolean_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `Organization.validate_dates`

`validate_dates(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Class `Organization.Config`
