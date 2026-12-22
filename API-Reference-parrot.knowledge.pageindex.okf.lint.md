# parrot.knowledge.pageindex.okf.lint

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/pageindex/okf/lint.py)

Knowledge base lint engine for OKF.

Provides :func:`lint_knowledge_base` which runs four categories of checks on
a PageIndex tree and its in-memory knowledge graph:

1. **Orphan detection** — concepts with zero inbound edges are flagged as
   ``"warning"`` because they may be dead-end nodes that nobody references.
2. **Broken link audit** — edges whose target ``concept_id`` is unknown in the
   graph are flagged as ``"error"`` (surfaced from
   ``KnowledgeGraph.broken_links()``).
3. **Missing concept pages** — concepts that are referenced in ``relates_to``
   but have no sidecar body in ``NodeContentStore`` are flagged as
   ``"warning"``.
4. **Stale claims** — nodes whose frontmatter ``timestamp`` is older than
   ``stale_days`` (default 90) are flagged as ``"warning"``.

Design notes:
- Pure function — no side effects, no mutations to the graph or stores.
- Uses only the public API of :class:`KnowledgeGraph` except for computing
  inbound edge counts, which requires iterating ``neighbors()`` for every
  known concept.
- Broken-link and missing-concept checks are complementary: broken links
  identify edges to *unknown* concept_ids; missing pages identify edges to
  *known* concept_ids that have no stored body.

## Alias `KnowledgeGraph`

Re-exported from [`parrot.knowledge.pageindex.okf.graph.KnowledgeGraph`](API-Reference-parrot.knowledge.pageindex.okf.graph).

## Class `LintFinding`

A single lint finding.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['orphan', 'broken_link', 'missing_concept', 'stale']` |  | Category of the finding.  One of ``"orphan"``, ``"broken_link"``, ``"missing_concept"``, ``"stale"``. |
| `concept_id` | `str` |  | The concept_id the finding relates to. |
| `detail` | `str` |  | Human-readable description. |
| `severity` | `Literal['warning', 'error']` | `'warning'` | ``"warning"`` (non-critical) or ``"error"`` (data integrity). |

## Class `LintReport`

Structured knowledge base lint report.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  | Name of the PageIndex tree that was linted. |
| `orphans` | `list[LintFinding]` |  | Findings for concepts with zero inbound edges. |
| `broken_links` | `list[LintFinding]` |  | Findings for edges targeting unknown concept_ids. |
| `missing_concepts` | `list[LintFinding]` |  | Findings for known concepts with no sidecar body. |
| `stale_claims` | `list[LintFinding]` |  | Findings for concepts whose timestamp exceeds the configured threshold. |
| `total_findings` | `int` | `0` | Sum of all findings across all categories. |
| `total_concepts` | `int` | `0` | Number of concept_ids in the knowledge graph. |

## Alias `NodeContentStore`

Re-exported from [`parrot.knowledge.pageindex.content_store.NodeContentStore`](API-Reference-parrot.knowledge.pageindex.content_store).

## Function `lint_knowledge_base`

Run lint checks on a knowledge base and return a structured report.

Executes four checks (orphans, broken links, missing pages, stale claims)
and aggregates the results into a :class:`LintReport`.

`lint_knowledge_base(graph: KnowledgeGraph, tree: dict, content_store: NodeContentStore, stale_days: int = 90) -> LintReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `graph` | `KnowledgeGraph` |  | Pre-built :class:`KnowledgeGraph` for the tree. |
| `tree` | `dict` |  | PageIndex tree dict (``{"structure": [...]}``) used to resolve node metadata (``timestamp``, ``relates_to``). |
| `content_store` | `NodeContentStore` |  | :class:`NodeContentStore` used for missing-page checks. |
| `stale_days` | `int` | `90` | Number of days after which a node is considered stale. Default is 90. |

Returns: `LintReport` — class:`LintReport` with all findings categorised.

## Attribute `logger`
