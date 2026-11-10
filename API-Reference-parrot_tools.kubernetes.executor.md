# parrot_tools.kubernetes.executor

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-tools/src/parrot_tools/kubernetes/executor.py)

KubernetesExecutor — async Kubernetes client wrapper.

Wraps kubernetes_asyncio to provide kubectl-like operations for AI agents.
Returns bounded K8sOperationResult projections; never dumps raw API objects.

Mirrors PulumiExecutor pattern but is standalone (does not inherit
BaseExecutor because that is oriented toward Docker/CLI subprocess execution).

kubernetes_asyncio is lazy-imported to avoid cost when the toolkit is not
used. See K8sToolExecutor (parrot/tools/executors/k8s.py) for the same pattern.

## Alias `K8sOperationResult`

Re-exported from [`parrot_tools.kubernetes.config.K8sOperationResult`](API-Reference-parrot_tools.kubernetes.config).

## Alias `KubernetesConfig`

Re-exported from [`parrot_tools.kubernetes.config.KubernetesConfig`](API-Reference-parrot_tools.kubernetes.config).

## Class `KubernetesExecutor`

Async Kubernetes client wrapper.

Wraps kubernetes_asyncio (CoreV1Api, AppsV1Api) to implement read and
mutating operations, returning bounded K8sOperationResult projections.

kubernetes_asyncio is lazy-imported inside _ensure_client() to avoid
import-time cost when the package is not installed.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `KubernetesConfig` |  | KubernetesConfig with kubeconfig path, context, namespace,     in-cluster flag, and timeout. |

### Method `KubernetesExecutor.close`

Close the API client to release connections.

Must be called when the executor is no longer needed to avoid
connection leaks.

`close() -> None`

### Method `KubernetesExecutor.list_pods`

List pods in a namespace with optional label filtering.

`list_pods(namespace: Optional[str] = None, label_selector: Optional[str] = None) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `Optional[str]` | `None` | Target namespace. Defaults to config.namespace. |
| `label_selector` | `Optional[str]` | `None` | Optional label selector (e.g. "app=nginx"). |

Returns: `K8sOperationResult` — K8sOperationResult with bounded pod projections.

### Method `KubernetesExecutor.get_logs`

Get logs from a pod, optionally from a specific container.

`get_logs(pod: str, namespace: Optional[str] = None, container: Optional[str] = None, tail_lines: int = 200) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pod` | `str` |  | Pod name. |
| `namespace` | `Optional[str]` | `None` | Target namespace. Defaults to config.namespace. |
| `container` | `Optional[str]` | `None` | Container name (required for multi-container pods). |
| `tail_lines` | `int` | `200` | Number of lines to return from the end of logs. |

Returns: `K8sOperationResult` — K8sOperationResult with log output truncated to _MAX_LOG_CHARS.

### Method `KubernetesExecutor.describe`

Describe a Kubernetes resource (kubectl describe equivalent).

Supports common kinds: Pod, Deployment, Service, ConfigMap, Secret,
StatefulSet, DaemonSet, ReplicaSet.

`describe(kind: str, name: str, namespace: Optional[str] = None) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  | Resource kind (e.g. "Pod", "Deployment"). |
| `name` | `str` |  | Resource name. |
| `namespace` | `Optional[str]` | `None` | Target namespace. Defaults to config.namespace. |

Returns: `K8sOperationResult` — K8sOperationResult with a summary dict of the resource.

### Method `KubernetesExecutor.get_resources`

List Kubernetes resources by kind with optional label filtering.

Supports common kinds: Pod, Deployment, Service, ConfigMap, Secret,
StatefulSet, DaemonSet, ReplicaSet.

`get_resources(kind: str, namespace: Optional[str] = None, label_selector: Optional[str] = None) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  | Resource kind (e.g. "Deployment", "Service"). |
| `namespace` | `Optional[str]` | `None` | Target namespace. Defaults to config.namespace. |
| `label_selector` | `Optional[str]` | `None` | Optional label selector string. |

Returns: `K8sOperationResult` — K8sOperationResult with bounded resource projections.

### Method `KubernetesExecutor.apply_manifest`

Create Kubernetes resources from a manifest YAML string.

Parses the YAML manifest and creates each resource. On conflict
(409 Already Exists), the resource is skipped (not patched).
Supports multi-document YAML (separated by ---).

`apply_manifest(manifest_yaml: str, namespace: Optional[str] = None) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manifest_yaml` | `str` |  | YAML string of the manifest to apply. |
| `namespace` | `Optional[str]` | `None` | Target namespace override. Defaults to config.namespace        or the namespace in the manifest. |

Returns: `K8sOperationResult` — K8sOperationResult with a list of created/skipped resources.

### Method `KubernetesExecutor.scale_deployment`

Scale a Deployment to the specified number of replicas.

`scale_deployment(name: str, replicas: int, namespace: Optional[str] = None) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Deployment name. |
| `replicas` | `int` |  | Desired number of replicas (must be >= 0). |
| `namespace` | `Optional[str]` | `None` | Target namespace. Defaults to config.namespace. |

Returns: `K8sOperationResult` — K8sOperationResult confirming the scale operation.

### Method `KubernetesExecutor.delete_resource`

Delete a Kubernetes resource by kind and name.

Supports common kinds: Pod, Deployment, Service, ConfigMap, Secret,
StatefulSet, DaemonSet, ReplicaSet.

`delete_resource(kind: str, name: str, namespace: Optional[str] = None) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  | Resource kind (e.g. "Pod", "Deployment"). |
| `name` | `str` |  | Resource name. |
| `namespace` | `Optional[str]` | `None` | Target namespace. Defaults to config.namespace. |

Returns: `K8sOperationResult` — K8sOperationResult confirming deletion.

### Method `KubernetesExecutor.rollout_restart`

Restart a Deployment by patching its pod template annotation.

Equivalent to kubectl rollout restart deployment/<name>.
Patches spec.template.metadata.annotations with a restart timestamp,
triggering a rolling update without changing the container spec.

`rollout_restart(name: str, namespace: Optional[str] = None) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Deployment name. |
| `namespace` | `Optional[str]` | `None` | Target namespace. Defaults to config.namespace. |

Returns: `K8sOperationResult` — K8sOperationResult confirming the restart was triggered.
