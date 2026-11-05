# parrot_tools.interfaces.workday.models.location

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/models/location.py)

## Class `Location`

Pydantic model for a Workday location record.
`raw_data` holds the full SOAP response dict for any extra fields.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `location_id` | `Optional[str]` | `None` |  |
| `location_name` | `Optional[str]` | `None` |  |
| `effective_date` | `Optional[date]` | `None` |  |
| `inactive` | `Optional[bool]` | `None` |  |
| `location_type` | `Optional[str]` | `None` |  |
| `location_usage` | `Optional[List[str]]` | `None` |  |
| `location_attributes` | `Optional[List[str]]` | `None` |  |
| `superior_location_id` | `Optional[str]` | `None` |  |
| `superior_location_name` | `Optional[str]` | `None` |  |
| `latitude` | `Optional[float]` | `None` |  |
| `longitude` | `Optional[float]` | `None` |  |
| `altitude` | `Optional[float]` | `None` |  |
| `allow_duplicate_coordinates` | `Optional[bool]` | `None` |  |
| `formatted_address` | `Optional[str]` | `None` |  |
| `address_line_1` | `Optional[str]` | `None` |  |
| `municipality` | `Optional[str]` | `None` |  |
| `postal_code` | `Optional[str]` | `None` |  |
| `country` | `Optional[str]` | `None` |  |
| `country_region` | `Optional[str]` | `None` |  |
| `time_profile` | `Optional[str]` | `None` |  |
| `locale` | `Optional[str]` | `None` |  |
| `user_language` | `Optional[str]` | `None` |  |
| `time_zone` | `Optional[str]` | `None` |  |
| `currency` | `Optional[str]` | `None` |  |
| `trade_name` | `Optional[str]` | `None` |  |
| `worksite_id` | `Optional[str]` | `None` |  |
| `default_job_posting_location` | `Optional[str]` | `None` |  |
| `location_hierarchy` | `Optional[List[str]]` | `None` |  |
| `raw_data` | `Dict[str, Any]` |  |  |

### Class `Location.Config`
