# parrot.semantic.governance.rls

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-semantic/src/parrot/semantic/governance/rls.py)

RLS push-down: filtered base scans below aggregation, typed literals, fail closed.

## Alias `PermissionContext`

Re-exported from [`parrot.auth.PermissionContext`](API-Reference-parrot.auth).

## Alias `PhysicalSchema`

Re-exported from [`parrot.semantic.loader.PhysicalSchema`](API-Reference-parrot.semantic.loader).

## Alias `RlsPredicate`

Re-exported from [`parrot.auth.RlsPredicate`](API-Reference-parrot.auth).

## Class `RlsPushdown`

Apply registry RLS rules to qualified physical table scans.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `RlsRegistry` |  | Registry used to look up and render row-level rules. |

### Method `RlsPushdown.apply`

Wrap every RLS-governed base scan as a filtered subquery below aggregation.

`apply(tree: exp.Expression, ctx: PermissionContext, driver: str) -> tuple[exp.Expression, tuple[str, ...], set[int]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `exp.Expression` |  | Qualified query AST. The caller-owned tree is never mutated. |
| `ctx` | `PermissionContext` |  | Trusted request-local permission context. |
| `driver` | `str` |  | Canonical physical driver used by the registry. |

Returns: `tuple[exp.Expression, tuple[str, ...], set[int]]` — The rewritten tree, applied rule descriptions without values, and identities of nodes injected by this pass.

Raises:

- `SemanticAccessError` — If schema binding is absent, rule rendering
fails, or a source cannot be rewritten deterministically.

## Alias `RlsRegistry`

Re-exported from [`parrot.auth.RlsRegistry`](API-Reference-parrot.auth).

## Alias `SemanticAccessError`

Re-exported from [`parrot.semantic.errors.SemanticAccessError`](API-Reference-parrot.semantic.errors).
