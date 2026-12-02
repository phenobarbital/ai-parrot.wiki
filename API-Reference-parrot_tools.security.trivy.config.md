# parrot_tools.security.trivy.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/security/trivy/config.py)

Trivy configuration model.

Defines configuration options for running Trivy security scans including
severity filters, scanner types, output formats, and cache settings.

## Alias `BaseExecutorConfig`

Re-exported from [`parrot_tools.security.base_executor.BaseExecutorConfig`](API-Reference-parrot_tools.security.base_executor).

## Class `TrivyConfig`

Configuration for Trivy security scanner.

Extends BaseExecutorConfig with Trivy-specific options for vulnerability
scanning, misconfiguration detection, secret scanning, and SBOM generation.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `docker_image` | `str` |  |
| `mount_docker_socket` | `bool` |  |
| `docker_socket_path` | `str` |  |
| `preflight_image_check` | `bool` |  |
| `cache_dir` | `Optional[str]` |  |
| `db_skip_update` | `bool` |  |
| `severity_filter` | `list[str]` |  |
| `ignore_unfixed` | `bool` |  |
| `scanners` | `list[str]` |  |
| `output_format` | `str` |  |
| `output_file` | `Optional[str]` |  |
| `vuln_type` | `list[str]` |  |
| `image_config_scanners` | `list[str]` |  |
| `k8s_context` | `Optional[str]` |  |
| `k8s_namespace` | `Optional[str]` |  |
| `k8s_components` | `list[str]` |  |
| `compliance` | `Optional[str]` |  |
| `config_policy` | `Optional[str]` |  |
| `config_data` | `Optional[str]` |  |
| `secret_config` | `Optional[str]` |  |
| `skip_dirs` | `list[str]` |  |
| `skip_files` | `list[str]` |  |
| `exit_code` | `int` |  |
