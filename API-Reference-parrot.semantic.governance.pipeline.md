# parrot.semantic.governance.pipeline

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-semantic/src/parrot/semantic/governance/pipeline.py)

Fixed-order request-local governance with exact provenance.

## Alias `ColumnUse`

Re-exported from [`parrot.semantic.governance.lineage.ColumnUse`](API-Reference-parrot.semantic.governance.lineage).

## Class `GovernancePipeline`

Authorize and rewrite a clone; never mutate reusable compilation output.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pbac` | `PbacGate` |  | Fail-closed PBAC gate. |
| `rls` | `RlsPushdown` |  | Unbound RLS pass; a request-local copy is bound per call. |
| `allowed_functions` | `frozenset[str]` |  | Toolkit-level additive function allowlist extensions. |

### Method `GovernancePipeline.govern`

Validate, qualify, authorize, resolve lineage, push RLS, mask and cap.

Order: negative validation → qualification → resource subset/PBAC →
usage lineage → RLS → masking → positive guard → render. CPU AST passes
run in a worker thread; PBAC is awaited on every call. The caller
performs the pre-compile manifest gate.

`govern(sql: str, *, model: LoadedModel, ctx: PermissionContext | None, roles: frozenset[str]) -> GovernedQuery`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sql` | `str` |  | Compiled (or raw) SQL text; never mutated. |
| `model` | `LoadedModel` |  | Loaded model snapshot; never mutated. |
| `ctx` | `PermissionContext \| None` |  | Trusted request permission context. |
| `roles` | `frozenset[str]` |  | Trusted roles of the subject. |

Returns: `GovernedQuery` — The governed query with exact provenance.

Raises:

- `SemanticAccessError` — On any authorization, lineage or RLS denial.
- `SemanticValidationError` — On unsafe or unsupported SQL.

## Alias `GovernedQuery`

Re-exported from [`parrot.semantic.models.GovernedQuery`](API-Reference-parrot.semantic.models).

## Alias `LoadedModel`

Re-exported from [`parrot.semantic.loader.LoadedModel`](API-Reference-parrot.semantic.loader).

## Alias `PbacGate`

Re-exported from [`parrot.semantic.governance.pbac.PbacGate`](API-Reference-parrot.semantic.governance.pbac).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.PermissionContext`](API-Reference-parrot.auth).

## Alias `PhysicalResources`

Re-exported from [`parrot.tools.dataset_manager.sources.resolver.PhysicalResources`](API-Reference-parrot.tools.dataset_manager.sources.resolver).

## Alias `PositiveGuard`

Re-exported from [`parrot.semantic.governance.guard.PositiveGuard`](API-Reference-parrot.semantic.governance.guard).

## Alias `QueryValidator`

Re-exported from [`parrot.security.query_validator.QueryValidator`](API-Reference-parrot.security.query_validator).

## Alias `RlsPushdown`

Re-exported from [`parrot.semantic.governance.rls.RlsPushdown`](API-Reference-parrot.semantic.governance.rls).

## Alias `SemanticAccessError`

Re-exported from [`parrot.semantic.errors.SemanticAccessError`](API-Reference-parrot.semantic.errors).

## Alias `SemanticError`

Re-exported from [`parrot.semantic.errors.SemanticError`](API-Reference-parrot.semantic.errors).

## Alias `SemanticValidationError`

Re-exported from [`parrot.semantic.errors.SemanticValidationError`](API-Reference-parrot.semantic.errors).

## Alias `apply_masks`

Re-exported from [`parrot.semantic.governance.masking.apply_masks`](API-Reference-parrot.semantic.governance.masking).

## Alias `effective_allowed_functions`

Re-exported from [`parrot.semantic.governance.guard.effective_allowed_functions`](API-Reference-parrot.semantic.governance.guard).

## Alias `enforce_usage_rights`

Re-exported from [`parrot.semantic.governance.lineage.enforce_usage_rights`](API-Reference-parrot.semantic.governance.lineage).

## Alias `resolve_column_uses`

Re-exported from [`parrot.semantic.governance.lineage.resolve_column_uses`](API-Reference-parrot.semantic.governance.lineage).

## Alias `resources_from_ast`

Re-exported from [`parrot.semantic.governance.pbac.resources_from_ast`](API-Reference-parrot.semantic.governance.pbac).

## Function `subject_digest`

Hash canonical typed subject metadata, never the dataclass hash or repr.

The digest covers user id, tenant id, sorted roles and every session
metadata item (policy-relevant: RLS subject attributes are read from it),
each encoded with an explicit type tag so ``"1"`` and ``1`` never collide.

`subject_digest(ctx: PermissionContext | None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `PermissionContext \| None` |  | Trusted request permission context; ``None`` only for ungoverned calls. |

Returns: `str` — Hex SHA-256 digest of the canonical subject document.

Raises:

- `SemanticAccessError` — If identity fields or metadata are not canonically encodable.
