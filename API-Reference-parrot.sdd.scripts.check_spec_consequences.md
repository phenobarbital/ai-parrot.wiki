# parrot.sdd.scripts.check_spec_consequences

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/sdd/scripts/check_spec_consequences.py)

Decision-audit gate for SDD specs (FEAT-784 M9).

Exit matrix: 0 pass|skipped · 1 conflict · 2 invalid · 3 incomplete (also stale/missing generated
sections and any operational failure). ``--advisory`` (the /sdd-task form) always returns 0 and only
prints a warning when an existing report is contrary.

## Alias `AUDIT_NOT_CONFIGURED`

Re-exported from [`parrot.knowledge.wiki.decisions.models.AUDIT_NOT_CONFIGURED`](ref:parrot.knowledge.wiki.decisions.models).

## Alias `DECISIONS_HEADING`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.DECISIONS_HEADING`](ref:parrot.knowledge.wiki.decisions.spec_entries).

## Alias `DEFAULT_BUDGET_TOKENS`

Re-exported from [`parrot.knowledge.wiki.decisions.render.DEFAULT_BUDGET_TOKENS`](ref:parrot.knowledge.wiki.decisions.render).

## Attribute `EXIT_BY_STATUS`

## Attribute `EXIT_OPERATIONAL`

## Attribute `NOT_CONFIGURED_LINE`

## Alias `check_spec`

Re-exported from [`parrot.knowledge.wiki.decisions.consequences_render.check_spec`](ref:parrot.knowledge.wiki.decisions.consequences_render).

## Alias `extract_block`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_entries.extract_block`](ref:parrot.knowledge.wiki.decisions.spec_entries).

## Alias `is_configured`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_audit.is_configured`](ref:parrot.knowledge.wiki.decisions.spec_audit).

## Function `main`

Run the decision-audit gate and return its frozen exit-matrix code.

`main(argv: list[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `list[str] \| None` | `None` |  |

Returns: `int`

## Alias `open_consequence_service`

Re-exported from [`parrot.knowledge.wiki.decisions.spec_audit.open_consequence_service`](ref:parrot.knowledge.wiki.decisions.spec_audit).

## Alias `render_spec`

Re-exported from [`parrot.knowledge.wiki.decisions.consequences_render.render_spec`](ref:parrot.knowledge.wiki.decisions.consequences_render).
