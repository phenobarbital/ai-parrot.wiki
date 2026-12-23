# parrot.knowledge.lint.packs.procedure

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/lint/packs/procedure.py)

Lint pack `procedure`: graph checks over sdd/procedures manifests (FEAT-891).

## Alias `Finding`

Re-exported from [`parrot.knowledge.lint.models.Finding`](API-Reference-parrot.knowledge.lint.models).

## Alias `FixResult`

Re-exported from [`parrot.knowledge.lint.models.FixResult`](API-Reference-parrot.knowledge.lint.models).

## Alias `LintContext`

Re-exported from [`parrot.knowledge.lint.context.LintContext`](API-Reference-parrot.knowledge.lint.context).

## Attribute `PROCEDURE_RULES`

Type: `tuple[type, ...]`

## Class `ProcedureGraphRule`

Report broken edges, requires-cycles, unknown probes and the other graph errors.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `default_severity` | `Severity` |  |

### Method `ProcedureGraphRule.check`

Return one finding per graph issue, or none without a procedure manifest.

`check(ctx: 'LintContext') -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `'LintContext'` |  |  |

Returns: `list[Finding]`

### Method `ProcedureGraphRule.fix`

Return no result because this rule has no automatic fix.

`fix(ctx: 'LintContext', finding: Finding) -> FixResult | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `'LintContext'` |  |  |
| `finding` | `Finding` |  |  |

Returns: `FixResult | None`

## Alias `Severity`

Re-exported from [`parrot.knowledge.lint.models.Severity`](API-Reference-parrot.knowledge.lint.models).

## Alias `make_fingerprint`

Re-exported from [`parrot.knowledge.lint.rule.make_fingerprint`](API-Reference-parrot.knowledge.lint.rule).
