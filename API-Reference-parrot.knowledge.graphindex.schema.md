# parrot.knowledge.graphindex.schema

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/graphindex/schema.py)

Core schema models for GraphIndex.

Defines the universal node/edge contract that all pipeline stages share:
``UniversalNode``, ``UniversalEdge``, ``Provenance``, ``NodeKind``,
``EdgeKind``, ``SourceConfig``, ``GraphProjectionReport``, ``BuildResult``,
and ``IngestResult``.

## Class `AssertionMeta`

Attribution metadata for an agent- or human-authored graph write.

Carried by nodes and edges whose knowledge was contributed directly
(``Provenance.ASSERTED``) rather than extracted from source material.
Keeping the assertion confidence here (instead of on
``UniversalEdge.confidence``) avoids colliding with the
embedding-similarity semantics enforced by the edge validator.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `asserted_by` | `str` |  |  |
| `asserted_at` | `str` |  |  |
| `agent_id` | `Optional[str]` | `None` |  |
| `run_id` | `Optional[str]` | `None` |  |
| `source` | `Optional[str]` | `None` |  |
| `confidence` | `Optional[float]` | `None` |  |

## Class `BuildResult`

Outcome of a full ``GraphIndexBuilder.build()`` run.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `node_count` | `int` | `0` |  |
| `edge_count` | `int` | `0` |  |
| `inferred_edge_count` | `int` | `0` |  |
| `report_path` | `Optional[Path]` | `None` |  |
| `errors` | `list[str]` |  |  |
| `projection_report` | `Optional[GraphProjectionReport]` | `None` | OKF projection summary; None when projection was skipped. |
| `graph_html_path` | `Optional[Path]` | `None` |  |
| `graph_json_path` | `Optional[Path]` | `None` |  |

## Class `CommitReceipt`

Outcome of a successfully applied :class:`GraphUpdate`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `commit_id` | `str` |  |  |
| `op` | `str` |  |  |
| `node_ids` | `list[str]` |  |  |
| `edge_keys` | `list[tuple[str, str, str]]` |  |  |
| `committed_at` | `str` |  |  |
| `warnings` | `list[str]` |  |  |

## Class `EdgeKind`

Semantic category of a directed graph edge.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `CONTAINS` |  | Parent–child containment (document→section, class→method). |
| `REFERENCES` |  | One node cites or imports another. |
| `DEFINES` |  | A module or document provides the authoritative definition. |
| `MENTIONS` |  | Cross-domain inferred link (provenance=INFERRED). |
| `EXPLAINS` |  | A rationale/docstring explains a symbol. |
| `EXTENDS` |  | Odoo model inheritance — a class extends a canonical model node via ``_inherit`` or ``_inherits``. Added by FEAT-240. |
| `PRODUCED` |  | A run produced a claim/node (work lineage). |
| `ABOUT` |  | A claim is about an entity. |
| `SUPPORTED_BY` |  | A claim is supported by a source/page. |
| `CONTRADICTS` |  | Two claims/entities conflict — surfaced (never hidden) by the context builder and grounding evaluator. |
| `CALLS` |  | A symbol invokes another symbol (FEAT-498 structural plane; wiki `sym:` pages only). |
| `IMPLEMENTS` |  | A symbol implements an interface/trait (FEAT-498 structural plane; wiki `sym:` pages only). |

## Class `GraphProjectionReport`

Summary of a completed GraphIndex OKF projection run (FEAT-239).

Produced by ``project_graph_sidecars()`` and stored on ``BuildResult``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `output_dir` | `str` |  | Base directory where sidecars were written. |
| `nodes_projected` | `int` | `0` | Count of nodes successfully projected. |
| `files_written` | `list[str]` |  | Absolute file paths of every sidecar written. |
| `report_frontmatter_added` | `bool` | `False` | ``True`` when ``GRAPH_REPORT.md`` was generated with OKF frontmatter during the same build run. |

## Class `GraphUpdate`

A validated batch of graph writes published by an agent or human.

This is the unit of durable graph mutation (the "publish pattern"):
nodes and edges land in one transaction, and the update is recorded
as a commit linked to the run/agent that produced it so every write
is auditable and revertible.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `list[UniversalNode]` |  |  |
| `edges` | `list[UniversalEdge]` |  |  |
| `removed_edges` | `list[tuple[str, str, str]]` |  |  |
| `removed_nodes` | `list[str]` |  |  |
| `agent_id` | `str` |  |  |
| `run_id` | `Optional[str]` | `None` |  |
| `asserted_by` | `str` |  |  |
| `source` | `Optional[str]` | `None` |  |
| `reason` | `Optional[str]` | `None` |  |
| `op` | `str` | `'publish'` |  |

## Class `IngestResult`

Outcome of an incremental ``GraphIndexBuilder.ingest_document()`` run.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `document_uri` | `str` |  |  |
| `nodes_replaced` | `int` | `0` |  |
| `edges_replaced` | `int` | `0` |  |
| `errors` | `list[str]` |  |  |

## Class `NodeKind`

Semantic category of a graph node.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `DOCUMENT` |  | Top-level document (PDF, DOCX, web page, transcript, etc.) |
| `SECTION` |  | Hierarchical section within a document (PageIndex path). |
| `SYMBOL` |  | Code element (module, class, function, variable). |
| `CONCEPT` |  | Abstract concept extracted from content. |
| `RATIONALE` |  | Design rationale from docstring or tagged comment. |
| `SKILL` |  | Skill definition parsed from a SKILL.md file. |
| `WIKI_PAGE` |  | LLM-generated wiki page (FEAT-260 LLM Wiki). |
| `RUN` |  | An agent/crew execution (work lineage — links what a run produced without collapsing lineage into domain knowledge). |
| `CLAIM` |  | A discrete assertion produced by a run, connectable to the entities it is about and the sources supporting it. |

## Class `Provenance`

How a node or edge was created.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `EXTRACTED` |  | Directly extracted from source material. |
| `INFERRED` |  | Inferred via embedding similarity (cross-domain resolution). |
| `AMBIGUOUS` |  | Extraction was attempted but produced uncertain results (e.g., dynamic code features, malformed input). |
| `ASSERTED` |  | Authored directly by an agent or human (persistent graph memory writes). Attribution lives in ``AssertionMeta``. |

## Class `SourceConfig`

Configuration describing what to index in a pipeline run.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `code_paths` | `list[str]` |  |  |
| `loader_sources` | `list[str]` |  |  |
| `skill_paths` | `list[str]` |  |  |
| `ignore_file` | `Optional[str]` | `None` |  |
| `tenant_id` | `str` | `'default'` |  |

## Class `UniversalEdge`

A directed edge in the GraphIndex knowledge graph.

The ``confidence`` field MUST be set (non-None) if and only if
``provenance == Provenance.INFERRED``.  A ``field_validator`` enforces
this invariant.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |
| `target_id` | `str` |  |  |
| `kind` | `EdgeKind` |  |  |
| `provenance` | `Provenance` | `Provenance.EXTRACTED` |  |
| `confidence` | `Optional[float]` | `None` |  |
| `assertion` | `Optional[AssertionMeta]` | `None` |  |
| `domain_tags` | `dict` |  |  |
| `source_date` | `Optional[AwareDatetime]` | `None` |  |

## Class `UniversalNode`

A node in the GraphIndex knowledge graph.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  |  |
| `kind` | `NodeKind` |  |  |
| `title` | `str` |  |  |
| `source_uri` | `str` |  |  |
| `content_ref` | `Optional[str]` | `None` |  |
| `summary` | `Optional[str]` | `None` |  |
| `embedding_ref` | `Optional[str]` | `None` |  |
| `domain_tags` | `dict` |  |  |
| `parent_id` | `Optional[str]` | `None` |  |
| `provenance` | `Provenance` | `Provenance.EXTRACTED` |  |
| `assertion` | `Optional[AssertionMeta]` | `None` |  |
| `body` | `Optional[str]` | `None` |  |
| `source_date` | `Optional[AwareDatetime]` | `None` |  |

## Function `stable_edge_id`

Return a stable, citable identifier for a graph edge.

The id is a SHA-1 prefix of ``"source::target::kind"`` so the same
logical edge always yields the same id — usable as a citation handle
in serialized graph context and grounding results.

`stable_edge_id(source_id: str, target_id: str, kind: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  | ``node_id`` of the tail node. |
| `target_id` | `str` |  | ``node_id`` of the head node. |
| `kind` | `str` |  | Edge kind value (e.g. ``"references"``). |

Returns: `str` — A 12-character hex id.
