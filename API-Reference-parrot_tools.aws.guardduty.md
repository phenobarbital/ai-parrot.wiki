# parrot_tools.aws.guardduty

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/aws/guardduty.py)

AWS GuardDuty Toolkit for AI-Parrot.

Provides inspection of GuardDuty detectors, findings, IP sets, and threat intel sets.

## Alias `AbstractToolkit`

Re-exported from [`parrot_tools.toolkit.AbstractToolkit`](ref:parrot_tools.toolkit).

## Class `GetFindingDetailsInput`

Input for getting detailed finding information.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `detector_id` | `str` |  | GuardDuty detector ID |
| `finding_id` | `str` |  | Finding ID to retrieve |

## Class `GetFindingsStatisticsInput`

Input for getting finding statistics.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `detector_id` | `str` |  | GuardDuty detector ID |

## Class `GuardDutyToolkit`

Toolkit for inspecting AWS GuardDuty detectors and findings.

Available Operations:
- aws_guardduty_list_detectors: List GuardDuty detectors
- aws_guardduty_list_findings: List findings with optional severity filter
- aws_guardduty_get_finding_details: Get detailed finding info
- aws_guardduty_get_findings_statistics: Get findings statistics
- aws_guardduty_list_ip_sets: List trusted IP sets
- aws_guardduty_list_threat_intel_sets: List threat intelligence sets

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aws_id` | `str` | `'default'` |  |
| `region_name` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `GuardDutyToolkit.aws_guardduty_list_detectors`

List all GuardDuty detectors in the account.

`aws_guardduty_list_detectors(max_results: int = 50) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_results` | `int` | `50` |  |

Returns: `Dict[str, Any]`

### Method `GuardDutyToolkit.aws_guardduty_list_findings`

List GuardDuty findings for a detector.

`aws_guardduty_list_findings(detector_id: str, max_results: int = 50, severity: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `detector_id` | `str` |  |  |
| `max_results` | `int` | `50` |  |
| `severity` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `GuardDutyToolkit.aws_guardduty_get_finding_details`

Get detailed information about a specific GuardDuty finding.

`aws_guardduty_get_finding_details(detector_id: str, finding_id: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `detector_id` | `str` |  |  |
| `finding_id` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `GuardDutyToolkit.aws_guardduty_get_findings_statistics`

Get statistics for GuardDuty findings.

`aws_guardduty_get_findings_statistics(detector_id: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `detector_id` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `GuardDutyToolkit.aws_guardduty_list_ip_sets`

List trusted IP sets for a GuardDuty detector.

`aws_guardduty_list_ip_sets(detector_id: str, max_results: int = 50) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `detector_id` | `str` |  |  |
| `max_results` | `int` | `50` |  |

Returns: `Dict[str, Any]`

### Method `GuardDutyToolkit.aws_guardduty_list_threat_intel_sets`

List threat intelligence sets for a GuardDuty detector.

`aws_guardduty_list_threat_intel_sets(detector_id: str, max_results: int = 50) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `detector_id` | `str` |  |  |
| `max_results` | `int` | `50` |  |

Returns: `Dict[str, Any]`

## Class `ListDetectorsInput`

Input for listing GuardDuty detectors.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_results` | `int` |  | Maximum number of detectors to return |

## Class `ListFindingsInput`

Input for listing GuardDuty findings.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `detector_id` | `str` |  | GuardDuty detector ID |
| `max_results` | `int` |  | Maximum number of findings |
| `severity` | `Optional[str]` |  | Filter by severity: LOW, MEDIUM, HIGH |

## Class `ListIPSetsInput`

Input for listing GuardDuty IP sets.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `detector_id` | `str` |  | GuardDuty detector ID |
| `max_results` | `int` |  | Maximum number of IP sets |

## Class `ListThreatIntelSetsInput`

Input for listing GuardDuty threat intel sets.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `detector_id` | `str` |  | GuardDuty detector ID |
| `max_results` | `int` |  | Maximum number of threat intel sets |

## Alias `tool_schema`

Re-exported from [`parrot_tools.decorators.tool_schema`](ref:parrot_tools.decorators).
