# parrot_tools.security.reports.generator

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/security/reports/generator.py)

Report Generator for security scan results.

Generates multi-format compliance and security reports from consolidated
scan results using Jinja2 templates.

## Alias `ComplianceFramework`

Re-exported from [`parrot_tools.security.models.ComplianceFramework`](API-Reference-parrot_tools.security.models).

## Alias `ComplianceMapper`

Re-exported from [`parrot_tools.security.reports.compliance_mapper.ComplianceMapper`](API-Reference-parrot_tools.security.reports.compliance_mapper).

## Alias `ConsolidatedReport`

Re-exported from [`parrot_tools.security.models.ConsolidatedReport`](API-Reference-parrot_tools.security.models).

## Class `ReportGenerator`

Multi-format report generator with Jinja2 templates.

Generates compliance reports (SOC2, HIPAA, PCI-DSS), executive summaries,
and consolidated multi-scanner reports from security scan results.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `output_dir` | `str` | `'/tmp/reports'` | Directory where generated reports will be saved. Created if it doesn't exist. |

### Method `ReportGenerator.generate_compliance_report`

Generate a compliance report for a specific framework.

`generate_compliance_report(consolidated: ConsolidatedReport, framework: ComplianceFramework, format: str = 'html', output_path: Optional[str] = None, include_evidence: bool = True) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `consolidated` | `ConsolidatedReport` |  | Consolidated report from multiple scanners. |
| `framework` | `ComplianceFramework` |  | Compliance framework to generate report for. |
| `format` | `str` | `'html'` | Output format (currently only 'html' supported). |
| `output_path` | `Optional[str]` | `None` | Custom path for the output file. |
| `include_evidence` | `bool` | `True` | Whether to include detailed evidence section. |

Returns: `str` — Path to the generated report file.

### Method `ReportGenerator.generate_executive_summary`

Generate an executive summary report.

`generate_executive_summary(consolidated: ConsolidatedReport, format: str = 'html', output_path: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `consolidated` | `ConsolidatedReport` |  | Consolidated report from multiple scanners. |
| `format` | `str` | `'html'` | Output format (currently only 'html' supported). |
| `output_path` | `Optional[str]` | `None` | Custom path for the output file. |

Returns: `str` — Path to the generated report file.

### Method `ReportGenerator.generate_consolidated_report`

Generate a full consolidated report from all scanners.

`generate_consolidated_report(consolidated: ConsolidatedReport, format: str = 'html', output_path: Optional[str] = None, include_all_findings: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `consolidated` | `ConsolidatedReport` |  | Consolidated report from multiple scanners. |
| `format` | `str` | `'html'` | Output format (currently only 'html' supported). |
| `output_path` | `Optional[str]` | `None` | Custom path for the output file. |
| `include_all_findings` | `bool` | `False` | Whether to include all findings in detail. |

Returns: `str` — Path to the generated report file.

### Method `ReportGenerator.export_findings_csv`

Export findings to CSV format.

`export_findings_csv(findings: list[SecurityFinding], output_path: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `findings` | `list[SecurityFinding]` |  | List of security findings to export. |
| `output_path` | `str` |  | Path for the CSV file. |

Returns: `str` — Path to the generated CSV file.

### Method `ReportGenerator.generate_report_from_scan_result`

Generate a report from a single scan result.

Convenience method that wraps a single ScanResult in a ConsolidatedReport.

`generate_report_from_scan_result(scan_result: ScanResult, report_type: str = 'consolidated', output_path: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scan_result` | `ScanResult` |  | Single scan result to generate report from. |
| `report_type` | `str` | `'consolidated'` | Type of report ('consolidated', 'executive'). |
| `output_path` | `Optional[str]` | `None` | Custom path for the output file. |

Returns: `str` — Path to the generated report file.

## Alias `ScanResult`

Re-exported from [`parrot_tools.security.models.ScanResult`](API-Reference-parrot_tools.security.models).

## Alias `SecurityFinding`

Re-exported from [`parrot_tools.security.models.SecurityFinding`](API-Reference-parrot_tools.security.models).

## Alias `SeverityLevel`

Re-exported from [`parrot_tools.security.models.SeverityLevel`](API-Reference-parrot_tools.security.models).
