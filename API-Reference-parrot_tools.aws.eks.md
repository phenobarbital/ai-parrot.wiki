# parrot_tools.aws.eks

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/aws/eks.py)

AWS EKS Toolkit for AI-Parrot.

Provides inspection of EKS Kubernetes clusters, nodegroups, and pods.

## Alias `AbstractToolkit`

Re-exported from [`parrot_tools.toolkit.AbstractToolkit`](ref:parrot_tools.toolkit).

## Class `DescribeClusterInput`

Input for describing an EKS cluster.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_name` | `str` |  | EKS cluster name |

## Class `DescribeFargateProfileInput`

Input for describing an EKS Fargate profile.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_name` | `str` |  | EKS cluster name |
| `fargate_profile_name` | `str` |  | EKS Fargate profile name |

## Class `DescribeNodegroupInput`

Input for describing an EKS nodegroup.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_name` | `str` |  | EKS cluster name |
| `nodegroup_name` | `str` |  | EKS nodegroup name |

## Class `EKSToolkit`

Toolkit for inspecting AWS EKS Kubernetes clusters.

Each public method is exposed as a separate tool with the `aws_eks_` prefix.

Available Operations:
- aws_eks_list_clusters: List EKS clusters
- aws_eks_describe_cluster: Get EKS cluster details
- aws_eks_list_nodegroups: List EKS nodegroups
- aws_eks_describe_nodegroup: Get nodegroup details
- aws_eks_list_fargate_profiles: List EKS Fargate profiles
- aws_eks_describe_fargate_profile: Get Fargate profile details
- aws_eks_list_pods: List Kubernetes pods

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aws_id` | `str` | `'default'` |  |
| `region_name` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `EKSToolkit.aws_eks_list_clusters`

List all EKS clusters in the AWS account.

`aws_eks_list_clusters() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `EKSToolkit.aws_eks_describe_cluster`

Get details for a specific EKS cluster.

`aws_eks_describe_cluster(cluster_name: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_name` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `EKSToolkit.aws_eks_list_nodegroups`

List EKS nodegroups for a cluster.

`aws_eks_list_nodegroups(cluster_name: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_name` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `EKSToolkit.aws_eks_describe_nodegroup`

Get details for a specific EKS nodegroup.

`aws_eks_describe_nodegroup(cluster_name: str, nodegroup_name: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_name` | `str` |  |  |
| `nodegroup_name` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `EKSToolkit.aws_eks_list_fargate_profiles`

List EKS Fargate profiles for a cluster.

`aws_eks_list_fargate_profiles(cluster_name: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_name` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `EKSToolkit.aws_eks_describe_fargate_profile`

Get details for a specific EKS Fargate profile.

`aws_eks_describe_fargate_profile(cluster_name: str, fargate_profile_name: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_name` | `str` |  |  |
| `fargate_profile_name` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `EKSToolkit.aws_eks_list_pods`

List Kubernetes pods in an EKS cluster.

`aws_eks_list_pods(cluster_name: str, namespace: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_name` | `str` |  |  |
| `namespace` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

## Class `ListClustersInput`

Input for listing EKS clusters.

## Class `ListFargateProfilesInput`

Input for listing EKS Fargate profiles.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_name` | `str` |  | EKS cluster name |

## Class `ListNodegroupsInput`

Input for listing EKS nodegroups.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_name` | `str` |  | EKS cluster name |

## Class `ListPodsInput`

Input for listing Kubernetes pods in an EKS cluster.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_name` | `str` |  | EKS cluster name |
| `namespace` | `Optional[str]` |  | Kubernetes namespace to filter pods (default: all) |

## Alias `tool_schema`

Re-exported from [`parrot_tools.decorators.tool_schema`](ref:parrot_tools.decorators).
