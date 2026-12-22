# parrot_tools.security.secrets_iac_toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/security/secrets_iac_toolkit.py)

Secrets and Infrastructure as Code Security Toolkit.

Agent-facing toolkit that wraps Checkov for IaC security scanning
and secrets detection. All public async methods automatically become agent tools.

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

## Alias `ScanResult`

Re-exported from [`parrot_tools.security.models.ScanResult`](API-Reference-parrot_tools.security.models).

## Class `SecretsIaCToolkit`

Infrastructure as Code and Secrets scanning toolkit powered by Checkov.

Scans Terraform, CloudFormation, Kubernetes, Helm, Dockerfiles, GitHub Actions,
and code for security misconfigurations and exposed secrets.

All public async methods automatically become agent tools.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Optional[CheckovConfig]` | `None` | Optional CheckovConfig. Uses defaults if not provided. |
| `**kwargs` |  | `{}` | Additional arguments passed to AbstractToolkit. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |

### Method `SecretsIaCToolkit.checkov_scan_directory`

Scan an IaC directory for security misconfigurations.

Scans all supported IaC files (Terraform, CloudFormation, Kubernetes, etc.)
in the specified directory for security issues.

`checkov_scan_directory(path: str, frameworks: Optional[list[str]] = None, checks: Optional[list[str]] = None, skip_checks: Optional[list[str]] = None) -> ScanResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Path to the directory to scan. |
| `frameworks` | `Optional[list[str]]` | `None` | Specific frameworks to scan. Options: terraform, cloudformation, kubernetes, dockerfile, helm, arm, bicep, serverless, github_actions. If None, auto-detects all frameworks. |
| `checks` | `Optional[list[str]]` | `None` | Specific check IDs to run (e.g., ['CKV_AWS_21', 'CKV_AWS_19']). If None, runs all applicable checks. |
| `skip_checks` | `Optional[list[str]]` | `None` | Check IDs to skip during scanning. |

Returns: `ScanResult` — ScanResult with all findings and summary statistics.

### Method `SecretsIaCToolkit.checkov_scan_file`

Scan a single IaC file for security misconfigurations.

`checkov_scan_file(file_path: str, framework: Optional[str] = None, checks: Optional[list[str]] = None, skip_checks: Optional[list[str]] = None) -> ScanResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_path` | `str` |  | Path to the file to scan. |
| `framework` | `Optional[str]` | `None` | Framework type of the file. Options: terraform, cloudformation, kubernetes, dockerfile, helm, arm, bicep. Auto-detected if not specified. |
| `checks` | `Optional[list[str]]` | `None` | Specific check IDs to run. |
| `skip_checks` | `Optional[list[str]]` | `None` | Check IDs to skip during scanning. |

Returns: `ScanResult` — ScanResult with findings from the file scan.

### Method `SecretsIaCToolkit.checkov_scan_terraform`

Scan Terraform configurations for security misconfigurations.

Specialized scan for Terraform that supports module downloads and
variable files.

`checkov_scan_terraform(path: str, var_files: Optional[list[str]] = None, checks: Optional[list[str]] = None, skip_checks: Optional[list[str]] = None, download_modules: bool = True) -> ScanResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Path to Terraform directory. |
| `var_files` | `Optional[list[str]]` | `None` | Paths to Terraform variable files (.tfvars). |
| `checks` | `Optional[list[str]]` | `None` | Specific check IDs to run. |
| `skip_checks` | `Optional[list[str]]` | `None` | Check IDs to skip during scanning. |
| `download_modules` | `bool` | `True` | Whether to download external modules. Default True. |

Returns: `ScanResult` — ScanResult with Terraform-specific findings.

### Method `SecretsIaCToolkit.checkov_scan_cloudformation`

Scan CloudFormation templates for security misconfigurations.

Specialized scan for AWS CloudFormation templates (YAML/JSON).

`checkov_scan_cloudformation(path: str, template_file: Optional[str] = None, checks: Optional[list[str]] = None, skip_checks: Optional[list[str]] = None) -> ScanResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Path to CloudFormation directory or template. |
| `template_file` | `Optional[str]` | `None` | Specific template file to scan (if path is a directory). |
| `checks` | `Optional[list[str]]` | `None` | Specific check IDs to run. |
| `skip_checks` | `Optional[list[str]]` | `None` | Check IDs to skip during scanning. |

Returns: `ScanResult` — ScanResult with CloudFormation-specific findings.

### Method `SecretsIaCToolkit.checkov_scan_kubernetes`

Scan Kubernetes manifests for security misconfigurations.

Detects issues like privileged containers, missing security contexts,
and network policy gaps.

`checkov_scan_kubernetes(path: str, namespace_filter: Optional[str] = None, checks: Optional[list[str]] = None, skip_checks: Optional[list[str]] = None) -> ScanResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Path to Kubernetes manifests directory. |
| `namespace_filter` | `Optional[str]` | `None` | Filter findings by namespace (post-scan filter). |
| `checks` | `Optional[list[str]]` | `None` | Specific check IDs to run. |
| `skip_checks` | `Optional[list[str]]` | `None` | Check IDs to skip during scanning. |

Returns: `ScanResult` — ScanResult with Kubernetes-specific findings.

### Method `SecretsIaCToolkit.checkov_scan_dockerfile`

Scan Dockerfiles for security misconfigurations.

Detects issues like running as root, missing USER instruction,
and hardcoded secrets.

`checkov_scan_dockerfile(path: str, checks: Optional[list[str]] = None, skip_checks: Optional[list[str]] = None) -> ScanResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Path to Dockerfile or directory containing Dockerfiles. |
| `checks` | `Optional[list[str]]` | `None` | Specific check IDs to run. |
| `skip_checks` | `Optional[list[str]]` | `None` | Check IDs to skip during scanning. |

Returns: `ScanResult` — ScanResult with Dockerfile-specific findings.

### Method `SecretsIaCToolkit.checkov_scan_helm`

Scan Helm charts for security misconfigurations.

Scans Helm templates and values for security issues in the
resulting Kubernetes manifests.

`checkov_scan_helm(path: str, values_file: Optional[str] = None, checks: Optional[list[str]] = None, skip_checks: Optional[list[str]] = None) -> ScanResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Path to Helm chart directory. |
| `values_file` | `Optional[str]` | `None` | Optional values file to use for template rendering. |
| `checks` | `Optional[list[str]]` | `None` | Specific check IDs to run. |
| `skip_checks` | `Optional[list[str]]` | `None` | Check IDs to skip during scanning. |

Returns: `ScanResult` — ScanResult with Helm chart findings.

### Method `SecretsIaCToolkit.checkov_scan_secrets`

Scan code for exposed secrets using entropy-based detection.

Detects hardcoded API keys, passwords, tokens, and other sensitive
data using pattern matching and entropy analysis.

`checkov_scan_secrets(path: str, skip_paths: Optional[list[str]] = None) -> ScanResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Path to directory to scan for secrets. |
| `skip_paths` | `Optional[list[str]]` | `None` | Paths to exclude from scanning (e.g., node_modules, .git). |

Returns: `ScanResult` — ScanResult with secret-related findings (typically CRITICAL severity).

### Method `SecretsIaCToolkit.checkov_scan_github_actions`

Scan GitHub Actions workflows for security misconfigurations.

Detects issues like untrusted inputs, insecure permissions, and
potential injection vulnerabilities in CI/CD workflows.

`checkov_scan_github_actions(path: str, checks: Optional[list[str]] = None, skip_checks: Optional[list[str]] = None) -> ScanResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Path to .github/workflows directory. |
| `checks` | `Optional[list[str]]` | `None` | Specific check IDs to run. |
| `skip_checks` | `Optional[list[str]]` | `None` | Check IDs to skip during scanning. |

Returns: `ScanResult` — ScanResult with GitHub Actions-specific findings.

### Method `SecretsIaCToolkit.checkov_list_checks`

List available Checkov checks.

Returns the list of all checks that Checkov can run, optionally
filtered by framework.

`checkov_list_checks(framework: Optional[str] = None) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `framework` | `Optional[str]` | `None` | Filter checks by framework. Options: terraform, cloudformation, kubernetes, dockerfile, helm, secrets, github_actions. |

Returns: `list[dict]` — List of check dictionaries with id, name, and framework fields.

### Method `SecretsIaCToolkit.checkov_get_summary`

Get summary statistics from the last scan.

Returns aggregated metrics from the most recent scan including
finding counts by severity and frameworks scanned.

`checkov_get_summary() -> dict`

Returns: `dict` — Dictionary with summary statistics:
- total_findings: Total number of findings
- critical_count: Critical severity findings
- high_count: High severity findings
- medium_count: Medium severity findings
- low_count: Low severity findings
- info_count: Informational findings
- pass_count: Passed checks
- services_scanned: List of scanned frameworks
- scan_timestamp: ISO timestamp of the scan Returns empty dict if no scan has been run.

### Method `SecretsIaCToolkit.checkov_get_findings`

Get findings from the last scan with optional filters.

Retrieves security findings from the most recent scan, optionally
filtered by severity or framework (resource_type).

`checkov_get_findings(severity: Optional[str] = None, framework: Optional[str] = None, limit: Optional[int] = None) -> list[SecurityFinding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `severity` | `Optional[str]` | `None` | Filter by severity level. Options: CRITICAL, HIGH, MEDIUM, LOW, INFO, PASS. |
| `framework` | `Optional[str]` | `None` | Filter by framework/resource_type. Options: terraform, cloudformation, kubernetes, dockerfile, helm, secrets, etc. |
| `limit` | `Optional[int]` | `None` | Maximum number of findings to return. |

Returns: `list[SecurityFinding]` — List of SecurityFinding objects matching the filters. Returns empty list if no scan has been run.

### Method `SecretsIaCToolkit.checkov_generate_report`

Generate a report from the last scan results.

Creates a formatted report file from the most recent scan findings.

`checkov_generate_report(output_path: str, format: str = 'json') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `output_path` | `str` |  | Path where the report file will be saved. |
| `format` | `str` | `'json'` | Report format. Options: json, html. Note: HTML generation is a placeholder, saves as JSON. |

Returns: `str` — Path to the generated report file.

Raises:

- `ValueError` — If no scan has been run yet.

### Method `SecretsIaCToolkit.checkov_compare_scans`

Compare current scan results against a baseline.

Identifies new findings (regressions), resolved findings (improvements),
and unchanged findings between the current scan and a saved baseline.

`checkov_compare_scans(baseline_path: str, current_path: Optional[str] = None) -> ComparisonDelta`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `baseline_path` | `str` |  | Path to the baseline scan result JSON file. |
| `current_path` | `Optional[str]` | `None` | Path to current scan result JSON (uses _last_result if None). |

Returns: `ComparisonDelta` — ComparisonDelta with:
- new_findings: Findings in current but not in baseline
- resolved_findings: Findings in baseline but not in current
- unchanged_findings: Findings present in both
- severity_trend: Change in severity counts
- summary: Human-readable summary of changes

Raises:

- `ValueError` — If no current scan results or baseline cannot be loaded.

## Alias `SecurityFinding`

Re-exported from [`parrot_tools.security.models.SecurityFinding`](API-Reference-parrot_tools.security.models).

## Alias `SeverityLevel`

Re-exported from [`parrot_tools.security.models.SeverityLevel`](API-Reference-parrot_tools.security.models).
