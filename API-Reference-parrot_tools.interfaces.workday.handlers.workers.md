# parrot_tools.interfaces.workday.handlers.workers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/workers.py)

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).

## Alias `Worker`

Re-exported from [`parrot_tools.interfaces.workday.models.Worker`](API-Reference-parrot_tools.interfaces.workday.models).

## Class `WorkerType`

Handler for the Workday Get_Workers operation, batching pages
so that no more than `max_parallel` requests run concurrently.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `Any` |  |  |
| `max_retries` | `int` | `5` |  |
| `retry_delay` | `float` | `0.2` |  |

### Method `WorkerType.execute`

Execute the Get_Workers operation and return a pandas DataFrame.

If `worker_id` is provided, fetches only that one; otherwise
fetches all pages in batches of at most `max_parallel` concurrent requests.

`execute(**kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Returns: `pd.DataFrame`

## Alias `parse_benefits_and_roles`

Re-exported from [`parrot_tools.interfaces.workday.parsers.parse_benefits_and_roles`](API-Reference-parrot_tools.interfaces.workday.parsers).

## Alias `parse_business_site`

Re-exported from [`parrot_tools.interfaces.workday.parsers.parse_business_site`](API-Reference-parrot_tools.interfaces.workday.parsers).

## Alias `parse_compensation_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.parse_compensation_data`](API-Reference-parrot_tools.interfaces.workday.parsers).

## Alias `parse_contact_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.parse_contact_data`](API-Reference-parrot_tools.interfaces.workday.parsers).

## Alias `parse_employment_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.parse_employment_data`](API-Reference-parrot_tools.interfaces.workday.parsers).

## Alias `parse_identification_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.parse_identification_data`](API-Reference-parrot_tools.interfaces.workday.parsers).

## Alias `parse_international_assignment_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.parse_international_assignment_data`](API-Reference-parrot_tools.interfaces.workday.parsers).

## Alias `parse_management_chain_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.parse_management_chain_data`](API-Reference-parrot_tools.interfaces.workday.parsers).

## Alias `parse_payroll_and_tax_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.parse_payroll_and_tax_data`](API-Reference-parrot_tools.interfaces.workday.parsers).

## Alias `parse_personal_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.parse_personal_data`](API-Reference-parrot_tools.interfaces.workday.parsers).

## Alias `parse_position_management_chain_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.parse_position_management_chain_data`](API-Reference-parrot_tools.interfaces.workday.parsers).

## Alias `parse_position_organizations`

Re-exported from [`parrot_tools.interfaces.workday.parsers.parse_position_organizations`](API-Reference-parrot_tools.interfaces.workday.parsers).

## Alias `parse_worker_organization_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.parse_worker_organization_data`](API-Reference-parrot_tools.interfaces.workday.parsers).

## Alias `parse_worker_reference`

Re-exported from [`parrot_tools.interfaces.workday.parsers.parse_worker_reference`](API-Reference-parrot_tools.interfaces.workday.parsers).

## Alias `parse_worker_status`

Re-exported from [`parrot_tools.interfaces.workday.parsers.parse_worker_status`](API-Reference-parrot_tools.interfaces.workday.parsers).

## Alias `safe_serialize`

Re-exported from [`parrot_tools.interfaces.workday.utils.safe_serialize`](API-Reference-parrot_tools.interfaces.workday.utils).
