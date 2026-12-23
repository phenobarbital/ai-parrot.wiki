# parrot.knowledge.pageindex.okf.tools

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/pageindex/okf/tools.py)

Named read tools for OKF knowledge-layer retrieval and traversal.

Provides **separate named tools** (spec constraint — no branching search)
for type-scoped retrieval and multi-hop compliance traversal:

- ``find_by_type``: Exact type pre-filter then search over nodes.
- ``list_concepts``: Browse ToC, optionally filtered by type.
- ``get_concept``: Retrieve frontmatter + body for a stable concept_id.
- ``get_related``: In-memory graph traversal, optional rel filter.
- ``trace_mapping``: Multi-hop typed-chain traversal.
- ``cite``: Per-node provenance (document, pages, URL).
- ``lint_knowledge_base``: Run lint checks; returns structured LintReport dict.
- ``export_okf_bundle``: Export tree as OKF v0.1 bundle directory.
- ``import_okf_bundle``: Import OKF bundle directory into tree.

Each tool is a ``@tool``-decorated function wrapped in ``OKFToolkit``, which
holds the shared state (tree dict, graph, content_store).

Design notes (spec §2.5, §3 Module 7):
- **Deterministic gate before probabilistic ranker**: ``find_by_type`` filters
  candidates by ``type`` *exactly* before any ranking.
- **Type/rel filters are a guide, not a contract**: access restriction for
  sensitive types lives in the execution layer (PBAC), not here.
- **Separate named tools**: each is its own ``@tool``-decorated function.
  No branching ``search(type=...)`` multi-purpose tool.

## Alias `ConceptType`

Re-exported from [`parrot.knowledge.pageindex.okf.ontology.ConceptType`](API-Reference-parrot.knowledge.pageindex.okf.ontology).

## Alias `JSONTreeStore`

Re-exported from [`parrot.knowledge.pageindex.store.JSONTreeStore`](API-Reference-parrot.knowledge.pageindex.store).

## Alias `KnowledgeGraph`

Re-exported from [`parrot.knowledge.pageindex.okf.graph.KnowledgeGraph`](API-Reference-parrot.knowledge.pageindex.okf.graph).

## Alias `NodeContentStore`

Re-exported from [`parrot.knowledge.pageindex.content_store.NodeContentStore`](API-Reference-parrot.knowledge.pageindex.content_store).

## Class `OKFToolkit`

Stateful container for OKF read tools.

Holds shared state (tree, graph, content_store) and exposes ``@tool``
decorated methods callable by agents.

NOTE: This class intentionally does NOT inherit ``AbstractToolkit``.
OKF tools are read-only, stateless w.r.t. sensitive mutations, and
currently have no HITL confirmation or PBAC permission requirements.
If ``Evidence``-type access control (spec §2.5 "sensitive-type gate")
is enforced in a future pass, migrate this to ``AbstractToolkit`` so
the execution-layer hooks fire correctly.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `dict[str, Any]` |  | OKF-enriched PageIndex tree dict. |
| `graph` | `KnowledgeGraph` |  | Pre-built ``KnowledgeGraph`` instance. |
| `content_store` | `NodeContentStore` |  | ``NodeContentStore`` for loading sidecar bodies. |
| `tree_name` | `str` |  | PageIndex tree name (for concept_id lookup). |
| `store` | `Optional[JSONTreeStore]` | `None` |  |

### Method `OKFToolkit.get_tools`

Return all OKF tool callables.

`get_tools() -> list`

Returns: `list` — List of ``@tool``-decorated bound methods.

### Method `OKFToolkit.find_by_type`

Search for concepts of a specific type.

Applies an **exact type pre-filter** on the candidate set before
ranking.  Deterministic gate: only nodes with
``node["type"] == concept_type`` are considered; all other nodes are
excluded.

`find_by_type(concept_type: ConceptType, query: str) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_type` | `ConceptType` |  | The concept type to filter by (e.g. ``Control``, ``Safeguard``). |
| `query` | `str` |  | Query string used for substring matching against title and summary (lowercase).  Pass ``""`` to return all concepts of the given type. |

Returns: `list[dict]` — List of matching node dicts (title, concept_id, summary, type).

### Method `OKFToolkit.list_concepts`

Browse the knowledge ToC, optionally filtered by type.

`list_concepts(concept_type: Optional[ConceptType] = None) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_type` | `Optional[ConceptType]` | `None` | Optional concept type filter.  If ``None``, returns all concepts. |

Returns: `list[dict]` — List of concept dicts (concept_id, title, summary, type).

### Method `OKFToolkit.get_concept`

Retrieve the self-describing unit for a concept.

Returns frontmatter fields and body content for a stable ``concept_id``.
Stable across ``reindex_node_ids`` — lookup is always by ``concept_id``,
never by ``node_id``.

`get_concept(concept_id: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Stable concept identity string. |

Returns: `dict` — Dict with node fields + ``body`` key (sidecar content, or empty string if not found).

Raises:

- `KeyError` — If ``concept_id`` is not found in the tree.

### Method `OKFToolkit.get_related`

Return in-memory graph neighbors of a concept.

`get_related(concept_id: str, rel: Optional[str] = None) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Source concept_id to look up. |
| `rel` | `Optional[str]` | `None` | Optional relation type filter (e.g. ``"maps_to"``, ``"satisfied_by"``).  If ``None``, returns all edges. |

Returns: `list[dict]` — List of edge dicts ``{"concept": ..., "rel": ...}``.

### Method `OKFToolkit.trace_mapping`

Follow a multi-hop typed chain from a concept.

Default chain is ``["maps_to", "satisfied_by"]`` for compliance
queries (safeguard → control → evidence).

`trace_mapping(concept_id: str, rel_chain: Optional[list[str]] = None) -> list[list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Starting concept_id. |
| `rel_chain` | `Optional[list[str]]` | `None` | Ordered list of relation types to follow.  Defaults to ``["maps_to", "satisfied_by"]``. |

Returns: `list[list[str]]` — List of paths.  Each path is an ordered list of concept_ids from ``concept_id`` through all hops.

### Method `OKFToolkit.cite`

Return per-node provenance for a concept.

`cite(concept_id: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Stable concept identity string. |

Returns: `dict` — Dict with ``document``, ``pages`` (or ``None``), and ``url`` (or ``None``) from the node's ``source`` field.  Returns empty provenance if no ``source`` is set.

Raises:

- `KeyError` — If ``concept_id`` is not found in the tree.

### Method `OKFToolkit.lint_knowledge_base`

Run lint checks on this knowledge base.

Checks for orphan concepts (zero inbound edges), broken links,
missing sidecar pages, and stale claims older than ``stale_days``.

`lint_knowledge_base(stale_days: int = 90) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `stale_days` | `int` | `90` | Threshold in days after which a node is considered stale.  Default is 90. |

Returns: `dict` — Serialised ``LintReport`` dict with categorised findings.

### Method `OKFToolkit.export_okf_bundle`

Export this knowledge base as an OKF v0.1 bundle.

Creates a directory hierarchy grouped by concept type with
OKF-compliant frontmatter (no ``node_id``, no ``pageindex://`` URIs)
and a root ``index.md``.

`export_okf_bundle(output_dir: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `output_dir` | `str` |  | Path to the destination directory.  Created if absent. |

Returns: `dict` — Serialised ``ExportReport`` dict with counts of files written and URIs rewritten.

### Method `OKFToolkit.import_okf_bundle`

Import an OKF bundle directory into a new PageIndex tree.

Reads all ``.md`` files from ``input_dir``, parses YAML frontmatter,
maps unknown types to ``ConceptType.OTHER``, and saves the resulting
tree via the configured ``JSONTreeStore``.

`import_okf_bundle(input_dir: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `input_dir` | `str` |  | Path to the source OKF bundle directory. |

Returns: `dict` — Serialised ``ImportReport`` dict with node/edge counts and type mapping information.

Raises:

- `ValueError` — If no ``JSONTreeStore`` was provided to ``OKFToolkit``
during construction (``store=`` argument required).

## Alias `flatten_concept_id_for_filename`

Re-exported from [`parrot.knowledge.pageindex.okf.projection.flatten_concept_id_for_filename`](API-Reference-parrot.knowledge.pageindex.okf.projection).

## Alias `structure_to_list`

Re-exported from [`parrot.knowledge.pageindex.utils.structure_to_list`](API-Reference-parrot.knowledge.pageindex.utils).

## Alias `tool`

Re-exported from [`parrot.tools.tool`](API-Reference-parrot.tools).
