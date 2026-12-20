# parrot.knowledge.lint.packs.okf

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/lint/packs/okf.py)

OKF rule pack: the four classic knowledge-base checks (FEAT-625).

## Alias `Finding`

Re-exported from [`parrot.knowledge.lint.models.Finding`](API-Reference-parrot.knowledge.lint.models).

## Attribute `KIND_TO_RULE`

Type: `dict[str, str]`

## Alias `Severity`

Re-exported from [`parrot.knowledge.lint.models.Severity`](API-Reference-parrot.knowledge.lint.models).

## Attribute `logger`

## Alias `make_fingerprint`

Re-exported from [`parrot.knowledge.lint.rule.make_fingerprint`](API-Reference-parrot.knowledge.lint.rule).

## Function `okf_findings`

Run the four OKF checks and return engine Findings (pure, no I/O writes).

Each Finding carries ``data={"kind": <okf kind>, "concept_id": <id>}`` so
:func:`lint_knowledge_base` can rebuild its legacy report exactly.

`okf_findings(graph: Any, tree: dict, content_store: Any, stale_days: int = 90) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `graph` | `Any` |  | Pre-built ``KnowledgeGraph``. |
| `tree` | `dict` |  | PageIndex tree dict. |
| `content_store` | `Any` |  | ``NodeContentStore`` used for missing-page checks. |
| `stale_days` | `int` | `90` | Age in days after which a node is stale. |

Returns: `list[Finding]` — Findings ordered orphan, broken_link, missing_concept, stale.
