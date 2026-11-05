# parrot.knowledge.lint.routing

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/lint/routing.py)

Route unfixable lint findings to the ledger, report files and page notes (FEAT-625).

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Attribute `FP_MARKER`

## Alias `Finding`

Re-exported from [`parrot.knowledge.lint.models.Finding`](API-Reference-parrot.knowledge.lint.models).

## Class `FindingRouter`

Callable router injected into LintRunner (runner.router).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | Wiki store that owns pages receiving notes. |
| `report_dir` | `Path \| None` | `None` | Default directory for rendered report files. |
| `ledger` | `Any \| None` | `None` | Optional ledger service receiving unfixable findings. |

### Method `FindingRouter.route`

Return counts for ledger, note and report routing.

`route(report: LintReport, options: LintOptions) -> dict[str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report` | `LintReport` |  | Completed lint report. |
| `options` | `LintOptions` |  | Routing controls for the run. |

Returns: `dict[str, int]` — Counts keyed by routing destination.

## Alias `LintOptions`

Re-exported from [`parrot.knowledge.lint.models.LintOptions`](API-Reference-parrot.knowledge.lint.models).

## Alias `LintReport`

Re-exported from [`parrot.knowledge.lint.models.LintReport`](API-Reference-parrot.knowledge.lint.models).

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Alias `make_fingerprint`

Re-exported from [`parrot.knowledge.lint.rule.make_fingerprint`](API-Reference-parrot.knowledge.lint.rule).

## Function `render_markdown`

Render a human-readable report grouped by rule and severity.

`render_markdown(report: LintReport) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report` | `LintReport` |  | Completed lint report to render. |

Returns: `str` — Markdown representation of the report.
