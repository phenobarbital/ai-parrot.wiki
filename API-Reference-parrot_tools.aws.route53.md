# parrot_tools.aws.route53

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/aws/route53.py)

AWS Route53 Toolkit for AI-Parrot.

Provides inspection and management of Route53 hosted zones, DNS records,
health checks and traffic policies.

## Alias `AbstractToolkit`

Re-exported from [`parrot_tools.toolkit.AbstractToolkit`](ref:parrot_tools.toolkit).

## Class `CreateHostedZoneInput`

Input for creating a new hosted zone.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `domain_name` | `str` |  | Domain name for the hosted zone (e.g. 'example.com') |
| `comment` | `Optional[str]` |  | Comment to associate with the hosted zone |
| `is_private` | `bool` |  | Whether to create a private hosted zone |
| `vpc_id` | `Optional[str]` |  | VPC ID to associate with a private hosted zone (required when is_private=True) |
| `vpc_region` | `Optional[str]` |  | VPC region (required when is_private=True and vpc_id is specified) |

## Class `GetHostedZoneDetailsInput`

Input for getting hosted zone details.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `zone_id` | `str` |  | Route53 hosted zone ID (e.g. '/hostedzone/Z1234567890' or 'Z1234567890') |

## Class `ListHealthChecksInput`

Input for listing Route53 health checks.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` |  | Maximum number of health checks to return |
| `next_token` | `Optional[str]` |  | Pagination token from a previous response |

## Class `ListHostedZonesInput`

Input for listing Route53 hosted zones.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` |  | Maximum number of hosted zones to return |
| `next_token` | `Optional[str]` |  | Pagination token from a previous response |

## Class `ListResourceRecordSetsInput`

Input for listing DNS records in a hosted zone.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `zone_id` | `str` |  | Route53 hosted zone ID |
| `record_type` | `Optional[str]` |  | DNS record type filter (A, AAAA, CNAME, MX, NS, SOA, TXT, etc.) |
| `record_name` | `Optional[str]` |  | DNS record name filter (e.g. 'api.example.com') |
| `limit` | `int` |  | Maximum number of records to return |
| `next_token` | `Optional[str]` |  | Pagination token from a previous response |

## Class `ListTrafficPoliciesInput`

Input for listing Route53 traffic policies.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` |  | Maximum number of policies to return |
| `next_token` | `Optional[str]` |  | Pagination token from a previous response |

## Class `Route53Toolkit`

Toolkit for managing AWS Route53 hosted zones, DNS records and health checks.

Each public method is exposed as a separate tool with the `aws_route53_` prefix.

Available Operations:
- aws_route53_list_hosted_zones: List hosted zones with pagination
- aws_route53_get_hosted_zone_details: Get hosted zone details
- aws_route53_list_resource_record_sets: List DNS records for a zone
- aws_route53_list_health_checks: List health checks
- aws_route53_list_traffic_policies: List traffic policies
- aws_route53_create_hosted_zone: Create a new hosted zone

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aws_id` | `str` | `'default'` |  |
| `region_name` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `Route53Toolkit.aws_route53_list_hosted_zones`

List Route53 hosted zones with pagination.

`aws_route53_list_hosted_zones(limit: int = 100, next_token: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `100` |  |
| `next_token` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `Route53Toolkit.aws_route53_get_hosted_zone_details`

Get details for a specific hosted zone.

`aws_route53_get_hosted_zone_details(zone_id: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `zone_id` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `Route53Toolkit.aws_route53_list_resource_record_sets`

List DNS records in a hosted zone with optional filtering.

`aws_route53_list_resource_record_sets(zone_id: str, record_type: Optional[str] = None, record_name: Optional[str] = None, limit: int = 100, next_token: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `zone_id` | `str` |  |  |
| `record_type` | `Optional[str]` | `None` |  |
| `record_name` | `Optional[str]` | `None` |  |
| `limit` | `int` | `100` |  |
| `next_token` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `Route53Toolkit.aws_route53_list_health_checks`

List Route53 health checks with pagination.

`aws_route53_list_health_checks(limit: int = 100, next_token: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `100` |  |
| `next_token` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `Route53Toolkit.aws_route53_list_traffic_policies`

List Route53 traffic policies with pagination.

`aws_route53_list_traffic_policies(limit: int = 100, next_token: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `100` |  |
| `next_token` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `Route53Toolkit.aws_route53_create_hosted_zone`

Create a new Route53 hosted zone.

Requires appropriate IAM permissions (route53:CreateHostedZone).
For private zones, vpc_id and vpc_region are required.

`aws_route53_create_hosted_zone(domain_name: str, comment: Optional[str] = None, is_private: bool = False, vpc_id: Optional[str] = None, vpc_region: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `domain_name` | `str` |  |  |
| `comment` | `Optional[str]` | `None` |  |
| `is_private` | `bool` | `False` |  |
| `vpc_id` | `Optional[str]` | `None` |  |
| `vpc_region` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

## Alias `tool_schema`

Re-exported from [`parrot_tools.decorators.tool_schema`](ref:parrot_tools.decorators).
