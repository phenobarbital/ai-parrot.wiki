# parrot_tools.security.prowler.executor

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-tools/src/parrot_tools/security/prowler/executor.py)

Prowler executor for running cloud security scans.

Extends BaseExecutor to provide Prowler-specific CLI argument building
and scan execution methods.

## Alias `BaseExecutor`

Re-exported from [`parrot_tools.security.base_executor.BaseExecutor`](API-Reference-parrot_tools.security.base_executor).

## Alias `ProwlerConfig`

Re-exported from [`parrot_tools.security.prowler.config.ProwlerConfig`](API-Reference-parrot_tools.security.prowler.config).

## Class `ProwlerExecutor`

Executes Prowler security scans via Docker or direct CLI.

Prowler CLI pattern: `prowler <provider> [options]`

Supports:
- AWS, Azure, GCP, Kubernetes providers
- Multiple output formats
- Region/service filtering
- Compliance framework filtering
- Check exclusions

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Optional[ProwlerConfig]` | `None` | Prowler configuration. Uses defaults if not provided. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `config` | `ProwlerConfig` |  |

### Method `ProwlerExecutor.run_scan`

Run a Prowler security scan.

`run_scan(provider: Optional[str] = None, services: Optional[list[str]] = None, checks: Optional[list[str]] = None, compliance_framework: Optional[str] = None, severity: Optional[list[str]] = None, filter_regions: Optional[list[str]] = None) -> tuple[str, str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `Optional[str]` | `None` | Override the configured provider. |
| `services` | `Optional[list[str]]` | `None` | Override services to scan. |
| `checks` | `Optional[list[str]]` | `None` | Override specific checks to run. |
| `compliance_framework` | `Optional[str]` | `None` | Override compliance framework. |
| `severity` | `Optional[list[str]]` | `None` | Override severity filter. |
| `filter_regions` | `Optional[list[str]]` | `None` | AWS regions to scan (AWS provider only). |

Returns: `tuple[str, str, int]` — Tuple of (stdout, stderr, exit_code).

### Method `ProwlerExecutor.run_scan_streaming`

Run a Prowler scan with real-time stderr streaming.

Same as run_scan but streams stderr lines to progress_callback.

`run_scan_streaming(progress_callback=None, provider: Optional[str] = None, services: Optional[list[str]] = None, checks: Optional[list[str]] = None, compliance_framework: Optional[str] = None, severity: Optional[list[str]] = None, filter_regions: Optional[list[str]] = None) -> tuple[str, str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `progress_callback` |  | `None` | Called with each stderr line as it arrives. |
| `provider` | `Optional[str]` | `None` | Override the configured provider. |
| `services` | `Optional[list[str]]` | `None` | Override services to scan. |
| `checks` | `Optional[list[str]]` | `None` | Override specific checks to run. |
| `compliance_framework` | `Optional[str]` | `None` | Override compliance framework. |
| `severity` | `Optional[list[str]]` | `None` | Override severity filter. |
| `filter_regions` | `Optional[list[str]]` | `None` | AWS regions to scan (AWS provider only). |

Returns: `tuple[str, str, int]` — Tuple of (stdout, stderr, exit_code).

### Method `ProwlerExecutor.list_checks`

List available Prowler checks.

`list_checks(provider: Optional[str] = None, service: Optional[str] = None) -> tuple[str, str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `Optional[str]` | `None` | Provider to list checks for (default: configured provider). |
| `service` | `Optional[str]` | `None` | Filter checks by service. |

Returns: `tuple[str, str, int]` — Tuple of (stdout, stderr, exit_code).

### Method `ProwlerExecutor.list_services`

List available services for a provider.

`list_services(provider: Optional[str] = None) -> tuple[str, str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `Optional[str]` | `None` | Provider to list services for (default: configured provider). |

Returns: `tuple[str, str, int]` — Tuple of (stdout, stderr, exit_code).

### Method `ProwlerExecutor.list_compliance_frameworks`

List available compliance frameworks.

`list_compliance_frameworks(provider: Optional[str] = None) -> tuple[str, str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `Optional[str]` | `None` | Provider to list frameworks for (default: configured provider). |

Returns: `tuple[str, str, int]` — Tuple of (stdout, stderr, exit_code).
