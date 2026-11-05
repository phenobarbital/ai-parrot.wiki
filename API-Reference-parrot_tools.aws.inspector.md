# parrot_tools.aws.inspector

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/aws/inspector.py)

AWS Inspector v2 Toolkit for AI-Parrot.

Provides stateless read-only access to Amazon Inspector v2 (inspector2) findings,
aggregations, coverage, and async export operations.

## Alias `AbstractToolkit`

Re-exported from [`parrot_tools.toolkit.AbstractToolkit`](ref:parrot_tools.toolkit).

## Class `AggregateFindingsInput`

Input for aggregating Inspector v2 findings.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `aggregation_type` | `str` |  | ACCOUNT\|AMI\|AWS_EC2_INSTANCE\|AWS_ECR_CONTAINER\|FINDING_TYPE\|IMAGE_LAYER\|LAMBDA_FUNCTION\|LAMBDA_LAYER\|PACKAGE\|REPOSITORY\|TITLE |
| `limit` | `int` |  | Max aggregation rows |
| `severity` | `Optional[str]` |  | Pre-filter findings before aggregating |
| `resource_type` | `Optional[str]` |  |  |

## Class `CreateFindingsReportInput`

Input for creating an async Inspector findings report in S3.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `s3_bucket` | `str` |  |  |
| `s3_key_prefix` | `str` |  |  |
| `kms_key_arn` | `str` |  | Required by Inspector for findings reports |
| `report_format` | `str` |  | CSV\|JSON |
| `severity` | `Optional[str]` |  |  |
| `resource_type` | `Optional[str]` |  |  |

## Class `CreateSbomExportInput`

Input for creating an async SBOM export in S3.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `s3_bucket` | `str` |  |  |
| `s3_key_prefix` | `str` |  |  |
| `kms_key_arn` | `str` |  |  |
| `report_format` | `str` |  | CYCLONEDX_1_4\|SPDX_2_3 |
| `resource_type` | `Optional[str]` |  |  |
| `repository_name` | `Optional[str]` |  |  |

## Class `GetEcrImageFindingsInput`

Input for getting Inspector findings for a specific ECR image.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `repository_name` | `str` |  | ECR repository name |
| `image_digest` | `Optional[str]` |  | sha256:... — preferred over tag |
| `image_tag` | `Optional[str]` |  | Image tag (if digest not supplied) |
| `severity` | `str` |  |  |
| `limit` | `int` |  |  |

## Class `GetSecurityPostureInput`

Input for computing the account-level Inspector security posture.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `weights` | `Optional[Dict[str, int]]` |  | Override default severity weights: {CRITICAL: 10, HIGH: 5, MEDIUM: 2, LOW: 1} |

## Class `InspectorToolkit`

Stateless toolkit wrapping Amazon Inspector v2 (inspector2).

Available Operations (read-only, no mutation):

Direct reads:
- aws_inspector_list_findings: List findings with optional filters
- aws_inspector_aggregate_findings: Aggregate findings by dimension
- aws_inspector_get_ecr_image_findings: Convenience ECR image finder
- aws_inspector_list_coverage: List scanned resources
- aws_inspector_get_coverage_statistics: Coverage stats summary
- aws_inspector_batch_get_account_status: Scan type enablement

Composite reads:
- aws_inspector_get_security_posture: Weighted security score + coverage
- aws_inspector_list_top_vulnerable_resources: Top N by weighted severity

Async exports:
- aws_inspector_create_findings_report: Start S3 findings export
- aws_inspector_get_findings_report_status: Poll export status
- aws_inspector_create_sbom_export: Start S3 SBOM export
- aws_inspector_get_sbom_export: Poll SBOM export status

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aws_id` | `str` | `'default'` | AWS credential profile identifier. |
| `region_name` | `Optional[str]` | `None` | AWS region name override. |
| `**kwargs` |  | `{}` | Additional kwargs forwarded to AbstractToolkit and AWSInterface. |

### Method `InspectorToolkit.aws_inspector_list_findings`

List Amazon Inspector v2 findings with optional filters.

Returns one page of normalized findings plus a next_token for pagination.
The agent is responsible for deciding whether to continue paginating.

`aws_inspector_list_findings(limit: int = 20, severity: str = 'ALL', resource_type: Optional[str] = None, status: str = 'ACTIVE', fix_available: Optional[str] = None, repository_name: Optional[str] = None, search_term: Optional[str] = None, next_token: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `20` | Max findings to return (capped at 100 by Inspector). |
| `severity` | `str` | `'ALL'` | Severity filter (CRITICAL\|HIGH\|MEDIUM\|LOW\|INFORMATIONAL\|UNTRIAGED\|ALL). |
| `resource_type` | `Optional[str]` | `None` | Resource type filter (AWS_ECR_CONTAINER_IMAGE, etc.). |
| `status` | `str` | `'ACTIVE'` | Finding status filter (ACTIVE\|SUPPRESSED\|CLOSED\|ALL). |
| `fix_available` | `Optional[str]` | `None` | Fix availability filter (YES\|NO\|PARTIAL). |
| `repository_name` | `Optional[str]` | `None` | ECR repository name filter (supports '*' glob suffix). |
| `search_term` | `Optional[str]` | `None` | Substring match on finding title. |
| `next_token` | `Optional[str]` | `None` | Pagination cursor from a prior call. |

Returns: `Dict[str, Any]` — Dict with keys: findings (list), count (int), next_token (str|None).

### Method `InspectorToolkit.aws_inspector_aggregate_findings`

Aggregate Inspector v2 findings by a chosen dimension.

Returns aggregation rows with severity_counts per group.

`aws_inspector_aggregate_findings(aggregation_type: str = 'REPOSITORY', limit: int = 25, severity: Optional[str] = None, resource_type: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aggregation_type` | `str` | `'REPOSITORY'` | Dimension to aggregate by (ACCOUNT\|REPOSITORY\|PACKAGE\|etc.). |
| `limit` | `int` | `25` | Max aggregation rows to return. |
| `severity` | `Optional[str]` | `None` | Optional pre-filter by severity before aggregating. |
| `resource_type` | `Optional[str]` | `None` | Optional pre-filter by resource type. |

Returns: `Dict[str, Any]` — Dict with keys: aggregations (list of rows with severity_counts), count (int).

### Method `InspectorToolkit.aws_inspector_get_ecr_image_findings`

Get Inspector v2 findings for a specific ECR container image.

Adds a top-level severity summary over the returned findings.

`aws_inspector_get_ecr_image_findings(repository_name: str, image_digest: Optional[str] = None, image_tag: Optional[str] = None, severity: str = 'ALL', limit: int = 50) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repository_name` | `str` |  | ECR repository name (required). |
| `image_digest` | `Optional[str]` | `None` | sha256:... image digest (preferred over tag). |
| `image_tag` | `Optional[str]` | `None` | Image tag (used if digest not supplied). |
| `severity` | `str` | `'ALL'` | Severity filter (default ALL). |
| `limit` | `int` | `50` | Max findings to return (capped at 100). |

Returns: `Dict[str, Any]` — Dict with keys: image (dict), summary (dict of severity counts), findings (list), count (int), next_token (str|None).

### Method `InspectorToolkit.aws_inspector_list_coverage`

List resources covered by Amazon Inspector v2 scanning.

Returns one page of coverage entries plus a next_token.

`aws_inspector_list_coverage(resource_type: Optional[str] = None, scan_status: Optional[str] = None, scan_status_reason: Optional[str] = None, repository_name: Optional[str] = None, limit: int = 50, next_token: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resource_type` | `Optional[str]` | `None` | Filter by resource type. |
| `scan_status` | `Optional[str]` | `None` | Filter by scan status (ACTIVE\|INACTIVE). |
| `scan_status_reason` | `Optional[str]` | `None` | Filter by scan status reason. |
| `repository_name` | `Optional[str]` | `None` | Filter by ECR repository name. |
| `limit` | `int` | `50` | Max entries to return (capped at 1000 by Inspector). |
| `next_token` | `Optional[str]` | `None` | Pagination cursor from a prior call. |

Returns: `Dict[str, Any]` — Dict with keys: covered_resources (list), count (int), next_token (str|None).

### Method `InspectorToolkit.aws_inspector_get_coverage_statistics`

Get Amazon Inspector v2 coverage statistics summary.

Returns counts of scanned resources grouped by resource type and scan status.

`aws_inspector_get_coverage_statistics() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — Dict with keys: by_resource_type (dict), by_scan_status (dict), total_resources (int).

### Method `InspectorToolkit.aws_inspector_batch_get_account_status`

Get Inspector v2 scan type enablement status for the current account.

Returns the enablement status for EC2, ECR, Lambda, Lambda Code, and Code Repository.

`aws_inspector_batch_get_account_status() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — Dict with keys: accounts (list of account status dicts), failed_accounts (list).

### Method `InspectorToolkit.aws_inspector_get_security_posture`

Get the overall Inspector v2 security posture for the account.

Orchestrates multiple API calls and computes a weighted security score (0-100).
Score formula: 100 - (CRITICAL*10 + HIGH*5 + MEDIUM*2 + LOW*1), clamped to [0, 100].

`aws_inspector_get_security_posture(weights: Optional[Dict[str, int]] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `weights` | `Optional[Dict[str, int]]` | `None` | Override default severity weights dict {CRITICAL: 10, HIGH: 5, MEDIUM: 2, LOW: 1}. |

Returns: `Dict[str, Any]` — Dict with keys: security_score (0-100), severity_counts, total_active_findings, coverage, enabled_scan_types, weights_used.

### Method `InspectorToolkit.aws_inspector_list_top_vulnerable_resources`

List the most vulnerable resources by weighted Inspector severity.

Aggregates findings by resource ARN, sorts by weighted severity descending,
and returns the top N resources.

`aws_inspector_list_top_vulnerable_resources(resource_type: Optional[str] = None, limit: int = 10, weights: Optional[Dict[str, int]] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resource_type` | `Optional[str]` | `None` | Optional filter by resource type. |
| `limit` | `int` | `10` | Number of top resources to return (default 10). |
| `weights` | `Optional[Dict[str, int]]` | `None` | Override default severity weights dict. |

Returns: `Dict[str, Any]` — Dict with keys: resources (list sorted by weighted_score desc), count (int), weights_used (dict).

### Method `InspectorToolkit.aws_inspector_create_findings_report`

Start an async Amazon Inspector findings report export to S3.

Returns a report_id that can be polled with aws_inspector_get_findings_report_status.
The agent is responsible for deciding when and how often to poll.

`aws_inspector_create_findings_report(s3_bucket: str, s3_key_prefix: str = 'inspector-reports/', kms_key_arn: str = '', report_format: str = 'JSON', severity: Optional[str] = None, resource_type: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `s3_bucket` | `str` |  | Target S3 bucket name. |
| `s3_key_prefix` | `str` | `'inspector-reports/'` | Key prefix for the report in S3 (default 'inspector-reports/'). |
| `kms_key_arn` | `str` | `''` | KMS key ARN for server-side encryption (required by Inspector). |
| `report_format` | `str` | `'JSON'` | Output format — CSV or JSON (default JSON). |
| `severity` | `Optional[str]` | `None` | Optional severity filter for the report. |
| `resource_type` | `Optional[str]` | `None` | Optional resource type filter for the report. |

Returns: `Dict[str, Any]` — Dict with keys: report_id (str), status (str — always 'IN_PROGRESS' on creation).

### Method `InspectorToolkit.aws_inspector_get_findings_report_status`

Poll the status of an Inspector findings report export.

Returns {status: "NOT_FOUND"} if the report ID is unknown — this is expected
behaviour during early polling before the export is registered.

`aws_inspector_get_findings_report_status(report_id: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report_id` | `str` |  | Report ID returned by aws_inspector_create_findings_report. |

Returns: `Dict[str, Any]` — Dict with keys: report_id (str), status (str), and optionally error_code, error_message, destination (dict).

### Method `InspectorToolkit.aws_inspector_create_sbom_export`

Start an async Amazon Inspector SBOM export to S3.

Returns a report_id that can be polled with aws_inspector_get_sbom_export.
The agent is responsible for deciding when and how often to poll.

`aws_inspector_create_sbom_export(s3_bucket: str, s3_key_prefix: str = 'inspector-sboms/', kms_key_arn: str = '', report_format: str = 'CYCLONEDX_1_4', resource_type: Optional[str] = None, repository_name: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `s3_bucket` | `str` |  | Target S3 bucket name. |
| `s3_key_prefix` | `str` | `'inspector-sboms/'` | Key prefix for the SBOM in S3 (default 'inspector-sboms/'). |
| `kms_key_arn` | `str` | `''` | KMS key ARN for server-side encryption (required). |
| `report_format` | `str` | `'CYCLONEDX_1_4'` | SBOM format — CYCLONEDX_1_4 or SPDX_2_3 (default CYCLONEDX_1_4). |
| `resource_type` | `Optional[str]` | `None` | Optional resource type filter for the SBOM. |
| `repository_name` | `Optional[str]` | `None` | Optional ECR repository name filter. |

Returns: `Dict[str, Any]` — Dict with keys: report_id (str), status (str — always 'IN_PROGRESS' on creation).

### Method `InspectorToolkit.aws_inspector_get_sbom_export`

Poll the status of an Inspector SBOM export.

Returns {status: "NOT_FOUND"} if the report ID is unknown — expected during polling.

`aws_inspector_get_sbom_export(report_id: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report_id` | `str` |  | Report ID returned by aws_inspector_create_sbom_export. |

Returns: `Dict[str, Any]` — Dict with keys: report_id (str), status (str), and optionally report_format, s3_destination (dict), error_code, error_message.

## Class `ListCoverageInput`

Input for listing Inspector v2 coverage resources.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `resource_type` | `Optional[str]` |  |  |
| `scan_status` | `Optional[str]` |  | ACTIVE\|INACTIVE |
| `scan_status_reason` | `Optional[str]` |  | e.g. SCAN_ELIGIBILITY_EXPIRED, IMAGE_PULLED_WITH_INVALID_SCAN_TYPE |
| `repository_name` | `Optional[str]` |  |  |
| `limit` | `int` |  |  |
| `next_token` | `Optional[str]` |  |  |

## Class `ListFindingsInput`

Input for listing Inspector v2 findings.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` |  | Max findings (capped at 100 by Inspector) |
| `severity` | `str` |  | CRITICAL\|HIGH\|MEDIUM\|LOW\|INFORMATIONAL\|UNTRIAGED\|ALL |
| `resource_type` | `Optional[str]` |  | AWS_EC2_INSTANCE\|AWS_ECR_CONTAINER_IMAGE\|AWS_ECR_REPOSITORY\|AWS_LAMBDA_FUNCTION\|CODE_REPOSITORY |
| `status` | `str` |  | ACTIVE\|SUPPRESSED\|CLOSED\|ALL |
| `fix_available` | `Optional[str]` |  | YES\|NO\|PARTIAL |
| `repository_name` | `Optional[str]` |  | ECR repository name filter |
| `search_term` | `Optional[str]` |  | Substring match on title / vulnerabilityId |
| `next_token` | `Optional[str]` |  | Pagination cursor from prior call |

## Class `ListTopVulnerableResourcesInput`

Input for listing the most vulnerable resources by weighted severity.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `resource_type` | `Optional[str]` |  |  |
| `limit` | `int` |  |  |
| `weights` | `Optional[Dict[str, int]]` |  |  |

## Alias `tool_schema`

Re-exported from [`parrot_tools.decorators.tool_schema`](ref:parrot_tools.decorators).
