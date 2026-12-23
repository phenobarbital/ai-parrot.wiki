# parrot_tools.security.compliance_report_toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/security/compliance_report_toolkit.py)

Compliance Report Toolkit — Multi-scanner orchestration and reporting.

Agent-facing toolkit that orchestrates all security scanners (Prowler, Trivy, Checkov)
and produces unified compliance reports. Uses executors and parsers directly to avoid
circular dependencies with individual toolkits.

All public async methods automatically become agent tools.

## Alias `AbstractToolkit`

Re-exported from `parrot_tools.toolkit.AbstractToolkit`.

## Alias `CheckovConfig`

Re-exported from [`parrot_tools.security.checkov.config.CheckovConfig`](API-Reference-parrot_tools.security.checkov.config).

## Alias `CheckovExecutor`

Re-exported from [`parrot_tools.security.checkov.executor.CheckovExecutor`](API-Reference-parrot_tools.security.checkov.executor).

## Alias `CheckovParser`

Re-exported from [`parrot_tools.security.checkov.parser.CheckovParser`](API-Reference-parrot_tools.security.checkov.parser).

## Alias `ComparisonDelta`

Re-exported from [`parrot_tools.security.models.ComparisonDelta`](API-Reference-parrot_tools.security.models).

## Alias `ComplianceFramework`

Re-exported from [`parrot_tools.security.models.ComplianceFramework`](API-Reference-parrot_tools.security.models).

## Alias `ComplianceMapper`

Re-exported from [`parrot_tools.security.reports.compliance_mapper.ComplianceMapper`](API-Reference-parrot_tools.security.reports.compliance_mapper).

## Class `ComplianceReportToolkit`

Multi-scanner compliance reporting toolkit.

Orchestrates Prowler, Trivy, and Checkov to produce unified compliance
reports. Runs scans in parallel and handles partial failures gracefully.

All public async methods automatically become agent tools.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prowler_config` | `Optional[ProwlerConfig]` | `None` | Configuration for Prowler scanner. |
| `trivy_config` | `Optional[TrivyConfig]` | `None` | Configuration for Trivy scanner. |
| `checkov_config` | `Optional[CheckovConfig]` | `None` | Configuration for Checkov scanner. |
| `scoutsuite_config` | `Optional[ScoutSuiteConfig]` | `None` |  |
| `report_output_dir` | `str` | `'/tmp/security-reports'` | Directory for generated reports. |
| `**kwargs` |  | `{}` | Additional arguments passed to AbstractToolkit. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |

### Method `ComplianceReportToolkit.compliance_full_scan`

Run comprehensive security scan across all configured scanners.

Executes available scanners in parallel and consolidates results into
a unified report. Handles partial failures gracefully, returning
available data even if some scanners fail.

`compliance_full_scan(provider: str = 'aws', target_image: Optional[str] = None, iac_path: Optional[str] = None, k8s_context: Optional[str] = None, framework: Optional[str] = None, regions: Optional[list[str]] = None, progress_callback: Callable[[str], None] | None = None) -> ConsolidatedReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` | `'aws'` | Cloud provider for Prowler scan (aws, azure, gcp, kubernetes). |
| `target_image` | `Optional[str]` | `None` | Docker image to scan with Trivy (e.g., 'nginx:latest'). |
| `iac_path` | `Optional[str]` | `None` | Path to IaC files for Checkov scan. |
| `k8s_context` | `Optional[str]` | `None` | Kubernetes context for Trivy K8s scan. |
| `framework` | `Optional[str]` | `None` | Compliance framework filter for Prowler. |
| `regions` | `Optional[list[str]]` | `None` | Cloud regions to scan. |
| `progress_callback` | `Callable[[str], None] \| None` | `None` | Called with each scanner stderr line for progress. |

Returns: `ConsolidatedReport` — ConsolidatedReport with findings from all scanners.

### Method `ComplianceReportToolkit.compliance_soc2_report`

Generate SOC2 compliance report.

Runs a full scan if no previous scan exists, then generates a SOC2
compliance report mapping findings to Trust Service Criteria.

`compliance_soc2_report(provider: str = 'aws', output_path: Optional[str] = None, include_evidence: bool = True) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` | `'aws'` | Cloud provider to scan if no existing data. |
| `output_path` | `Optional[str]` | `None` | Custom path for the report file. |
| `include_evidence` | `bool` | `True` | Include detailed evidence section. |

Returns: `str` — Path to the generated HTML report.

### Method `ComplianceReportToolkit.compliance_hipaa_report`

Generate HIPAA compliance report.

Runs a full scan if no previous scan exists, then generates a HIPAA
Security Rule compliance report.

`compliance_hipaa_report(provider: str = 'aws', output_path: Optional[str] = None, include_evidence: bool = True) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` | `'aws'` | Cloud provider to scan if no existing data. |
| `output_path` | `Optional[str]` | `None` | Custom path for the report file. |
| `include_evidence` | `bool` | `True` | Include detailed evidence section. |

Returns: `str` — Path to the generated HTML report.

### Method `ComplianceReportToolkit.compliance_pci_report`

Generate PCI-DSS compliance report.

Runs a full scan if no previous scan exists, then generates a PCI-DSS
v4.0 compliance report.

`compliance_pci_report(provider: str = 'aws', output_path: Optional[str] = None, include_evidence: bool = True) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` | `'aws'` | Cloud provider to scan if no existing data. |
| `output_path` | `Optional[str]` | `None` | Custom path for the report file. |
| `include_evidence` | `bool` | `True` | Include detailed evidence section. |

Returns: `str` — Path to the generated HTML report.

### Method `ComplianceReportToolkit.compliance_custom_report`

Generate compliance report for any supported framework.

Runs a full scan if no previous scan exists, then generates a
compliance report for the specified framework.

`compliance_custom_report(framework: str, provider: str = 'aws', output_path: Optional[str] = None, include_evidence: bool = True) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `framework` | `str` |  | Compliance framework (soc2, hipaa, pci_dss, cis_aws, etc.). |
| `provider` | `str` | `'aws'` | Cloud provider to scan if no existing data. |
| `output_path` | `Optional[str]` | `None` | Custom path for the report file. |
| `include_evidence` | `bool` | `True` | Include detailed evidence section. |

Returns: `str` — Path to the generated HTML report.

### Method `ComplianceReportToolkit.compliance_executive_summary`

Generate executive summary of security posture.

Returns a structured summary suitable for dashboards and management
reporting. Includes risk score, severity breakdown, compliance coverage,
and top findings.

`compliance_executive_summary(provider: str = 'aws') -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` | `'aws'` | Cloud provider to scan if no existing data. |

Returns: `dict` — Dictionary with executive summary data: - total_findings: Total number of findings - findings_by_severity: Count per severity level - compliance_coverage: Coverage percentage per framework - top_critical_findings: List of most critical issues - overall_risk_score: Calculated risk score (0-100) - scanners_used: List of scanners that ran

### Method `ComplianceReportToolkit.compliance_get_gaps`

Get compliance gaps for a specific framework.

Identifies controls that have failed or unchecked findings,
organized by control category.

`compliance_get_gaps(framework: str = 'soc2', provider: str = 'aws') -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `framework` | `str` | `'soc2'` | Compliance framework to analyze. |
| `provider` | `str` | `'aws'` | Cloud provider to scan if no existing data. |

Returns: `list[dict]` — List of gap dictionaries with control_id, control_name, status, finding_count, and findings.

### Method `ComplianceReportToolkit.compliance_get_remediation_plan`

Get prioritized remediation plan.

Returns findings sorted by priority (severity and compliance impact)
with remediation guidance.

`compliance_get_remediation_plan(max_items: int = 20, provider: str = 'aws') -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_items` | `int` | `20` | Maximum number of items to return. |
| `provider` | `str` | `'aws'` | Cloud provider to scan if no existing data. |

Returns: `list[dict]` — List of remediation items with finding details, priority, and remediation steps.

### Method `ComplianceReportToolkit.compliance_compare_reports`

Compare two scan reports to detect drift.

Compares findings between two historical scans to identify new,
resolved, and unchanged findings.

`compliance_compare_reports(baseline_index: int = -2, current_index: int = -1) -> ComparisonDelta`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `baseline_index` | `int` | `-2` | Index in report history for baseline (-2 = second to last). |
| `current_index` | `int` | `-1` | Index in report history for current (-1 = most recent). |

Returns: `ComparisonDelta` — ComparisonDelta with new, resolved, and unchanged findings.

### Method `ComplianceReportToolkit.compliance_export_findings`

Export findings to CSV or JSON format.

Exports all findings from the most recent scan to a file for
integration with other tools or archival.

`compliance_export_findings(output_path: str, format: str = 'csv', provider: str = 'aws') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `output_path` | `str` |  | Path for the output file. |
| `format` | `str` | `'csv'` | Export format ('csv' or 'json'). |
| `provider` | `str` | `'aws'` | Cloud provider to scan if no existing data. |

Returns: `str` — Path to the exported file.

## Alias `ConsolidatedReport`

Re-exported from [`parrot_tools.security.models.ConsolidatedReport`](API-Reference-parrot_tools.security.models).

## Alias `ProwlerConfig`

Re-exported from [`parrot_tools.security.prowler.config.ProwlerConfig`](API-Reference-parrot_tools.security.prowler.config).

## Alias `ProwlerExecutor`

Re-exported from [`parrot_tools.security.prowler.executor.ProwlerExecutor`](API-Reference-parrot_tools.security.prowler.executor).

## Alias `ProwlerParser`

Re-exported from [`parrot_tools.security.prowler.parser.ProwlerParser`](API-Reference-parrot_tools.security.prowler.parser).

## Alias `ReportGenerator`

Re-exported from [`parrot_tools.security.reports.generator.ReportGenerator`](API-Reference-parrot_tools.security.reports.generator).

## Alias `ReportPersistenceMixin`

Re-exported from [`parrot_tools.security.persistence.ReportPersistenceMixin`](API-Reference-parrot_tools.security.persistence).

## Attribute `SEVERITY_PRIORITY`

## Alias `ScanResult`

Re-exported from [`parrot_tools.security.models.ScanResult`](API-Reference-parrot_tools.security.models).

## Alias `ScoutSuiteConfig`

Re-exported from [`parrot_tools.security.scoutsuite.config.ScoutSuiteConfig`](API-Reference-parrot_tools.security.scoutsuite.config).

## Alias `ScoutSuiteExecutor`

Re-exported from [`parrot_tools.security.scoutsuite.executor.ScoutSuiteExecutor`](API-Reference-parrot_tools.security.scoutsuite.executor).

## Alias `ScoutSuiteParser`

Re-exported from [`parrot_tools.security.scoutsuite.parser.ScoutSuiteParser`](API-Reference-parrot_tools.security.scoutsuite.parser).

## Alias `SecurityFinding`

Re-exported from [`parrot_tools.security.models.SecurityFinding`](API-Reference-parrot_tools.security.models).

## Alias `SeverityLevel`

Re-exported from [`parrot_tools.security.models.SeverityLevel`](API-Reference-parrot_tools.security.models).

## Alias `TrivyConfig`

Re-exported from [`parrot_tools.security.trivy.config.TrivyConfig`](API-Reference-parrot_tools.security.trivy.config).

## Alias `TrivyExecutor`

Re-exported from [`parrot_tools.security.trivy.executor.TrivyExecutor`](API-Reference-parrot_tools.security.trivy.executor).

## Alias `TrivyParser`

Re-exported from [`parrot_tools.security.trivy.parser.TrivyParser`](API-Reference-parrot_tools.security.trivy.parser).

## Alias `pop_persistence_kwargs`

Re-exported from [`parrot_tools.security.persistence.pop_persistence_kwargs`](API-Reference-parrot_tools.security.persistence).
