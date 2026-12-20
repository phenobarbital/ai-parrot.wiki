# parrot_tools.interfaces.workday.handlers.references

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/handlers/references.py)

## Class `ReferencesType`

Handler for the Workday ``Get_References`` operation (Integrations service).

Returns the full catalog of instances for a given Reference_ID_Type
(e.g. ``Time_Calculation_Tag_ID``, ``Cost_Center_Reference_ID``).

### Method `ReferencesType.execute`

`execute(**kwargs) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Returns: `pd.DataFrame`

## Alias `WorkdayReference`

Re-exported from [`parrot_tools.interfaces.workday.models.reference.WorkdayReference`](API-Reference-parrot_tools.interfaces.workday.models.reference).

## Alias `WorkdayTypeBase`

Re-exported from [`parrot_tools.interfaces.workday.handlers.base.WorkdayTypeBase`](API-Reference-parrot_tools.interfaces.workday.handlers.base).

## Alias `parse_reference_data`

Re-exported from [`parrot_tools.interfaces.workday.parsers.reference_parsers.parse_reference_data`](API-Reference-parrot_tools.interfaces.workday.parsers.reference_parsers).
