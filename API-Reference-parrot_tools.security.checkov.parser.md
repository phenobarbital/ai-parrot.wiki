# parrot_tools.security.checkov.parser

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/security/checkov/parser.py)

Checkov output parser.

Parses Checkov's JSON output (IaC misconfigurations) into unified
SecurityFinding and ScanResult models.

## Alias `BaseParser`

Re-exported from [`parrot_tools.security.base_parser.BaseParser`](API-Reference-parrot_tools.security.base_parser).

## Class `CheckovParser`

Parser for Checkov JSON output.

Normalizes Checkov findings from IaC scans into the unified SecurityFinding
format, enabling cross-tool aggregation with Prowler and Trivy.

Checkov scans Terraform, CloudFormation, Kubernetes, Helm, Dockerfiles,
and many other IaC formats.

### Method `CheckovParser.parse`

Parse raw Checkov JSON output into a ScanResult.

Handles Checkov's JSON format with passed_checks, failed_checks,
and skipped_checks arrays.

`parse(raw_output: str) -> ScanResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw_output` | `str` |  | Raw JSON string from Checkov scan. |

Returns: `ScanResult` — ScanResult with normalized findings and summary.

### Method `CheckovParser.normalize_finding`

Normalize a Checkov check finding.

`normalize_finding(raw_check: dict, passed: Optional[bool] = None, check_type: str = 'unknown') -> SecurityFinding`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw_check` | `dict` |  | Check dictionary from Checkov output. |
| `passed` | `Optional[bool]` | `None` | True for passed, False for failed, None for skipped. |
| `check_type` | `str` | `'unknown'` | Framework type (terraform, cloudformation, etc.) |

Returns: `SecurityFinding` — Normalized SecurityFinding.

## Alias `CloudProvider`

Re-exported from [`parrot_tools.security.models.CloudProvider`](API-Reference-parrot_tools.security.models).

## Alias `FindingSource`

Re-exported from [`parrot_tools.security.models.FindingSource`](API-Reference-parrot_tools.security.models).

## Alias `ScanResult`

Re-exported from [`parrot_tools.security.models.ScanResult`](API-Reference-parrot_tools.security.models).

## Alias `ScanSummary`

Re-exported from [`parrot_tools.security.models.ScanSummary`](API-Reference-parrot_tools.security.models).

## Alias `SecurityFinding`

Re-exported from [`parrot_tools.security.models.SecurityFinding`](API-Reference-parrot_tools.security.models).

## Alias `SeverityLevel`

Re-exported from [`parrot_tools.security.models.SeverityLevel`](API-Reference-parrot_tools.security.models).
