# parrot_tools.kubernetes.toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/kubernetes/toolkit.py)

KubernetesToolkit — AbstractToolkit exposing kubectl-like agent tools.

Mirrors PulumiToolkit pattern: inherits AbstractToolkit, builds a
KubernetesExecutor from a KubernetesConfig, and exposes each async public
method as a tool via get_tools().

Read operations (k8s_list_pods, k8s_get_logs, k8s_describe, k8s_get) carry
no grant requirement.

Mutating operations (k8s_apply_manifest, k8s_scale_deployment,
k8s_delete_resource, k8s_rollout_restart) carry
routing_meta={"requires_grant": True, "grant_scope": "k8s:write"}
for FEAT-211 governance integration.

Note on routing_meta: FEAT-211 (GrantGuard in ToolManager) will gate
mutating tools when wired. Without FEAT-211, mutating tools behave like
any other tool — no gating occurs. This toolkit only MARKS the metadata.

## Alias `AbstractToolkit`

Re-exported from `parrot_tools.toolkit.AbstractToolkit`.

## Alias `K8sOperationResult`

Re-exported from [`parrot_tools.kubernetes.config.K8sOperationResult`](API-Reference-parrot_tools.kubernetes.config).

## Alias `KubernetesConfig`

Re-exported from [`parrot_tools.kubernetes.config.KubernetesConfig`](API-Reference-parrot_tools.kubernetes.config).

## Alias `KubernetesExecutor`

Re-exported from [`parrot_tools.kubernetes.executor.KubernetesExecutor`](API-Reference-parrot_tools.kubernetes.executor).

## Class `KubernetesToolkit`

Kubernetes cluster management toolkit.

Exposes kubectl-like operations as agent tools. Each public async method
with prefix k8s_ is automatically discovered by AbstractToolkit.get_tools()
and returned as a separate tool.

Read operations (no grant required):
    - k8s_list_pods: List pods in a namespace
    - k8s_get_logs: Get logs from a pod
    - k8s_describe: Describe a Kubernetes resource
    - k8s_get: List resources by kind

Mutating operations (requires_grant=True via routing_meta — FEAT-211):
    - k8s_apply_manifest: Apply a YAML manifest
    - k8s_scale_deployment: Scale a deployment's replicas
    - k8s_delete_resource: Delete a Kubernetes resource
    - k8s_rollout_restart: Restart a deployment (rolling)

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Optional[KubernetesConfig]` | `None` | KubernetesConfig with connection settings. Uses defaults     if not provided (kubeconfig from default location). |
| `**kwargs` |  | `{}` | Additional arguments passed to AbstractToolkit. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `exclude_tools` | `tuple[str, ...]` |  |

### Method `KubernetesToolkit.close`

Close the underlying Kubernetes API client.

Call this when the toolkit is no longer needed to release connections.
This method is excluded from tool generation (see exclude_tools).

`close() -> None`

### Method `KubernetesToolkit.k8s_list_pods`

List pods in a namespace with optional label selector filtering.

`k8s_list_pods(namespace: Optional[str] = None, label_selector: Optional[str] = None) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `Optional[str]` | `None` | Target namespace. Defaults to the configured namespace. |
| `label_selector` | `Optional[str]` | `None` | Label selector string (e.g. "app=nginx,env=prod"). |

Returns: `K8sOperationResult` — K8sOperationResult with a list of pods (name, phase, node, ready).

### Method `KubernetesToolkit.k8s_get_logs`

Get logs from a pod, optionally from a specific container.

Logs are truncated to prevent flooding the LLM context window.

`k8s_get_logs(pod: str, namespace: Optional[str] = None, container: Optional[str] = None, tail_lines: int = 200) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pod` | `str` |  | Pod name. |
| `namespace` | `Optional[str]` | `None` | Target namespace. Defaults to the configured namespace. |
| `container` | `Optional[str]` | `None` | Container name (required for multi-container pods). |
| `tail_lines` | `int` | `200` | Number of log lines to return from the end. Default 200. |

Returns: `K8sOperationResult` — K8sOperationResult with the log text (truncated if too large).

### Method `KubernetesToolkit.k8s_describe`

Describe a Kubernetes resource (kubectl describe equivalent).

Supported kinds: Pod, Deployment, Service, ConfigMap, Secret,
StatefulSet, DaemonSet, ReplicaSet.

`k8s_describe(kind: str, name: str, namespace: Optional[str] = None) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  | Resource kind (e.g. "Pod", "Deployment", "Service"). |
| `name` | `str` |  | Resource name. |
| `namespace` | `Optional[str]` | `None` | Target namespace. Defaults to the configured namespace. |

Returns: `K8sOperationResult` — K8sOperationResult with a summary dict of the resource.

### Method `KubernetesToolkit.k8s_get`

List Kubernetes resources by kind with optional label filtering.

Supported kinds: Pod, Deployment, Service, ConfigMap, Secret,
StatefulSet, DaemonSet.

`k8s_get(kind: str, namespace: Optional[str] = None, label_selector: Optional[str] = None) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  | Resource kind (e.g. "Deployment", "Service", "Pod"). |
| `namespace` | `Optional[str]` | `None` | Target namespace. Defaults to the configured namespace. |
| `label_selector` | `Optional[str]` | `None` | Label selector string (e.g. "app=nginx"). |

Returns: `K8sOperationResult` — K8sOperationResult with a list of bounded resource projections.

### Method `KubernetesToolkit.k8s_apply_manifest`

Apply a Kubernetes manifest YAML string to the cluster.

Equivalent to kubectl apply -f. Supports multi-document YAML.
Mutating operation — requires grant approval (FEAT-211).

`k8s_apply_manifest(manifest_yaml: str, namespace: Optional[str] = None) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manifest_yaml` | `str` |  | YAML string of the manifest to apply. May contain multiple documents separated by ---. |
| `namespace` | `Optional[str]` | `None` | Target namespace override. Defaults to the namespace        in the manifest or the configured namespace. |

Returns: `K8sOperationResult` — K8sOperationResult with a list of applied/updated resources.

### Method `KubernetesToolkit.k8s_scale_deployment`

Scale a Deployment to the specified number of replicas.

Equivalent to kubectl scale deployment <name> --replicas=<n>.
Mutating operation — requires grant approval (FEAT-211).

`k8s_scale_deployment(name: str, replicas: int, namespace: Optional[str] = None) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Deployment name. |
| `replicas` | `int` |  | Desired number of replicas (must be >= 0). |
| `namespace` | `Optional[str]` | `None` | Target namespace. Defaults to the configured namespace. |

Returns: `K8sOperationResult` — K8sOperationResult confirming the scale operation.

### Method `KubernetesToolkit.k8s_delete_resource`

Delete a Kubernetes resource by kind and name.

Equivalent to kubectl delete <kind> <name>.
Mutating operation — requires grant approval (FEAT-211).

Supported kinds: Pod, Deployment, Service, ConfigMap, Secret,
StatefulSet, DaemonSet.

WARNING: This operation is destructive and cannot be undone.

`k8s_delete_resource(kind: str, name: str, namespace: Optional[str] = None) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  | Resource kind (e.g. "Pod", "Deployment"). |
| `name` | `str` |  | Resource name. |
| `namespace` | `Optional[str]` | `None` | Target namespace. Defaults to the configured namespace. |

Returns: `K8sOperationResult` — K8sOperationResult confirming deletion.

### Method `KubernetesToolkit.k8s_rollout_restart`

Restart a Deployment by patching its pod template annotation.

Equivalent to kubectl rollout restart deployment/<name>.
Triggers a rolling update without changing the container spec.
Mutating operation — requires grant approval (FEAT-211).

`k8s_rollout_restart(name: str, namespace: Optional[str] = None) -> K8sOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Deployment name. |
| `namespace` | `Optional[str]` | `None` | Target namespace. Defaults to the configured namespace. |

Returns: `K8sOperationResult` — K8sOperationResult confirming the restart was triggered.
