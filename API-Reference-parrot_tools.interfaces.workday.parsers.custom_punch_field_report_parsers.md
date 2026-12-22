# parrot_tools.interfaces.workday.parsers.custom_punch_field_report_parsers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/parsers/custom_punch_field_report_parsers.py)

Parsers for Workday Custom Punch - Field Report.

This module provides parsing functions to extract all fields from the SOAP response.

## Function `parse_custom_punch_field_report_data`

Parse the raw Custom Punch - Field Report data from SOAP response.

`parse_custom_punch_field_report_data(raw_data: List[Dict[str, Any]]) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw_data` | `List[Dict[str, Any]]` |  | List of Report_Entry dictionaries from the SOAP response |

Returns: `List[Dict[str, Any]]` — List of parsed custom punch field report entry dictionaries
