# parrot.knowledge.lint.packs.adr

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/knowledge/lint/packs/adr.py)

ADR rule pack — decision status consistency (FEAT-625).

## Attribute `ADR_RULES`

## Class `AdrConflictRule`

Report accepted ADRs that explain the same target without supersession.

### Method `AdrConflictRule.check`

Report every conflicting pair of accepted ADR records.

`check(ctx: LintContext) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |

Returns: `list[Finding]`

## Class `AdrSupersededActiveRule`

Report accepted records superseded by another ADR.

### Method `AdrSupersededActiveRule.check`

Report accepted decisions targeted by a supersedes link.

`check(ctx: LintContext) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |

Returns: `list[Finding]`

## Class `AdrSupersedesBrokenRule`

Report supersedes links whose targets are unknown.

### Method `AdrSupersedesBrokenRule.check`

Report supersedes links that do not resolve to ADR or page identifiers.

`check(ctx: LintContext) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |

Returns: `list[Finding]`

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](ref:parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRecord`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRecord`](ref:parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRepository`

Re-exported from [`parrot.knowledge.wiki.decisions.repository.DecisionRepository`](ref:parrot.knowledge.wiki.decisions.repository).

## Alias `Finding`

Re-exported from [`parrot.knowledge.lint.models.Finding`](ref:parrot.knowledge.lint.models).

## Alias `FixResult`

Re-exported from [`parrot.knowledge.lint.models.FixResult`](ref:parrot.knowledge.lint.models).

## Alias `LintContext`

Re-exported from [`parrot.knowledge.lint.context.LintContext`](ref:parrot.knowledge.lint.context).

## Alias `Severity`

Re-exported from [`parrot.knowledge.lint.models.Severity`](ref:parrot.knowledge.lint.models).

## Alias `make_fingerprint`

Re-exported from [`parrot.knowledge.lint.rule.make_fingerprint`](ref:parrot.knowledge.lint.rule).
