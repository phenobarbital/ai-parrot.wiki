# parrot.knowledge.pageindex.okf.graph

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/pageindex/okf/graph.py)

In-memory knowledge graph for OKF concept-level traversal.

Builds an adjacency structure keyed by ``concept_id`` from two sources:

1. **Typed ``relates_to`` edges** in the authoritative JSON (gold edges).
2. **Untyped prose markdown hyperlinks** parsed from sidecar bodies (noise
   edges with ``rel: references``).

The graph is built at load time and held in memory — there is no ArangoDB
dependency (D4; phase-2 persistence is separate).  Broken links (targets that
are not known concept_ids) are **tolerated and collected** for lint, never
fatal (OKF §5.3/§9).

Design notes:
- Multi-hop traversal via ``trace()`` follows a chain of typed relation types,
  e.g.  ``[maps_to, satisfied_by]``.
- ``parse_markdown_links`` skips fenced code blocks (` ``` `).
- ``build_graph`` is a convenience factory that loads bodies via a callable
  and constructs the full graph.

## Class `KnowledgeGraph`

In-memory adjacency graph keyed by concept_id.

Builds from ``relates_to`` edges in the JSON tree and from markdown
hyperlinks in sidecar bodies (via ``build_graph``).

Broken links (target concept_id unknown) are collected in ``_broken``
but never raise an exception.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `dict[str, Any]` |  | PageIndex tree dict with ``structure`` list. |

### Method `KnowledgeGraph.add_prose_links`

Add prose hyperlink edges from a sidecar body.

Links are added with ``rel: references``.  This method is called by
``build_graph`` after the graph is initialised from JSON.

`add_prose_links(concept_id: str, body: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Source concept_id. |
| `body` | `str` |  | Sidecar body markdown. |

### Method `KnowledgeGraph.neighbors`

Return neighbors of a concept, optionally filtered by relation type.

`neighbors(concept_id: str, rel: Optional[str] = None) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Source concept_id to look up. |
| `rel` | `Optional[str]` | `None` | Optional relation type string to filter by. |

Returns: `list[dict]` — List of edge dicts ``{"concept": ..., "rel": ...}``.  Empty list if concept_id is unknown or has no edges.

### Method `KnowledgeGraph.trace`

Multi-hop traversal following a chain of typed relations.

At each hop, expand only edges whose ``rel`` matches the next type
in ``rel_chain``.  All paths are returned.

`trace(concept_id: str, rel_chain: list[str]) -> list[list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | Starting concept_id. |
| `rel_chain` | `list[str]` |  | Ordered list of relation types to follow. |

Returns: `list[list[str]]` — List of paths.  Each path is a list of concept_ids from ``concept_id`` through all hops (inclusive).  Empty list if no paths found.

### Method `KnowledgeGraph.broken_links`

Return all edges whose target concept_id is unknown.

`broken_links() -> list[dict]`

Returns: `list[dict]` — List of broken edge dicts ``{"concept": ..., "rel": ..., "source": ...}``.

### Method `KnowledgeGraph.concepts`

Return the set of all known concept_ids.

`concepts() -> set[str]`

Returns: `set[str]` — Set of concept_id strings.

## Alias `RelationType`

Re-exported from [`parrot.knowledge.pageindex.okf.ontology.RelationType`](API-Reference-parrot.knowledge.pageindex.okf.ontology).

## Function `build_graph`

Build a full knowledge graph including prose link edges.

Constructs a ``KnowledgeGraph`` from the tree JSON and then augments it
with prose-link edges extracted from sidecar bodies via ``content_loader``.

`build_graph(tree: dict[str, Any], content_loader: Callable[[str], Optional[str]]) -> KnowledgeGraph`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `dict[str, Any]` |  | PageIndex tree dict with ``structure`` list. |
| `content_loader` | `Callable[[str], Optional[str]]` |  | Callable mapping ``concept_id -> Optional[str]``. Returns sidecar body content or ``None`` if not found. |

Returns: `KnowledgeGraph` — Fully built ``KnowledgeGraph``.

## Alias `flatten_concept_id_for_filename`

Re-exported from [`parrot.knowledge.pageindex.okf.projection.flatten_concept_id_for_filename`](API-Reference-parrot.knowledge.pageindex.okf.projection).

## Function `parse_markdown_links`

Extract markdown hyperlink targets from body text.

Links inside fenced code blocks are skipped.  Leading slashes are
stripped from targets (bundle-relative links per OKF §5.1).

`parse_markdown_links(body: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `body` | `str` |  | Markdown body string. |

Returns: `list[str]` — List of link target strings (concept_id candidates), deduplicated and ordered by appearance.

## Alias `structure_to_list`

Re-exported from [`parrot.knowledge.pageindex.utils.structure_to_list`](API-Reference-parrot.knowledge.pageindex.utils).
