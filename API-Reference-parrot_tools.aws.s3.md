# parrot_tools.aws.s3

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/aws/s3.py)

AWS S3 Toolkit for AI-Parrot.

Provides inspection and security analysis of S3 buckets.

## Alias `AbstractToolkit`

Re-exported from [`parrot_tools.toolkit.AbstractToolkit`](ref:parrot_tools.toolkit).

## Class `AnalyzeBucketSecurityInput`

Input for analyzing S3 bucket security configuration.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `bucket_name` | `str` |  | Name of the S3 bucket to analyze |

## Class `FindPublicBucketsInput`

Input for finding publicly accessible S3 buckets.

## Class `GetBucketDetailsInput`

Input for getting detailed S3 bucket information.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `bucket_name` | `str` |  | Name of the S3 bucket |

## Class `ListBucketsInput`

Input for listing S3 buckets.

## Class `S3Toolkit`

Toolkit for inspecting and analyzing AWS S3 buckets.

Available Operations:
- aws_s3_list_buckets: List all S3 buckets
- aws_s3_get_bucket_details: Get detailed bucket information
- aws_s3_analyze_bucket_security: Analyze bucket security config
- aws_s3_find_public_buckets: Find publicly accessible buckets

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aws_id` | `str` | `'default'` |  |
| `region_name` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `S3Toolkit.aws_s3_list_buckets`

List all S3 buckets in the AWS account.

`aws_s3_list_buckets() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `S3Toolkit.aws_s3_get_bucket_details`

Get detailed information about a specific S3 bucket.

`aws_s3_get_bucket_details(bucket_name: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bucket_name` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `S3Toolkit.aws_s3_analyze_bucket_security`

Analyze the security configuration of an S3 bucket.

`aws_s3_analyze_bucket_security(bucket_name: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bucket_name` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `S3Toolkit.aws_s3_find_public_buckets`

Find all publicly accessible S3 buckets in the account.

`aws_s3_find_public_buckets() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Alias `tool_schema`

Re-exported from [`parrot_tools.decorators.tool_schema`](ref:parrot_tools.decorators).
