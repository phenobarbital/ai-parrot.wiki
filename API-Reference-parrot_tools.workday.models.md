# parrot_tools.workday.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/workday/models.py)

Workday Response Models and Structured Output Parser

Provides clean Pydantic models for Workday objects with:
1. Default models per object type (Worker, Organization, etc.)
2. Support for custom output formats
3. Automatic parsing from verbose Zeep responses

## Class `Address`

Physical address.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `formatted_address` | `Optional[str]` | `None` | Complete formatted address |
| `address_line_1` | `Optional[str]` | `None` |  |
| `address_line_2` | `Optional[str]` | `None` |  |
| `city` | `Optional[str]` | `None` |  |
| `region` | `Optional[str]` | `None` | State/Province |
| `postal_code` | `Optional[str]` | `None` |  |
| `country` | `Optional[str]` | `None` |  |
| `type` | `Optional[str]` | `None` | Address type (Work, Home, etc.) |

## Class `Compensation`

Compensation information.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `base_pay` | `Optional[float]` | `None` |  |
| `currency` | `Optional[str]` | `'USD'` |  |
| `pay_frequency` | `Optional[str]` | `None` | Annual, Monthly, etc. |
| `effective_date` | `Optional[date]` | `None` |  |

## Class `ContactModel`

Clean Contact model - Default output for contact information.

Simplified representation of a worker's contact details.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_id` | `str` |  | Worker ID |
| `primary_email` | `Optional[str]` | `None` |  |
| `work_email` | `Optional[str]` | `None` |  |
| `personal_email` | `Optional[str]` | `None` |  |
| `emails` | `List[EmailAddress]` |  | All email addresses |
| `primary_phone` | `Optional[str]` | `None` |  |
| `work_phone` | `Optional[str]` | `None` |  |
| `mobile_phone` | `Optional[str]` | `None` |  |
| `phones` | `List[PhoneNumber]` |  | All phone numbers |
| `primary_address` | `Optional[Address]` | `None` |  |
| `work_address` | `Optional[Address]` | `None` |  |
| `home_address` | `Optional[Address]` | `None` |  |
| `addresses` | `List[Address]` |  | All addresses |
| `instant_messengers` | `List[Dict[str, str]]` |  | IM handles |
| `social_networks` | `List[Dict[str, str]]` |  | Social media |

### Class `ContactModel.Config`

## Class `EmailAddress`

Email address with metadata.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `email` | `str` |  | Email address |
| `type` | `Optional[str]` | `None` | Email type (Work, Home, etc.) |
| `primary` | `bool` | `False` | Is primary email |
| `public` | `bool` | `True` | Is public |

## Class `JobProfile`

Job profile information.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  | Job profile ID |
| `name` | `str` |  | Job profile name |
| `job_family` | `Optional[str]` | `None` |  |
| `management_level` | `Optional[str]` | `None` |  |

## Class `Manager`

Manager reference.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_id` | `str` |  | Manager's worker ID |
| `name` | `str` |  | Manager's name |
| `email` | `Optional[str]` | `None` |  |

## Class `OrganizationModel`

Clean Organization model.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `org_id` | `str` |  | Organization ID |
| `name` | `str` |  | Organization name |
| `type` | `Optional[str]` | `None` | Org type (Cost Center, Department, etc.) |
| `manager` | `Optional[Manager]` | `None` |  |
| `parent_org` | `Optional[str]` | `None` | Parent org name |
| `superior_org` | `Optional[str]` | `None` |  |
| `is_active` | `bool` | `True` |  |

## Class `PhoneNumber`

Phone number with metadata.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `phone` | `str` |  | Phone number |
| `type` | `Optional[str]` | `None` | Phone type (Work, Mobile, etc.) |
| `primary` | `bool` | `False` | Is primary phone |
| `country_code` | `Optional[str]` | `None` | Country code |

## Class `Position`

Worker position information.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `position_id` | `str` |  | Position ID |
| `business_title` | `str` |  | Job title |
| `job_profile` | `Optional[JobProfile]` | `None` |  |
| `time_type` | `Optional[str]` | `None` | Full-time, Part-time, etc. |
| `location` | `Optional[str]` | `None` |  |
| `hire_date` | `Optional[date]` | `None` |  |
| `start_date` | `Optional[date]` | `None` |  |

## Attribute `T`

## Class `TimeOffBalance`

Individual time off balance for a specific time off type.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `time_off_type` | `str` |  | Time off type name (e.g., 'Vacation', 'Sick', 'PTO') |
| `time_off_type_id` | `Optional[str]` | `None` | Time off type ID |
| `balance` | `float` |  | Current balance in hours or days |
| `balance_unit` | `str` | `'Hours'` | Unit of measurement (Hours, Days) |
| `scheduled` | `Optional[float]` | `None` | Scheduled/pending time off |
| `available` | `Optional[float]` | `None` | Available balance (balance - scheduled) |
| `accrued_ytd` | `Optional[float]` | `None` | Accrued year-to-date |
| `used_ytd` | `Optional[float]` | `None` | Used year-to-date |
| `carryover` | `Optional[float]` | `None` | Carried over from previous period |
| `carryover_limit` | `Optional[float]` | `None` | Maximum carryover allowed |
| `as_of_date` | `Optional[date]` | `None` | Balance as of this date |
| `plan_year_start` | `Optional[date]` | `None` | Plan year start date |
| `plan_year_end` | `Optional[date]` | `None` | Plan year end date |

## Class `TimeOffBalanceModel`

Clean Time Off Balance model - Default output for time off information.

Provides structured view of a worker's time off balances across all types.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_id` | `str` |  | Worker ID |
| `as_of_date` | `date` |  | Date these balances are calculated as of |
| `balances` | `List[TimeOffBalance]` |  | List of time off balances by type |
| `vacation_balance` | `Optional[float]` | `None` | Vacation/PTO balance if available |
| `sick_balance` | `Optional[float]` | `None` | Sick leave balance if available |
| `personal_balance` | `Optional[float]` | `None` | Personal time balance if available |
| `total_available_hours` | `Optional[float]` | `None` | Total available time off across all types |

### Class `TimeOffBalanceModel.Config`

## Class `WorkdayReference`

Standard Workday reference object.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  | Primary identifier |
| `id_type` | `Optional[str]` | `None` | Type of identifier |
| `descriptor` | `Optional[str]` | `None` | Human-readable name |

## Class `WorkdayResponseParser`

Parser that transforms verbose Zeep responses into clean Pydantic models.

Supports:
- Default models per object type
- Custom output formats via output_format parameter
- Graceful handling of missing fields

### Method `WorkdayResponseParser.parse_worker_response`

Parse a worker response into a structured model.

`parse_worker_response(response: Any, output_format: Optional[Type[T]] = None) -> Union[WorkerModel, T]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | Raw Zeep response object (Get_Workers_Response) |
| `output_format` | `Optional[Type[T]]` | `None` | Optional custom Pydantic model. If None, uses WorkerModel. |

Returns: `Union[WorkerModel, T]` — Parsed worker as specified model type

### Method `WorkdayResponseParser.parse_workers_response`

Parse multiple workers from Get_Workers response.

`parse_workers_response(response: Any, output_format: Optional[Type[T]] = None) -> List[Union[WorkerModel, T]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | Raw Zeep Get_Workers response |
| `output_format` | `Optional[Type[T]]` | `None` | Optional custom model for each worker |

Returns: `List[Union[WorkerModel, T]]` — List of parsed workers

### Method `WorkdayResponseParser.parse_contact_response`

Parse contact information from Get_Workers response.

`parse_contact_response(response: Any, worker_id: str, output_format: Optional[Type[T]] = None) -> Union[ContactModel, T]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | Raw Zeep Get_Workers response |
| `worker_id` | `str` |  | Worker ID for reference |
| `output_format` | `Optional[Type[T]]` | `None` | Optional custom model. Defaults to ContactModel. |

Returns: `Union[ContactModel, T]` — Parsed contact information

### Method `WorkdayResponseParser.parse_time_off_balance_response`

Parse time off balance information from Get_Workers response.

`parse_time_off_balance_response(response: Any, worker_id: str, output_format: Optional[Type[T]] = None) -> Union[TimeOffBalanceModel, T]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | Raw Zeep Get_Workers response |
| `worker_id` | `str` |  | Worker ID for reference |
| `output_format` | `Optional[Type[T]]` | `None` | Optional custom model. Defaults to TimeOffBalanceModel. |

Returns: `Union[TimeOffBalanceModel, T]` — Parsed time off balance information

### Method `WorkdayResponseParser.parse_time_off_plan_balances_response`

Parse Get_Time_Off_Plan_Balances response from Absence Management API.

This parser handles the response from the dedicated Absence Management
API which has a different structure than Get_Workers.

`parse_time_off_plan_balances_response(response: Any, worker_id: str, output_format: Optional[Type[T]] = None) -> Union[TimeOffBalanceModel, T]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | Raw Zeep Get_Time_Off_Plan_Balances response |
| `worker_id` | `str` |  | Worker ID for reference |
| `output_format` | `Optional[Type[T]]` | `None` | Optional custom model. Defaults to TimeOffBalanceModel. |

Returns: `Union[TimeOffBalanceModel, T]` — Parsed time off balance information

## Class `WorkerModel`

Clean, structured Worker model - Default output format.

This is a simplified, usable representation of a Workday worker
instead of the deeply nested SOAP response.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_id` | `str` |  | Primary worker ID |
| `employee_id` | `Optional[str]` | `None` | Employee ID if applicable |
| `first_name` | `str` |  |  |
| `last_name` | `str` |  |  |
| `preferred_name` | `Optional[str]` | `None` |  |
| `full_name` | `str` |  | Formatted full name |
| `primary_email` | `Optional[str]` | `None` |  |
| `personal_email` | `Optional[str]` | `None` | Personal/HOME email |
| `corporate_email` | `Optional[str]` | `None` | Corporate/WORK email |
| `emails` | `List[EmailAddress]` |  |  |
| `primary_phone` | `Optional[str]` | `None` |  |
| `phones` | `List[PhoneNumber]` |  |  |
| `addresses` | `List[Address]` |  |  |
| `is_active` | `bool` | `True` |  |
| `hire_date` | `Optional[date]` | `None` |  |
| `termination_date` | `Optional[date]` | `None` |  |
| `business_title` | `Optional[str]` | `None` | Job title |
| `job_profile` | `Optional[JobProfile]` | `None` |  |
| `location` | `Optional[str]` | `None` |  |
| `time_type` | `Optional[str]` | `None` | Full-time, Part-time |
| `manager` | `Optional[Manager]` | `None` |  |
| `organizations` | `List[str]` |  | Org names |
| `compensation` | `Optional[Compensation]` | `None` |  |

### Class `WorkerModel.Config`
