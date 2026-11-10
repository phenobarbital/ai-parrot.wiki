# parrot.semantic.governance.masking

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-semantic/src/parrot/semantic/governance/masking.py)

Rewrite projected masked columns per MaskRule.strategy (null / md5-hash / partial).

## Alias `ColumnUse`

Re-exported from [`parrot.semantic.governance.lineage.ColumnUse`](API-Reference-parrot.semantic.governance.lineage).

## Alias `MaskRule`

Re-exported from [`parrot.semantic.policy.MaskRule`](API-Reference-parrot.semantic.policy).

## Alias `ModelPolicy`

Re-exported from [`parrot.semantic.policy.ModelPolicy`](API-Reference-parrot.semantic.policy).

## Alias `PhysicalSchema`

Re-exported from [`parrot.semantic.loader.PhysicalSchema`](API-Reference-parrot.semantic.loader).

## Alias `SemanticAccessError`

Re-exported from [`parrot.semantic.errors.SemanticAccessError`](API-Reference-parrot.semantic.errors).

## Function `apply_masks`

Rewrite projected masked columns in place.

Every root projection whose physical lineage includes a masked column (for
the given roles) is replaced by the strategy expression, aliased to the
original output name. Derived projections (``UPPER(email)``, windows,
CTE/subquery passthroughs) are masked as a whole. When several masked
columns feed one projection, the strictest strategy wins.

`apply_masks(tree: exp.Expression, uses: list[ColumnUse], policy: ModelPolicy, roles: frozenset[str], dialect: str) -> tuple[exp.Expression, tuple[str, ...], set[int]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `exp.Expression` |  | A qualified sqlglot query AST (mutated in place). |
| `uses` | `list[ColumnUse]` |  | Physical column uses resolved from the unmodified query. |
| `policy` | `ModelPolicy` |  | Model governance policy. |
| `roles` | `frozenset[str]` |  | Trusted roles from the permission context. |
| `dialect` | `str` |  | Target SQL dialect. |

Returns: `tuple[exp.Expression, tuple[str, ...], set[int]]` — The rewritten tree, sorted masked ``table.column`` names, and the identities of every pipeline-injected node.

Raises:

- `SemanticAccessError` — When masked lineage cannot be placed safely.
