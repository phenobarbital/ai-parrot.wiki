# parrot.knowledge.lint.packs.export

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/lint/packs/export.py)

Export rule pack — lint the exported markdown/OKF wiki (FEAT-625).

## Attribute `EXPORT_RULES`

## Class `ExportDanglingRelatesToRule`

Flag ``relates_to`` entries whose target is not a plane page.

### Method `ExportDanglingRelatesToRule.check`

`check(ctx: LintContext) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |

Returns: `list[Finding]`

### Method `ExportDanglingRelatesToRule.fix`

This rule never fixes.

`fix(ctx: LintContext, finding: Finding) -> FixResult | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |
| `finding` | `Finding` |  |  |

Returns: `FixResult | None`

## Class `ExportDriftRule`

Detect export files that drifted from the plane (missing, extra, or stale timestamp).

### Method `ExportDriftRule.check`

`check(ctx: LintContext) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |

Returns: `list[Finding]`

### Method `ExportDriftRule.fix`

Re-export the bundle through the real exporter (once per run).

`fix(ctx: LintContext, finding: Finding) -> FixResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |
| `finding` | `Finding` |  |  |

Returns: `FixResult`

## Class `ExportFrontmatter`

Schema of the frontmatter written by ``wiki.export.page_frontmatter``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `str` |  |  |
| `title` | `str` |  |  |
| `id` | `str` |  |  |
| `tags` | `list[str]` |  |  |
| `timestamp` | `str` |  |  |
| `summary` | `str \| None` | `None` |  |
| `relates_to` | `list[dict[str, str]] \| None` | `None` |  |

## Alias `Finding`

Re-exported from [`parrot.knowledge.lint.models.Finding`](API-Reference-parrot.knowledge.lint.models).

## Alias `FixResult`

Re-exported from [`parrot.knowledge.lint.models.FixResult`](API-Reference-parrot.knowledge.lint.models).

## Class `FrontmatterSchemaRule`

Validate each exported page's frontmatter against :class:`ExportFrontmatter`.

### Method `FrontmatterSchemaRule.check`

`check(ctx: LintContext) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |

Returns: `list[Finding]`

### Method `FrontmatterSchemaRule.fix`

This rule never fixes.

`fix(ctx: LintContext, finding: Finding) -> FixResult | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |
| `finding` | `Finding` |  |  |

Returns: `FixResult | None`

## Alias `LintContext`

Re-exported from [`parrot.knowledge.lint.context.LintContext`](API-Reference-parrot.knowledge.lint.context).

## Alias `Severity`

Re-exported from [`parrot.knowledge.lint.models.Severity`](API-Reference-parrot.knowledge.lint.models).

## Alias `export_okf_bundle`

Re-exported from [`parrot.knowledge.wiki.export.export_okf_bundle`](API-Reference-parrot.knowledge.wiki.export).

## Attribute `logger`

## Alias `make_fingerprint`

Re-exported from [`parrot.knowledge.lint.rule.make_fingerprint`](API-Reference-parrot.knowledge.lint.rule).
