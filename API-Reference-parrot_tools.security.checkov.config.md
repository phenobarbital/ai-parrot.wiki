# parrot_tools.security.checkov.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/security/checkov/config.py)

Checkov configuration model.

Defines configuration options for running Checkov IaC security scans including
framework selection, check filters, output format, and external policies.

## Alias `BaseExecutorConfig`

Re-exported from [`parrot_tools.security.base_executor.BaseExecutorConfig`](API-Reference-parrot_tools.security.base_executor).

## Class `CheckovConfig`

Configuration for Checkov IaC security scanner.

Extends BaseExecutorConfig with Checkov-specific options for scanning
Terraform, CloudFormation, Kubernetes, Helm, Dockerfiles, and other
IaC configurations.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `docker_image` | `str` |  |
| `frameworks` | `list[str]` |  |
| `run_checks` | `list[str]` |  |
| `skip_checks` | `list[str]` |  |
| `output_format` | `str` |  |
| `compact` | `bool` |  |
| `output_file` | `Optional[str]` |  |
| `external_checks_dir` | `Optional[str]` |  |
| `external_checks_git` | `Optional[str]` |  |
| `enable_secret_scan` | `bool` |  |
| `skip_paths` | `list[str]` |  |
| `skip_frameworks` | `list[str]` |  |
| `soft_fail` | `bool` |  |
| `download_external_modules` | `bool` |  |
| `baseline` | `Optional[str]` |  |
