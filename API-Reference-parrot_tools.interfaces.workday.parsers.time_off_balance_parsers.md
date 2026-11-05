# parrot_tools.interfaces.workday.parsers.time_off_balance_parsers

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/parsers/time_off_balance_parsers.py)

## Function `parse_time_off_balance_data`

Parse time off plan balance data from the SOAP response.

Note: The structure is:
- Time_Off_Plan_Balance (one per worker)
  - Employee_Reference (worker info)
  - Time_Off_Plan_Balance_Data
    - Time_Off_Plan_Balance_Record[] (array of plans)

Returns a list of parsed records (one per plan).

`parse_time_off_balance_data(balance_data: Dict[str, Any]) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `balance_data` | `Dict[str, Any]` |  |  |

Returns: `List[Dict[str, Any]]`
