# parrot_tools.security.trivy.parser

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/security/trivy/parser.py)

Trivy output parser.

Parses Trivy's JSON output (vulnerabilities, secrets, misconfigurations)
into unified SecurityFinding and ScanResult models.

## Alias `BaseParser`

Re-exported from [`parrot_tools.security.base_parser.BaseParser`](API-Reference-parrot_tools.security.base_parser).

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

## Class `TrivyParser`

Parser for Trivy JSON output.

Normalizes Trivy findings from vulnerability scans, secret detection,
and misconfiguration checks into the unified SecurityFinding format.

Supports:
- Container image vulnerabilities
- Filesystem and repository vulnerabilities
- Secret detection findings
- IaC misconfigurations (Dockerfile, Kubernetes, Terraform, etc.)

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `SEVERITY_MAP` | `dict[str, SeverityLevel]` |  |

### Method `TrivyParser.parse`

Parse raw Trivy JSON output into a ScanResult.

Handles multiple result types (vulnerabilities, secrets, misconfigs)
within a single Trivy output.

`parse(raw_output: str) -> ScanResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw_output` | `str` |  | Raw JSON string from Trivy scan. |

Returns: `ScanResult` — ScanResult with normalized findings and summary.

### Method `TrivyParser.normalize_finding`

Normalize a raw finding (generic dispatch).

This method dispatches to the appropriate normalize method based on
the presence of specific keys in the raw finding.

`normalize_finding(raw_finding: dict) -> SecurityFinding`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw_finding` | `dict` |  | Dictionary from Trivy output. |

Returns: `SecurityFinding` — Normalized SecurityFinding.

### Method `TrivyParser.normalize_vulnerability`

Normalize a Trivy vulnerability finding.

`normalize_vulnerability(raw_vuln: dict, target: Optional[str] = None) -> SecurityFinding`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw_vuln` | `dict` |  | Vulnerability dictionary from Trivy output. |
| `target` | `Optional[str]` | `None` | Optional target context (e.g., image layer). |

Returns: `SecurityFinding` — Normalized SecurityFinding.

### Method `TrivyParser.normalize_secret`

Normalize a Trivy secret detection finding.

Secret values are masked for security.

`normalize_secret(raw_secret: dict, target: Optional[str] = None) -> SecurityFinding`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw_secret` | `dict` |  | Secret dictionary from Trivy output. |
| `target` | `Optional[str]` | `None` | Optional target context (e.g., file path). |

Returns: `SecurityFinding` — Normalized SecurityFinding with masked secret value.

### Method `TrivyParser.normalize_misconfiguration`

Normalize a Trivy misconfiguration finding.

`normalize_misconfiguration(raw_misconfig: dict, target: Optional[str] = None) -> SecurityFinding`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw_misconfig` | `dict` |  | Misconfiguration dictionary from Trivy output. |
| `target` | `Optional[str]` | `None` | Optional target context (e.g., file path). |

Returns: `SecurityFinding` — Normalized SecurityFinding.
