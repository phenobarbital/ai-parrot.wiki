# parrot.knowledge.lint.packs.plane_fix

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/lint/packs/plane_fix.py)

Fixable plane rules: bidirectional related + FTS index drift (FEAT-625).

## Class `AsymmetricRelatedRule`

A->B exists (references/related/supersedes) without the inverse B->A.

### Method `AsymmetricRelatedRule.check`

Flag edges whose inverse edge is absent (broken targets are skipped).

`check(ctx: LintContext) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |

Returns: `list[Finding]`

### Method `AsymmetricRelatedRule.fix`

Add exactly the missing inverse edge (idempotent; never deletes).

`fix(ctx: LintContext, finding: Finding) -> FixResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |
| `finding` | `Finding` |  |  |

Returns: `FixResult`

## Alias `Finding`

Re-exported from [`parrot.knowledge.lint.models.Finding`](API-Reference-parrot.knowledge.lint.models).

## Alias `FixResult`

Re-exported from [`parrot.knowledge.lint.models.FixResult`](API-Reference-parrot.knowledge.lint.models).

## Class `FtsIndexDriftRule`

Search index row counts differ from content tables.

### Method `FtsIndexDriftRule.check`

Report drifted indexes from ``store.index_drift()``.

`check(ctx: LintContext) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |

Returns: `list[Finding]`

### Method `FtsIndexDriftRule.fix`

Rebuild the derived search indexes.

`fix(ctx: LintContext, finding: Finding) -> FixResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |
| `finding` | `Finding` |  |  |

Returns: `FixResult`

## Attribute `INVERSE_RELATIONS`

Type: `dict[str, str]`

## Alias `LintContext`

Re-exported from [`parrot.knowledge.lint.context.LintContext`](API-Reference-parrot.knowledge.lint.context).

## Attribute `PLANE_FIX_RULES`

## Attribute `SYMMETRIC_RELATIONS`

## Alias `make_fingerprint`

Re-exported from [`parrot.knowledge.lint.rule.make_fingerprint`](API-Reference-parrot.knowledge.lint.rule).
