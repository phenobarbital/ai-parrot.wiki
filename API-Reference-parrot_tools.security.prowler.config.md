# parrot_tools.security.prowler.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-tools/src/parrot_tools/security/prowler/config.py)

Prowler-specific configuration.

Prowler is a cloud security posture assessment tool supporting
AWS, Azure, GCP, and Kubernetes.

## Alias `BaseExecutorConfig`

Re-exported from [`parrot_tools.security.base_executor.BaseExecutorConfig`](API-Reference-parrot_tools.security.base_executor).

## Class `ProwlerConfig`

Configuration for Prowler security scanner.

Extends BaseExecutorConfig with Prowler-specific options for
provider selection, scan filtering, and compliance frameworks.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `docker_image` | `str` |  |
| `provider` | `str` |  |
| `output_modes` | `list[str]` |  |
| `output_directory` | `Optional[str]` |  |
| `filter_regions` | `list[str]` |  |
| `azure_auth_method` | `Optional[str]` |  |
| `subscription_ids` | `list[str]` |  |
| `gcp_project_ids` | `list[str]` |  |
| `kubernetes_context` | `Optional[str]` |  |
| `kubernetes_namespace` | `Optional[str]` |  |
| `services` | `list[str]` |  |
| `checks` | `list[str]` |  |
| `excluded_checks` | `list[str]` |  |
| `excluded_services` | `list[str]` |  |
| `severity` | `list[str]` |  |
| `compliance_framework` | `Optional[str]` |  |
| `mutelist_file` | `Optional[str]` |  |
| `scan_unused_services` | `bool` |  |
