# parrot_tools.interfaces.workday.models.job_posting_site

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/models/job_posting_site.py)

## Class `JobPostingSite`

Job Posting Site model based on Workday Get_Job_Posting_Sites API.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `job_posting_site_id` | `Optional[str]` | `None` |  |
| `job_posting_site_wid` | `Optional[str]` | `None` |  |
| `job_posting_site_name` | `Optional[str]` | `None` |  |
| `site_type` | `Optional[str]` | `None` |  |
| `site_type_id` | `Optional[str]` | `None` |  |
| `external_url` | `Optional[str]` | `None` |  |
| `site_url` | `Optional[str]` | `None` |  |
| `description` | `Optional[str]` | `None` |  |
| `instructions` | `Optional[str]` | `None` |  |
| `is_active` | `Optional[Union[bool, str]]` | `None` |  |
| `is_internal` | `Optional[Union[bool, str]]` | `None` |  |
| `is_external` | `Optional[Union[bool, str]]` | `None` |  |
| `display_order` | `Optional[int]` | `None` |  |
| `priority` | `Optional[int]` | `None` |  |
| `integration_ids` | `Optional[List[str]]` |  |  |
| `external_integration_id` | `Optional[str]` | `None` |  |
| `created_date` | `Optional[str]` | `None` |  |
| `last_updated_date` | `Optional[str]` | `None` |  |

### Method `JobPostingSite.parse_boolean_fields`

Convert boolean-like values to proper booleans.

`parse_boolean_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `JobPostingSite.parse_list_fields`

Ensure list fields are properly parsed.

`parse_list_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `JobPostingSite.parse_integer_fields`

Convert integer-like values to proper integers.

`parse_integer_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `JobPostingSite.parse_date_fields`

Convert date objects to string format.

`parse_date_fields(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Class `JobPostingSite.Config`
