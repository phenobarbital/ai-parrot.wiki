# parrot_tools.interfaces.workday.handlers.recruiting_agency_users

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/recruiting_agency_users.py)

Handler for the Workday Get_Recruiting_Agency_Users operation.
Uses serialize_object for dynamic field mapping.

## Class `RecruitingAgencyUsersType`

Handler for Get_Recruiting_Agency_Users operation from Recruiting API.

Uses serialize_object to dynamically map all fields from SOAP response without
requiring manual parsers. All fields are preserved in the DataFrame.

### Method `RecruitingAgencyUsersType.execute`

Execute Get_Recruiting_Agency_Users operation.

Supported parameters:
- recruiting_agency_user_id: Specific user ID to fetch
- recruiting_agency_user_id_type: Type of ID (default: "Recruiting_Agency_User_ID")
- flatten_response: Whether to flatten nested dicts (default: True)

`execute(**kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Returns: `pd.DataFrame`

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).

## Alias `safe_serialize`

Re-exported from [`parrot_tools.interfaces.workday.utils.safe_serialize`](API-Reference-parrot_tools.interfaces.workday.utils).
