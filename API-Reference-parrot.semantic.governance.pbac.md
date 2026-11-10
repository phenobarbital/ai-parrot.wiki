# parrot.semantic.governance.pbac

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-semantic/src/parrot/semantic/governance/pbac.py)

Two-phase PBAC gate over DataPlanePolicyGuard — never reaches its fail-open branch.

## Alias `AuthorizationRequired`

Re-exported from [`parrot.auth.exceptions.AuthorizationRequired`](API-Reference-parrot.auth.exceptions).

## Alias `DataPlanePolicyGuard`

Re-exported from [`parrot.auth.DataPlanePolicyGuard`](API-Reference-parrot.auth).

## Alias `LoadedModel`

Re-exported from [`parrot.semantic.loader.LoadedModel`](API-Reference-parrot.semantic.loader).

## Class `PbacGate`

Fail-closed adapter around the core data-plane policy guard.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `guard` | `DataPlanePolicyGuard \| None` |  | Core policy guard configured by the host application. |

### Method `PbacGate.authorize_manifest`

Authorize a model's complete declared resource manifest.

`authorize_manifest(ctx: PermissionContext | None, model: LoadedModel) -> PhysicalResources`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `PermissionContext \| None` |  | Trusted request permission context. |
| `model` | `LoadedModel` |  | Fully loaded semantic model. |

Returns: `PhysicalResources` — The authorized manifest for the post-compilation subset check.

Raises:

- `SemanticAccessError` — If authorization cannot be completed.

### Method `PbacGate.authorize`

Authorize resources while closing every core fail-open path.

`authorize(ctx: PermissionContext | None, resources: PhysicalResources, *, governed: bool, manifest: PhysicalResources | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `PermissionContext \| None` |  | Trusted request permission context. |
| `resources` | `PhysicalResources` |  | Physical resources used by the qualified query. |
| `governed` | `bool` |  | Whether the model opted into governance. |
| `manifest` | `PhysicalResources \| None` | `None` | Previously authorized pre-compilation manifest. |

Raises:

- `SemanticAccessError` — On absent identity, unavailable PBAC, manifest
mismatch, or policy denial.

## Alias `PermissionContext`

Re-exported from [`parrot.auth.PermissionContext`](API-Reference-parrot.auth).

## Alias `PhysicalResources`

Re-exported from [`parrot.tools.dataset_manager.sources.resolver.PhysicalResources`](API-Reference-parrot.tools.dataset_manager.sources.resolver).

## Alias `SemanticAccessError`

Re-exported from [`parrot.semantic.errors.SemanticAccessError`](API-Reference-parrot.semantic.errors).

## Function `resources_from_ast`

Resolve physical tables from a qualified AST, excluding CTE aliases.

`resources_from_ast(tree: exp.Expression, driver: str) -> PhysicalResources`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `exp.Expression` |  | Qualified sqlglot expression. |
| `driver` | `str` |  | Canonical physical driver name. |

Returns: `PhysicalResources` — Physical resources addressed by real table sources in the AST.
