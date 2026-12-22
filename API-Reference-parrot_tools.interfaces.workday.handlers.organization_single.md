# parrot_tools.interfaces.workday.handlers.organization_single

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/organization_single.py)

Get_Organization operation handler.

This module handles the Get_Organization operation which retrieves
a specific organization by its ID (singular, not plural).

## Class `GetOrganization`

Handler for Get_Organization operation.

Retrieves a specific organization by its ID.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `Client` |  |  |
| `**kwargs` |  | `{}` |  |

### Method `GetOrganization.execute`

Execute Get_Organization operation to retrieve a specific organization.

`execute(organization_id: str, organization_id_type: str = 'Organization_Reference_ID', **kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_id` | `str` |  | The ID of the organization to retrieve |
| `organization_id_type` | `str` | `'Organization_Reference_ID'` | The type of ID (Organization_Reference_ID, WID, etc.) |
| `**kwargs` |  | `{}` | Additional parameters |

Returns: `pd.DataFrame` — pandas DataFrame containing the organization data

### Method `GetOrganization.get_organization_by_wid`

Get organization by WID.

`get_organization_by_wid(wid: str, **kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wid` | `str` |  | The WID of the organization |
| `**kwargs` |  | `{}` | Additional parameters |

Returns: `pd.DataFrame` — pandas DataFrame containing the organization data

### Method `GetOrganization.get_organization_by_reference_id`

Get organization by Organization_Reference_ID.

`get_organization_by_reference_id(reference_id: str, **kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reference_id` | `str` |  | The Organization_Reference_ID |
| `**kwargs` |  | `{}` | Additional parameters |

Returns: `pd.DataFrame` — pandas DataFrame containing the organization data

### Method `GetOrganization.get_organization_by_custom_id`

Get organization by Custom_Organization_Reference_ID.

`get_organization_by_custom_id(custom_id: str, **kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `custom_id` | `str` |  | The Custom_Organization_Reference_ID |
| `**kwargs` |  | `{}` | Additional parameters |

Returns: `pd.DataFrame` — pandas DataFrame containing the organization data

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).

## Attribute `logger`

## Alias `parse_organization_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.organization_parsers.parse_organization_data`](API-Reference-parrot_tools.interfaces.workday.parsers.organization_parsers).
