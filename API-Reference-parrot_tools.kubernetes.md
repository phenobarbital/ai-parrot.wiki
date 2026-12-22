# parrot_tools.kubernetes

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/kubernetes/__init__.py)

Kubernetes Toolkit for AI-Parrot agents.

Provides kubectl-like cluster management operations as agent tools.
Read operations (list_pods, get_logs, describe, get) require no grant.
Mutating operations (apply_manifest, scale_deployment, delete_resource,
rollout_restart) carry routing_meta["requires_grant"] = True for FEAT-211
governance integration.

## Alias `K8sOperationResult`

Re-exported from [`parrot_tools.kubernetes.config.K8sOperationResult`](API-Reference-parrot_tools.kubernetes.config).

## Alias `KubernetesConfig`

Re-exported from [`parrot_tools.kubernetes.config.KubernetesConfig`](API-Reference-parrot_tools.kubernetes.config).

## Alias `KubernetesExecutor`

Re-exported from [`parrot_tools.kubernetes.executor.KubernetesExecutor`](API-Reference-parrot_tools.kubernetes.executor).

## Alias `KubernetesToolkit`

Re-exported from [`parrot_tools.kubernetes.toolkit.KubernetesToolkit`](API-Reference-parrot_tools.kubernetes.toolkit).
