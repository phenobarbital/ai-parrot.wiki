# parrot.interfaces.aws

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/interfaces/aws.py)

AWS Interface for AI-Parrot
Provides async context manager for AWS service clients using aioboto3

## Class `AWSInterface`

Base interface for AWS services using aioboto3.

Provides async context manager for creating service clients.
Handles credential management and session lifecycle.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aws_id` | `str` | `'default'` | Identifier for credentials in AWS_CREDENTIALS dict |
| `region_name` | `Optional[str]` | `None` | AWS region (overrides credentials config) |
| `credentials` | `Optional[Dict[str, Any]]` | `None` | Direct credential dict (overrides aws_id lookup) |
| `**kwargs` |  | `{}` | Additional boto3 session parameters |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `region` | `str` | Get configured AWS region |

### Method `AWSInterface.client`

Async context manager for AWS service client.

`client(service_name: str, **kwargs) -> AsyncIterator[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service_name` | `str` |  | AWS service name (e.g., 's3', 'cloudwatch', 'logs') |
| `**kwargs` |  | `{}` | Additional client configuration |

Returns: `AsyncIterator[Any]`

### Method `AWSInterface.resource`

Async context manager for AWS service resource.

`resource(service_name: str, **kwargs) -> AsyncIterator[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service_name` | `str` |  | AWS service name (e.g., 's3', 'dynamodb') |
| `**kwargs` |  | `{}` | Additional resource configuration |

Returns: `AsyncIterator[Any]`

### Method `AWSInterface.validate_credentials`

Validate AWS credentials by making a simple API call.

`validate_credentials() -> bool`

Returns: `bool` — True if credentials are valid, False otherwise

### Method `AWSInterface.get_caller_identity`

Get AWS caller identity information.

`get_caller_identity() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — Dict with UserId, Account, and Arn

## Alias `AWS_ACCESS_KEY`

Re-exported from [`parrot.conf.AWS_ACCESS_KEY`](API-Reference-parrot.conf).

## Alias `AWS_CREDENTIALS`

Re-exported from [`parrot.conf.AWS_CREDENTIALS`](API-Reference-parrot.conf).

## Alias `AWS_REGION_NAME`

Re-exported from [`parrot.conf.AWS_REGION_NAME`](API-Reference-parrot.conf).

## Alias `AWS_SECRET_KEY`

Re-exported from [`parrot.conf.AWS_SECRET_KEY`](API-Reference-parrot.conf).
