# parrot_tools.security.scoutsuite.parser

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/security/scoutsuite/parser.py)

Parser for ScoutSuite security findings.

## Alias `BaseParser`

Re-exported from [`parrot_tools.security.base_parser.BaseParser`](API-Reference-parrot_tools.security.base_parser).

## Alias `FindingSource`

Re-exported from [`parrot_tools.security.models.FindingSource`](API-Reference-parrot_tools.security.models).

## Alias `ScanResult`

Re-exported from [`parrot_tools.security.models.ScanResult`](API-Reference-parrot_tools.security.models).

## Alias `ScanSummary`

Re-exported from [`parrot_tools.security.models.ScanSummary`](API-Reference-parrot_tools.security.models).

## Class `ScoutSuiteParser`

Parses ScoutSuite JSON output into unified SecurityFinding models.

### Method `ScoutSuiteParser.normalize_finding`

Convert a single raw ScoutSuite finding into a SecurityFinding.

`normalize_finding(raw_finding: dict) -> SecurityFinding`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw_finding` | `dict` |  | Dictionary with keys from ScoutSuite output. |

Returns: `SecurityFinding` — Normalized SecurityFinding instance.

### Method `ScoutSuiteParser.parse`

Parse ScoutSuite JSON output string.

`parse(output: str) -> ScanResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `output` | `str` |  |  |

Returns: `ScanResult`

### Method `ScoutSuiteParser.parse_dict`

Parse loaded ScoutSuite JSON dictionary.

`parse_dict(data: dict[str, Any]) -> ScanResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `dict[str, Any]` |  |  |

Returns: `ScanResult`

## Alias `SecurityFinding`

Re-exported from [`parrot_tools.security.models.SecurityFinding`](API-Reference-parrot_tools.security.models).

## Alias `SeverityLevel`

Re-exported from [`parrot_tools.security.models.SeverityLevel`](API-Reference-parrot_tools.security.models).
