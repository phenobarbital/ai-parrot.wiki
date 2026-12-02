# parrot_tools.interfaces.workday.parsers.organization_parsers

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/parsers/organization_parsers.py)

## Alias `Organization`

Re-exported from [`parrot_tools.interfaces.workday.models.organizations.Organization`](API-Reference-parrot_tools.interfaces.workday.models.organizations).

## Attribute `logger`

## Function `parse_organization_data`

Parse organization data from Workday SOAP response.

:param org_data: Raw organization data from Workday
:return: Parsed Organization model

`parse_organization_data(org_data: Union[Dict[str, Any], OrderedDict]) -> Organization`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `org_data` | `Union[Dict[str, Any], OrderedDict]` |  |  |

Returns: `Organization`

## Function `parse_organizations_response`

Parse the complete organizations response from Workday.

:param response_data: Raw response data from Workday
:return: List of parsed Organization models

`parse_organizations_response(response_data: Dict[str, Any]) -> List[Organization]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response_data` | `Dict[str, Any]` |  |  |

Returns: `List[Organization]`

## Alias `safe_serialize`

Re-exported from [`parrot_tools.interfaces.workday.utils.safe_serialize`](API-Reference-parrot_tools.interfaces.workday.utils).
