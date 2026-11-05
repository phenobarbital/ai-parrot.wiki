# parrot_tools.aws.iam

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/aws/iam.py)

AWS IAM Toolkit for AI-Parrot.

Provides inspection of IAM roles, users, policies, and access keys.

## Alias `AbstractToolkit`

Re-exported from [`parrot_tools.toolkit.AbstractToolkit`](ref:parrot_tools.toolkit).

## Class `FindAccessKeyInput`

Input for finding the owner of an access key.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `access_key_id` | `str` |  | The access key ID to search for |

## Class `GetPolicyDetailsInput`

Input for getting IAM policy details.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `policy_arn` | `str` |  | ARN of the IAM policy |
| `include_versions` | `bool` |  | Whether to include all policy versions |

## Class `GetRoleInput`

Input for getting IAM role details.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `role_name` | `str` |  | Name of the IAM role |

## Class `GetUserInput`

Input for getting IAM user details.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_name` | `str` |  | Name of the IAM user |

## Class `IAMToolkit`

Toolkit for inspecting AWS IAM roles, users, policies, and access keys.

Available Operations:
- aws_iam_list_roles: List IAM roles
- aws_iam_get_role: Get detailed role information
- aws_iam_list_users: List IAM users
- aws_iam_get_user: Get detailed user information
- aws_iam_get_policy_details: Get policy details by ARN
- aws_iam_find_access_key: Find which user owns an access key
- aws_iam_list_active_access_keys: List all active access keys

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aws_id` | `str` | `'default'` |  |
| `region_name` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `IAMToolkit.aws_iam_list_roles`

List IAM roles in the AWS account.

`aws_iam_list_roles(max_items: int = 100, path_prefix: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_items` | `int` | `100` |  |
| `path_prefix` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `IAMToolkit.aws_iam_get_role`

Get detailed information about an IAM role including trust policy.

`aws_iam_get_role(role_name: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `role_name` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `IAMToolkit.aws_iam_list_users`

List IAM users in the AWS account.

`aws_iam_list_users(max_items: int = 100, path_prefix: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_items` | `int` | `100` |  |
| `path_prefix` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `IAMToolkit.aws_iam_get_user`

Get detailed information about an IAM user.

`aws_iam_get_user(user_name: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_name` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `IAMToolkit.aws_iam_get_policy_details`

Get detailed information about an IAM policy.

`aws_iam_get_policy_details(policy_arn: str, include_versions: bool = False) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy_arn` | `str` |  |  |
| `include_versions` | `bool` | `False` |  |

Returns: `Dict[str, Any]`

### Method `IAMToolkit.aws_iam_find_access_key`

Find which IAM user owns a specific access key.

`aws_iam_find_access_key(access_key_id: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `access_key_id` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `IAMToolkit.aws_iam_list_active_access_keys`

List all active IAM access keys across all users.

`aws_iam_list_active_access_keys() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Class `ListActiveAccessKeysInput`

Input for listing all active access keys.

## Class `ListRolesInput`

Input for listing IAM roles.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_items` | `int` |  | Maximum number of roles to return |
| `path_prefix` | `Optional[str]` |  | Filter roles by path prefix |

## Class `ListUsersInput`

Input for listing IAM users.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_items` | `int` |  | Maximum number of users to return |
| `path_prefix` | `Optional[str]` |  | Filter users by path prefix |

## Alias `tool_schema`

Re-exported from [`parrot_tools.decorators.tool_schema`](ref:parrot_tools.decorators).
