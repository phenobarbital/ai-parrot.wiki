# parrot_tools.aws.securityhub

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/aws/securityhub.py)

AWS SecurityHub Toolkit for AI-Parrot.

Provides inspection of SecurityHub findings, failed standards, and security scores.

## Alias `AbstractToolkit`

Re-exported from [`parrot_tools.toolkit.AbstractToolkit`](ref:parrot_tools.toolkit).

## Class `GetFindingsInput`

Input for getting SecurityHub findings.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` |  | Maximum number of findings to return |
| `severity` | `str` |  | Severity filter: CRITICAL, HIGH, MEDIUM, LOW, INFORMATIONAL, or ALL |
| `search_term` | `Optional[str]` |  | Search term to filter findings by title or description |

## Class `GetSecurityScoreInput`

Input for getting the account security score.

## Class `ListFailedStandardsInput`

Input for listing failed security standards.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` |  | Maximum number of failed standards |

## Class `SecurityHubToolkit`

Toolkit for inspecting AWS SecurityHub findings and compliance.

Available Operations:
- aws_securityhub_get_findings: Get findings with optional filters
- aws_securityhub_list_failed_standards: List failed security standards
- aws_securityhub_get_security_score: Get account security score

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aws_id` | `str` | `'default'` |  |
| `region_name` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `SecurityHubToolkit.aws_securityhub_get_findings`

Get findings from AWS SecurityHub.

`aws_securityhub_get_findings(limit: int = 20, severity: str = 'ALL', search_term: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `20` |  |
| `severity` | `str` | `'ALL'` |  |
| `search_term` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `SecurityHubToolkit.aws_securityhub_list_failed_standards`

List failed security standards from SecurityHub.

`aws_securityhub_list_failed_standards(limit: int = 20) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `20` |  |

Returns: `Dict[str, Any]`

### Method `SecurityHubToolkit.aws_securityhub_get_security_score`

Get the overall security score for the AWS account.

`aws_securityhub_get_security_score() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Alias `tool_schema`

Re-exported from [`parrot_tools.decorators.tool_schema`](ref:parrot_tools.decorators).
