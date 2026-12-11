# parrot.semantic.bootstrap

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-semantic/src/parrot/semantic/bootstrap.py)

Trusted stdio-only semantic toolkit bootstrap; never an HTTP identity fallback.

## Alias `DataPlanePolicyGuard`

Re-exported from [`parrot.auth.DataPlanePolicyGuard`](API-Reference-parrot.auth).

## Class `LocalSemanticLayerToolkit`

Stdio-local subclass that builds its configured PBAC guard at startup.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `static_subject` | `StaticSubject \| dict[str, Any]` |  | Trusted host configuration for the sole local operator. |
| `agent_id` | `str` |  | Host-configured semantic agent identifier. |
| `guard_factory` | `str` |  | Dotted host factory that creates a PBAC guard. |
| `guard_factory_kwargs` | `dict[str, Any] \| None` | `None` | Non-secret host configuration for the factory. |
| `**kwargs` | `Any` | `{}` | Ordinary :class:`SemanticLayerToolkit` constructor settings. |

## Class `LocalSemanticToolkitTool`

Bind the immutable local operator identity around one tool call.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `local_toolkit` | `'LocalSemanticLayerToolkit'` |  |  |
| `**kwargs` | `Any` | `{}` |  |

## Alias `PermissionContext`

Re-exported from [`parrot.auth.PermissionContext`](API-Reference-parrot.auth).

## Alias `RlsRegistry`

Re-exported from [`parrot.auth.RlsRegistry`](API-Reference-parrot.auth).

## Alias `SemanticAccessError`

Re-exported from [`parrot.semantic.errors.SemanticAccessError`](API-Reference-parrot.semantic.errors).

## Alias `SemanticLayerToolkit`

Re-exported from [`parrot.semantic.toolkit.SemanticLayerToolkit`](API-Reference-parrot.semantic.toolkit).

## Alias `SemanticPolicyError`

Re-exported from [`parrot.semantic.errors.SemanticPolicyError`](API-Reference-parrot.semantic.errors).

## Alias `SemanticRequestIdentity`

Re-exported from [`parrot.semantic.context.SemanticRequestIdentity`](API-Reference-parrot.semantic.context).

## Class `StaticSubject`

Trusted local operator identity, never accepted as a tool argument.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `tenant_id` | `str` |  |  |
| `roles` | `list[str]` |  |  |
| `metadata` | `dict[str, Any]` |  |  |

## Alias `ToolkitTool`

Re-exported from [`parrot.tools.toolkit.ToolkitTool`](API-Reference-parrot.tools.toolkit).

## Alias `UserSession`

Re-exported from [`parrot.auth.UserSession`](API-Reference-parrot.auth).

## Alias `bind_semantic_context`

Re-exported from [`parrot.semantic.context.bind_semantic_context`](API-Reference-parrot.semantic.context).

## Alias `current_identity`

Re-exported from [`parrot.semantic.context.current_identity`](API-Reference-parrot.semantic.context).

## Alias `current_pctx`

Re-exported from [`parrot.semantic.context.current_pctx`](API-Reference-parrot.semantic.context).
