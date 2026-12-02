# parrot_tools.security.prowler.parser

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/security/prowler/parser.py)

Prowler output parser.

Parses Prowler's JSON-OCSF output into unified SecurityFinding and ScanResult models.
Supports both JSON array and newline-delimited JSON (NDJSON) formats.

## Alias `BaseParser`

Re-exported from [`parrot_tools.security.base_parser.BaseParser`](API-Reference-parrot_tools.security.base_parser).

## Alias `CloudProvider`

Re-exported from [`parrot_tools.security.models.CloudProvider`](API-Reference-parrot_tools.security.models).

## Alias `FindingSource`

Re-exported from [`parrot_tools.security.models.FindingSource`](API-Reference-parrot_tools.security.models).

## Class `ProwlerParser`

Parser for Prowler JSON-OCSF output.

Normalizes Prowler findings into unified SecurityFinding format,
enabling cross-tool aggregation with Trivy and Checkov.

Supported formats:
- JSON array: [{"finding_info": ...}, ...]
- NDJSON: {"finding_info": ...}\n{"finding_info": ...}

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `SEVERITY_MAP` | `dict[str, SeverityLevel]` |  |
| `PROVIDER_MAP` | `dict[str, CloudProvider]` |  |

### Method `ProwlerParser.parse`

Parse raw Prowler output into a ScanResult.

Handles both JSON array and NDJSON formats.

`parse(raw_output: str) -> ScanResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw_output` | `str` |  | Raw string output from Prowler (JSON-OCSF format). |

Returns: `ScanResult` — ScanResult with normalized findings and summary.

### Method `ProwlerParser.normalize_finding`

Convert a Prowler OCSF finding to unified SecurityFinding.

`normalize_finding(raw_finding: dict) -> SecurityFinding`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw_finding` | `dict` |  | Dictionary from Prowler JSON-OCSF output. |

Returns: `SecurityFinding` — Normalized SecurityFinding instance.

## Alias `ScanResult`

Re-exported from [`parrot_tools.security.models.ScanResult`](API-Reference-parrot_tools.security.models).

## Alias `ScanSummary`

Re-exported from [`parrot_tools.security.models.ScanSummary`](API-Reference-parrot_tools.security.models).

## Alias `SecurityFinding`

Re-exported from [`parrot_tools.security.models.SecurityFinding`](API-Reference-parrot_tools.security.models).

## Alias `SeverityLevel`

Re-exported from [`parrot_tools.security.models.SeverityLevel`](API-Reference-parrot_tools.security.models).
