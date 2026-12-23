# parrot_tools.interfaces.workday.handlers.time_requests

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/time_requests.py)

## Alias `TimeRequest`

Re-exported from [`parrot_tools.interfaces.workday.models.time_request.TimeRequest`](API-Reference-parrot_tools.interfaces.workday.models.time_request).

## Class `TimeRequestType`

Handles Get_Time_Requests operation for Workday Time Tracking API.

### Method `TimeRequestType.execute`

Execute the Get_Time_Requests operation.

`execute(**kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Returns: `pd.DataFrame`

### Method `TimeRequestType.get_time_request_by_id`

Get a specific time request by ID.

`get_time_request_by_id(time_request_id: str) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `time_request_id` | `str` |  |  |

Returns: `pd.DataFrame`

### Method `TimeRequestType.get_time_requests_by_worker`

Get time requests for a specific worker within an optional date range.

`get_time_requests_by_worker(worker_id: str, start_date: Optional[date] = None, end_date: Optional[date] = None) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_id` | `str` |  |  |
| `start_date` | `Optional[date]` | `None` |  |
| `end_date` | `Optional[date]` | `None` |  |

Returns: `pd.DataFrame`

### Method `TimeRequestType.get_time_requests_by_organization`

Get time requests for a specific organization within an optional date range.

`get_time_requests_by_organization(supervisory_organization_id: str, start_date: Optional[date] = None, end_date: Optional[date] = None) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `supervisory_organization_id` | `str` |  |  |
| `start_date` | `Optional[date]` | `None` |  |
| `end_date` | `Optional[date]` | `None` |  |

Returns: `pd.DataFrame`

### Method `TimeRequestType.get_time_requests_by_date_range`

Get all time requests within a date range.

`get_time_requests_by_date_range(start_date: date, end_date: date) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `start_date` | `date` |  |  |
| `end_date` | `date` |  |  |

Returns: `pd.DataFrame`

### Method `TimeRequestType.safe_serialize`

Safely serialize the DataFrame for JSON output.

`safe_serialize(df: pd.DataFrame) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` |  |  |

Returns: `pd.DataFrame`

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).

## Alias `parse_time_request_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.time_request_parsers.parse_time_request_data`](API-Reference-parrot_tools.interfaces.workday.parsers.time_request_parsers).
