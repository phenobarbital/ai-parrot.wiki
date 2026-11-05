# parrot_tools.security.scoutsuite.executor

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/security/scoutsuite/executor.py)

ScoutSuite executor for running cloud security scans.

Extends BaseExecutor to provide ScoutSuite-specific CLI argument building
and scan execution methods.

## Alias `BaseExecutor`

Re-exported from [`parrot_tools.security.base_executor.BaseExecutor`](API-Reference-parrot_tools.security.base_executor).

## Alias `ScoutSuiteConfig`

Re-exported from [`parrot_tools.security.scoutsuite.config.ScoutSuiteConfig`](API-Reference-parrot_tools.security.scoutsuite.config).

## Class `ScoutSuiteExecutor`

Executes ScoutSuite security scans.

ScoutSuite CLI pattern: `scout <provider> [options]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Optional[ScoutSuiteConfig]` | `None` | ScoutSuite configuration. Uses defaults if not provided. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `config` | `ScoutSuiteConfig` |  |

### Method `ScoutSuiteExecutor.run_scan`

Run a ScoutSuite security scan.

`run_scan(provider: Optional[str] = None, services: Optional[list[str]] = None, regions: Optional[list[str]] = None, report_name: Optional[str] = None, report_dir: Optional[str] = None) -> tuple[str, str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `Optional[str]` | `None` |  |
| `services` | `Optional[list[str]]` | `None` |  |
| `regions` | `Optional[list[str]]` | `None` |  |
| `report_name` | `Optional[str]` | `None` |  |
| `report_dir` | `Optional[str]` | `None` |  |

Returns: `tuple[str, str, int]` — Tuple of (stdout, stderr, exit_code).

### Method `ScoutSuiteExecutor.run_scan_streaming`

Run a ScoutSuite scan with real-time stderr streaming.

`run_scan_streaming(progress_callback=None, provider: Optional[str] = None, services: Optional[list[str]] = None, regions: Optional[list[str]] = None, report_name: Optional[str] = None, report_dir: Optional[str] = None) -> tuple[str, str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `progress_callback` |  | `None` |  |
| `provider` | `Optional[str]` | `None` |  |
| `services` | `Optional[list[str]]` | `None` |  |
| `regions` | `Optional[list[str]]` | `None` |  |
| `report_name` | `Optional[str]` | `None` |  |
| `report_dir` | `Optional[str]` | `None` |  |

Returns: `tuple[str, str, int]`
