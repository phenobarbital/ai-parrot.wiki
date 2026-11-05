# parrot_tools.aws.ec2

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/aws/ec2.py)

AWS EC2 Toolkit for AI-Parrot.

Provides inspection of EC2 instances, security groups, VPCs, subnets,
and route tables for operations and security analysis.

## Alias `AbstractToolkit`

Re-exported from [`parrot_tools.toolkit.AbstractToolkit`](ref:parrot_tools.toolkit).

## Class `DescribeInstancesInput`

Input for describing specific EC2 instances.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `instance_ids` | `List[str]` |  | EC2 instance IDs to describe |

## Class `EC2Toolkit`

Toolkit for inspecting AWS EC2 instances, security groups, and networking.

Available Operations:
- aws_ec2_list_instances: List instances with filters
- aws_ec2_describe_instances: Describe specific instances
- aws_ec2_list_security_groups: List security groups
- aws_ec2_find_public_security_groups: Find SGs with 0.0.0.0/0 rules
- aws_ec2_list_vpcs: List VPCs
- aws_ec2_list_subnets: List subnets
- aws_ec2_list_route_tables: List route tables
- aws_ec2_find_resource_by_ip: Find resources by IP

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aws_id` | `str` | `'default'` |  |
| `region_name` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `EC2Toolkit.aws_ec2_list_instances`

List EC2 instances with optional state filter.

`aws_ec2_list_instances(state: str = 'running', limit: int = 100, next_token: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `str` | `'running'` |  |
| `limit` | `int` | `100` |  |
| `next_token` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `EC2Toolkit.aws_ec2_describe_instances`

Describe specific EC2 instances by ID.

`aws_ec2_describe_instances(instance_ids: List[str]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `instance_ids` | `List[str]` |  |  |

Returns: `Dict[str, Any]`

### Method `EC2Toolkit.aws_ec2_list_security_groups`

List EC2 security groups.

`aws_ec2_list_security_groups(limit: int = 100, vpc_id: Optional[str] = None, next_token: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `100` |  |
| `vpc_id` | `Optional[str]` | `None` |  |
| `next_token` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `EC2Toolkit.aws_ec2_find_public_security_groups`

Find security groups with public internet access (0.0.0.0/0).

`aws_ec2_find_public_security_groups(port: Optional[int] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `port` | `Optional[int]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `EC2Toolkit.aws_ec2_list_vpcs`

List VPCs in the account.

`aws_ec2_list_vpcs(limit: int = 50) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `50` |  |

Returns: `Dict[str, Any]`

### Method `EC2Toolkit.aws_ec2_list_subnets`

List subnets, optionally filtered by VPC.

`aws_ec2_list_subnets(vpc_id: Optional[str] = None, limit: int = 100) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `vpc_id` | `Optional[str]` | `None` |  |
| `limit` | `int` | `100` |  |

Returns: `Dict[str, Any]`

### Method `EC2Toolkit.aws_ec2_list_route_tables`

List route tables, optionally filtered by VPC.

`aws_ec2_list_route_tables(vpc_id: Optional[str] = None, limit: int = 100) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `vpc_id` | `Optional[str]` | `None` |  |
| `limit` | `int` | `100` |  |

Returns: `Dict[str, Any]`

### Method `EC2Toolkit.aws_ec2_find_resource_by_ip`

Find AWS resources associated with a specific IP address.

`aws_ec2_find_resource_by_ip(ip_address: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ip_address` | `str` |  |  |

Returns: `Dict[str, Any]`

## Class `FindPublicSecurityGroupsInput`

Input for finding security groups with public access.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `port` | `Optional[int]` |  | Specific port to check for public access (e.g. 22, 3389) |

## Class `FindResourceByIPInput`

Input for finding AWS resources by IP address.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ip_address` | `str` |  | IP address to search for (public or private) |

## Class `ListInstancesInput`

Input for listing EC2 instances.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `str` |  | Filter by state: running, stopped, terminated, etc. |
| `limit` | `int` |  | Maximum number of instances |
| `next_token` | `Optional[str]` |  | Pagination token |

## Class `ListRouteTablesInput`

Input for listing route tables.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `vpc_id` | `Optional[str]` |  | Filter by VPC ID |
| `limit` | `int` |  | Maximum number of route tables |

## Class `ListSecurityGroupsInput`

Input for listing EC2 security groups.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` |  | Maximum number of security groups |
| `vpc_id` | `Optional[str]` |  | Filter by VPC ID |
| `next_token` | `Optional[str]` |  | Pagination token |

## Class `ListSubnetsInput`

Input for listing subnets.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `vpc_id` | `Optional[str]` |  | Filter by VPC ID |
| `limit` | `int` |  | Maximum number of subnets |

## Class `ListVPCsInput`

Input for listing VPCs.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` |  | Maximum number of VPCs |

## Alias `tool_schema`

Re-exported from [`parrot_tools.decorators.tool_schema`](ref:parrot_tools.decorators).
