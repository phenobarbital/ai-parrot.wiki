# parrot.knowledge.wiki.decisions.consequences_render

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/consequences_render.py)

Deterministic Markdown for the generated spec sections (FEAT-784 Module 7).

## Attribute `CONSEQUENCES_HEADING`

## Class `CheckResult`

Outcome of a read-only check.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `status` | `Literal['current', 'stale', 'missing']` |  |
| `report` | `ConsequenceReport` |  |

## Alias `ConsequenceReport`

Re-exported from [`parrot.knowledge.wiki.decisions.consequences.ConsequenceReport`](API-Reference-parrot.knowledge.wiki.decisions.consequences).

## Alias `ConsequenceService`

Re-exported from [`parrot.knowledge.wiki.decisions.consequences.ConsequenceService`](API-Reference-parrot.knowledge.wiki.decisions.consequences).

## Attribute `GOVERNING_HEADING`

## Alias `GoverningDossier`

Re-exported from [`parrot.knowledge.wiki.decisions.consequences.GoverningDossier`](API-Reference-parrot.knowledge.wiki.decisions.consequences).

## Alias `GoverningEntry`

Re-exported from [`parrot.knowledge.wiki.decisions.consequences.GoverningEntry`](API-Reference-parrot.knowledge.wiki.decisions.consequences).

## Attribute `NOT_CONFIGURED_LINE`

## Function `check_spec`

Recompute and compare digests and consequence content without writing.

`check_spec(service: ConsequenceService, spec_path: Path) -> CheckResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `ConsequenceService` |  |  |
| `spec_path` | `Path` |  |  |

Returns: `CheckResult`

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Function `render_consequences`

Render status, every finding, diagnostics, coverage, and the lossless JSON report.

`render_consequences(report: ConsequenceReport) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report` | `ConsequenceReport` |  |  |

Returns: `str`

## Function `render_governing`

Render the complete governing set, enumerating any presentation omissions.

`render_governing(dossier: GoverningDossier, *, budget_tokens: int, report: ConsequenceReport) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dossier` | `GoverningDossier` |  |  |
| `budget_tokens` | `int` |  |  |
| `report` | `ConsequenceReport` |  |  |

Returns: `str`

## Function `render_spec`

Evaluate, render and splice, writing the spec only when its bytes change.

`render_spec(service: ConsequenceService, spec_path: Path, *, budget_tokens: int) -> ConsequenceReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `ConsequenceService` |  |  |
| `spec_path` | `Path` |  |  |
| `budget_tokens` | `int` |  |  |

Returns: `ConsequenceReport`

## Function `splice_sections`

Replace or insert both sections at fixed positions (before section 2 and section 8).

`splice_sections(text: str, governing_md: str, consequences_md: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `governing_md` | `str` |  |  |
| `consequences_md` | `str` |  |  |

Returns: `str`
