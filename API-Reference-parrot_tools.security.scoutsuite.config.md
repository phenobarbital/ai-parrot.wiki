# parrot_tools.security.scoutsuite.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/security/scoutsuite/config.py)

ScoutSuite-specific configuration.

ScoutSuite is an open source multi-cloud security-auditing tool.

## Alias `BaseExecutorConfig`

Re-exported from [`parrot_tools.security.base_executor.BaseExecutorConfig`](API-Reference-parrot_tools.security.base_executor).

## Class `ScoutSuiteConfig`

Configuration for ScoutSuite security scanner.

Extends BaseExecutorConfig with ScoutSuite-specific options.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `use_docker` | `bool` |  |
| `provider` | `str` |  |
| `result_format` | `str` |  |
| `report_name` | `Optional[str]` |  |
| `report_dir` | `Optional[str]` |  |
| `regions` | `list[str]` |  |
| `services` | `list[str]` |  |
