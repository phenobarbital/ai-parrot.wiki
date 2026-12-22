# parrot.knowledge.graphindex.builder

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/graphindex/builder.py)

Pipeline Builder — GraphIndexBuilder Orchestrator.

``GraphIndexBuilder`` wires together all 6 GraphIndex pipeline stages:

1. Extraction — CodeExtractor, LoaderExtractor, SkillExtractor run concurrently
2. Embedding — GraphIndexEmbedder (FAISS index construction)
3. Graph assembly — GraphAssembler (rustworkx PyDiGraph)
4. Cross-domain resolution — resolve_cross_domain (inferred edges)
5. Persistence — GraphPersistence (ArangoDB + pgvector)
6. Analytics + Report — compute_analytics + generate_report

Entry points:
- ``build(sources, ctx)`` — full reindex
- ``ingest_document(uri, ctx)`` — incremental per-document refresh
- ``regenerate_report(ctx)`` — on-demand report refresh (lazy/explicit)

## Alias `BuildResult`

Re-exported from [`parrot.knowledge.graphindex.schema.BuildResult`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `CodeExtractor`

Re-exported from [`parrot.knowledge.graphindex.extractors.code.CodeExtractor`](API-Reference-parrot.knowledge.graphindex.extractors.code).

## Alias `CommunitiesResult`

Re-exported from [`parrot.knowledge.graphindex.communities.CommunitiesResult`](API-Reference-parrot.knowledge.graphindex.communities).

## Alias `Embedder`

Re-exported from [`parrot.knowledge.graphindex.protocols.Embedder`](API-Reference-parrot.knowledge.graphindex.protocols).

## Alias `EmbeddingPersistence`

Re-exported from [`parrot.knowledge.graphindex.protocols.EmbeddingPersistence`](API-Reference-parrot.knowledge.graphindex.protocols).

## Alias `GraphAssembler`

Re-exported from [`parrot.knowledge.graphindex.assemble.GraphAssembler`](API-Reference-parrot.knowledge.graphindex.assemble).

## Class `GraphIndexBuilder`

Orchestrates the full GraphIndex pipeline.

Wires together extraction, embedding, assembly, resolution,
persistence, and analytics into :meth:`build` and
:meth:`ingest_document` flows.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `persistence` | `GraphPersistence` |  | An initialised ``GraphPersistence`` instance. |
| `embedder` | `'Embedder'` |  | An initialised ``GraphIndexEmbedder`` instance. |
| `output_dir` | `Path \| None` | `None` | Directory for generated reports and other artefacts. |
| `ignore_file` | `Path \| None` | `None` | Optional path to a ``.graphindexignore`` file. |
| `resolution_config` | `ResolutionConfig \| None` | `None` | Optional ``ResolutionConfig`` for cross-domain resolution threshold and caps. |
| `pageindex_toolkit` | `'PageIndexer \| None'` | `None` | Optional :class:`PageIndexToolkit`. When set, hierarchical loader sources are persisted as PageIndex trees (lean ToC + per-node markdown sidecars) and the resulting ``UniversalNode`` Section instances carry a ``content_ref`` that resolves to the body via :class:`NodeContentStore`. The toolkit's tree name is exposed on the ``Document`` UniversalNode as ``domain_tags['pageindex_tree_id']`` so the ontology's ``search_documents_scoped`` routing has a concrete target. Omit to keep the legacy in-memory path with no sidecar persistence. |
| `signal_config` | `SignalRelevanceConfig \| None` | `None` | Optional :class:`SignalRelevanceConfig` (FEAT-190). Stored only; the builder does not invoke the signal scorer itself. Downstream consumers (analytics report, FEAT-192 toolkit, the LLM-Wiki orchestrator) read this attribute when they need to score node relevance with tenant-specific weights instead of library defaults. |
| `detect_communities_enabled` | `bool` | `False` | When True, run community detection (FEAT-191 Louvain, or FEAT-401 Leiden — see ``community_algorithm``) between resolve and persist; the partition is stored on ``self.last_community_result`` and ``community_id`` is written into every node's ``domain_tags`` so it round-trips through persistence. Default False — opt-in. |
| `community_resolution` | `float` | `1.0` | Resolution parameter (Louvain γ / Leiden ``resolution_parameter``); >1.0 finds smaller/tighter communities. |
| `community_algorithm` | `str` | `'leiden'` | Which community detection algorithm to run — ``"leiden"`` (default, FEAT-401) or ``"louvain"``. Forwarded to ``detect_communities(algorithm=...)``; Leiden silently falls back to Louvain with a logged warning when ``leidenalg``/``python-igraph`` are not installed. |
| `code_extractor_class` | `type` | `CodeExtractor` | The ``CodeExtractor`` subclass to use for Python source files (FEAT-240). Defaults to ``CodeExtractor``. Pass ``OdooCodeExtractor`` to enable Odoo model extraction. |
| `export_html_enabled` | `bool` | `False` | When True and ``output_dir`` is set, emit an interactive ``graph.html`` map plus a serialized ``graph.json`` after analytics. Communities colour the nodes and god nodes are sized/highlighted, so pairing this with ``detect_communities_enabled=True`` yields the richest map. Default False — opt-in. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `last_community_result` | `CommunitiesResult \| None` |  |

### Method `GraphIndexBuilder.build`

Full reindex: run all 6 stages in sequence.

Extractors run concurrently (stage 1 via ``asyncio.gather``).
Stages 2-6 run sequentially.

`build(sources: SourceConfig, ctx: TenantContext) -> BuildResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sources` | `SourceConfig` |  | Source configuration describing what to index. |
| `ctx` | `TenantContext` |  | Tenant context for ArangoDB and pgvector namespacing. |

Returns: `BuildResult` — ``BuildResult`` with node/edge counts and optional report path.

### Method `GraphIndexBuilder.ingest_document`

Incremental per-document refresh.

Re-runs extraction stages for the given document URI only.
Replaces the document's slice in ArangoDB atomically via
``GraphPersistence.replace_document_slice``.

Report is NOT regenerated automatically — call
``regenerate_report(ctx)`` explicitly if needed.

`ingest_document(uri: str, ctx: TenantContext) -> IngestResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `str` |  | URI of the document to reprocess. |
| `ctx` | `TenantContext` |  | Tenant context. |

Returns: `IngestResult` — ``IngestResult`` with replacement counts.

### Method `GraphIndexBuilder.regenerate_report`

On-demand report refresh from current graph state.

This method is intentionally lazy and explicit — it is NOT
triggered automatically by ``ingest_document``.

`regenerate_report(ctx: TenantContext) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context (used to scope persisted data retrieval and the frontmatter resource URI in GRAPH_REPORT.md). |

Returns: `Path` — Path to the generated ``GRAPH_REPORT.md``.

Raises:

- `ValueError` — If the builder was constructed without an
``output_dir`` — there is nowhere to write the report.

## Alias `GraphPersistence`

Re-exported from [`parrot.knowledge.graphindex.protocols.GraphPersistence`](API-Reference-parrot.knowledge.graphindex.protocols).

## Alias `IncrementalPersistence`

Re-exported from [`parrot.knowledge.graphindex.protocols.IncrementalPersistence`](API-Reference-parrot.knowledge.graphindex.protocols).

## Alias `IngestResult`

Re-exported from [`parrot.knowledge.graphindex.schema.IngestResult`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `LoaderExtractor`

Re-exported from [`parrot.knowledge.graphindex.extractors.loader.LoaderExtractor`](API-Reference-parrot.knowledge.graphindex.extractors.loader).

## Alias `PLAIN_TEXT_EXTENSIONS`

Re-exported from [`parrot.knowledge.graphindex.extractors.loader.PLAIN_TEXT_EXTENSIONS`](API-Reference-parrot.knowledge.graphindex.extractors.loader).

## Alias `PageIndexer`

Re-exported from [`parrot.knowledge.graphindex.protocols.PageIndexer`](API-Reference-parrot.knowledge.graphindex.protocols).

## Alias `PlainTextLoader`

Re-exported from [`parrot.knowledge.graphindex.extractors.loader.PlainTextLoader`](API-Reference-parrot.knowledge.graphindex.extractors.loader).

## Alias `Provenance`

Re-exported from [`parrot.knowledge.graphindex.schema.Provenance`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `ResolutionConfig`

Re-exported from [`parrot.knowledge.graphindex.resolve.ResolutionConfig`](API-Reference-parrot.knowledge.graphindex.resolve).

## Alias `SignalRelevanceConfig`

Re-exported from [`parrot.knowledge.graphindex.signals.SignalRelevanceConfig`](API-Reference-parrot.knowledge.graphindex.signals).

## Alias `SkillExtractor`

Re-exported from [`parrot.knowledge.graphindex.extractors.skill.SkillExtractor`](API-Reference-parrot.knowledge.graphindex.extractors.skill).

## Alias `SourceConfig`

Re-exported from [`parrot.knowledge.graphindex.schema.SourceConfig`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `compute_analytics`

Re-exported from [`parrot.knowledge.graphindex.analytics.compute_analytics`](API-Reference-parrot.knowledge.graphindex.analytics).

## Alias `compute_inter_community_graph`

Re-exported from [`parrot.knowledge.graphindex.inter_community.compute_inter_community_graph`](API-Reference-parrot.knowledge.graphindex.inter_community).

## Alias `detect_communities`

Re-exported from [`parrot.knowledge.graphindex.communities.detect_communities`](API-Reference-parrot.knowledge.graphindex.communities).

## Alias `generate_report`

Re-exported from [`parrot.knowledge.graphindex.analytics.generate_report`](API-Reference-parrot.knowledge.graphindex.analytics).

## Attribute `logger`

## Alias `resolve_cross_domain`

Re-exported from [`parrot.knowledge.graphindex.resolve.resolve_cross_domain`](API-Reference-parrot.knowledge.graphindex.resolve).
