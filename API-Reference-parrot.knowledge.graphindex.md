# parrot.knowledge.graphindex

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/graphindex/__init__.py)

GraphIndex — Structured Knowledge Graph Indexing for AI-Parrot.

This package provides a unified knowledge graph that spans code, documents,
and skills within a single tenant. It is organized as a 6-stage pipeline:

1. Extract  — Code, Loader, and SKILL.md extractors emit UniversalNode/UniversalEdge
2. Embed    — Batch embedding via EmbeddingModel → FAISS (hot) + pgvector (persistent)
3. Assemble — rustworkx PyDiGraph built in-process from node/edge streams
4. Resolve  — Level 1 cosine-similarity cross-domain edge inference
5. Persist  — ArangoOntologyGraphStore → ArangoDB + embeddings → pgvector
6. Analyze  — Centrality, surprising connections, GRAPH_REPORT.md generation

The agent-facing toolkit lives in ``parrot_tools.graphindex.toolkit``.

## Alias `AssertionMeta`

Re-exported from [`parrot.knowledge.graphindex.schema.AssertionMeta`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `BuildResult`

Re-exported from [`parrot.knowledge.graphindex.schema.BuildResult`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `CommitReceipt`

Re-exported from [`parrot.knowledge.graphindex.schema.CommitReceipt`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `EdgeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.EdgeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `GraphProjectionReport`

Re-exported from [`parrot.knowledge.graphindex.schema.GraphProjectionReport`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `GraphUpdate`

Re-exported from [`parrot.knowledge.graphindex.schema.GraphUpdate`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `IngestResult`

Re-exported from [`parrot.knowledge.graphindex.schema.IngestResult`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `NodeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.NodeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `Provenance`

Re-exported from [`parrot.knowledge.graphindex.schema.Provenance`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `SourceConfig`

Re-exported from [`parrot.knowledge.graphindex.schema.SourceConfig`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `stable_edge_id`

Re-exported from [`parrot.knowledge.graphindex.schema.stable_edge_id`](API-Reference-parrot.knowledge.graphindex.schema).
