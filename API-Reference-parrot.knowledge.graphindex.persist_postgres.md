# parrot.knowledge.graphindex.persist_postgres

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/graphindex/persist_postgres.py)

Postgres persistence backend for GraphIndex (FEAT-520 Module 2).

``PostgresPersistence`` is the third GraphIndex backend, sitting next to
``ArangoPersistence`` (ArangoDB, ``persist_arango.py``) and ``SQLitePersistence``
(``persist_sqlite.py``). Its public API mirrors ``ArangoPersistence``
exactly (duck-typed, same as the SQLite sibling) so ``GraphPublisher`` and
the builder pipeline work unchanged.

Writes are bitemporal and append-only (spec D1/D2): a correction truncates
the version covering its source date and inserts a new row in that temporal
slot in the same transaction — content columns are NEVER ``UPDATE``d. The
default read path is current-time (``upper_inf(validity)``); ``as_of``,
``history`` and ``diff`` expose the temporal contract.

Three schema fields on ``UniversalNode`` (``parent_id``, ``embedding_ref``,
``source_date``) have no dedicated column in the shared ``graphindex.*`` schema (spec §2 DDL
— Module 1 intentionally keeps the identity/state tables lean). They round
-trip through a private ``"_pg_extra"`` key nested inside the existing
``node_versions.domain_tags`` jsonb column instead of widening the schema
outside this task's file scope. Likewise ``UniversalEdge`` has no
``evidence_ref`` field (spec U3 is a DB-level concept); the value is read
from/written to ``edge.domain_tags["evidence_ref"]``, the exact
extensibility seam the model's own docstring describes for domain-specific
data (FEAT-392 precedent).

FEAT-520 Module 3 adds the graph commit protocol (``apply_update``/
``get_commit``/``list_commits``/``revert_commit``), mirroring
``ArangoPersistence``/``SQLitePersistence`` behaviorally
(``tests/knowledge/graphindex/test_persist_commit_protocol.py`` is the
parity bar). Deviation from the ArangoDB sibling, worth calling out: on
Postgres the pre-image capture, the ``commits``/``commit_items`` rows, and
every mutation happen inside ONE ``conn.transaction()`` — a mid-apply
crash rolls back everything, including the audit trail itself. Arango's
"visible in audit trail even on partial failure" compromise does not
apply here; the engine's transaction IS the atomicity guarantee, so no
per-tenant ``asyncio.Lock`` is needed (matches sibling ``seq`` ordering
via the ``commits.seq`` IDENTITY column). "Removal" (``removed_nodes``/
``removed_edges``) never physically deletes — it closes the ``validity``
range (tombstone-by-range), so history/temporal reads (TASK-2767) still
see it. New commits record every range they move, and ``revert_commit``
restores those exact ranges and their attached vectors after checking that
no later write moved them. Legacy commit items without range undo retain
the original fresh-row pre-image path.

FEAT-520 Module 4 adds the temporal READ contract (``as_of``/``history``/
``diff``, spec D5) — Postgres-only in v1. ``SQLitePersistence`` and
``ArangoPersistence`` do NOT grow these methods; callers feature
-detect via ``hasattr``.

FEAT-520 Module 6 adds ``upsert_embeddings`` — in-schema embeddings keyed
``(version_id, model)`` (spec U4: ``PgVectorStore`` is explicitly NOT
involved; zero ``parrot.stores.*`` imports). This gives TASK-2771's
hybrid retrieval a KNN leg inside the same transaction snapshot as the
graph and FTS legs.

FEAT-520 Module 7 adds ``hybrid_retrieve`` (spec D6/G5, deliberately named
to avoid colliding with ``PgVectorStore.hybrid_search`` — spec C2): graph
expansion (recursive CTE from ``seeds``), pgvector KNN, and ``ts_rank_cd``
FTS run as CTEs of ONE SQL statement against the same ``as_of`` snapshot,
fused with RRF (``Σ w_leg/(60+rank_leg)``, ``_RRF_K=60`` parity with
``pageindex/hybrid_search.py``) in SQL. The graph leg's "rank" is derived
from BFS depth order (closest-first), unifying all three legs under the
same RRF formula rather than a separate depth-decay term. CTE order
(graph→semantic: hood-restricted KNN when both ``seeds`` and
``query_embedding`` are given) follows TASK-2770's spike decision
(``artifacts/logs/feat-520-oq3-spike.md``). Cross-encoder re-ranking runs
in Python through the existing ``parrot.rerankers`` seam, copying
``HybridPageIndexSearch._apply_reranker``'s fallback semantics (failure or
NaN score → fused order).

## Alias `AbstractReranker`

Re-exported from [`parrot.rerankers.abstract.AbstractReranker`](API-Reference-parrot.rerankers.abstract).

## Alias `AssertionMeta`

Re-exported from [`parrot.knowledge.graphindex.schema.AssertionMeta`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `CommitReceipt`

Re-exported from [`parrot.knowledge.graphindex.schema.CommitReceipt`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `EntityHit`

Re-exported from [`parrot.knowledge.graphindex.crossing.EntityHit`](API-Reference-parrot.knowledge.graphindex.crossing).

## Alias `EntityPage`

Re-exported from [`parrot.knowledge.graphindex.crossing.EntityPage`](API-Reference-parrot.knowledge.graphindex.crossing).

## Alias `EntityQuery`

Re-exported from [`parrot.knowledge.graphindex.crossing.EntityQuery`](API-Reference-parrot.knowledge.graphindex.crossing).

## Alias `GRAPHINDEX_FTS_REGCONFIG`

Re-exported from [`parrot.knowledge.graphindex.pg_schema.GRAPHINDEX_FTS_REGCONFIG`](API-Reference-parrot.knowledge.graphindex.pg_schema).

## Alias `GraphUpdate`

Re-exported from [`parrot.knowledge.graphindex.schema.GraphUpdate`](API-Reference-parrot.knowledge.graphindex.schema).

## Class `HybridCandidate`

One fused candidate from ``hybrid_retrieve`` (pre- or post-rerank).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  |  |
| `version_id` | `int` |  |  |
| `title` | `str` |  |  |
| `score` | `float` |  |  |
| `signals` | `dict[str, float]` |  |  |
| `body_ref` | `Optional[str]` | `None` |  |
| `evidence` | `list[dict]` |  |  |
| `snippet` | `str` | `''` |  |

## Class `NodeVersionRow`

One row of ``graphindex.node_versions``, as returned by ``history()``/``as_of()``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `version_id` | `int` |  |  |
| `concept_id` | `str` |  |  |
| `valid_from` | `datetime` |  |  |
| `valid_to` | `Optional[datetime]` | `None` |  |
| `tx_from` | `datetime` |  |  |
| `title` | `str` |  |  |
| `summary` | `str` | `''` |  |
| `body` | `Optional[str]` | `None` |  |
| `body_ref` | `Optional[str]` | `None` |  |
| `provenance` | `str` | `'extracted'` |  |
| `derived` | `bool` | `False` |  |

## Class `PostgresPersistence`

Postgres-backed GraphIndex persistence over one configured schema.

Public API mirrors ``ArangoPersistence`` (``persist_arango.py``) — duck
-typed, same as ``SQLitePersistence`` — plus the temporal (TASK-2767)
and hybrid-retrieval (TASK-2771) extensions added later in this file.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `Optional[str]` | `None` | asyncpg-compatible DSN. Ignored when ``pool`` is supplied. |
| `pool` | `Optional[asyncpg.Pool]` | `None` | An existing asyncpg pool to reuse instead of creating one. It must have the pgvector codec registered; ``create_pg_pool`` returns a correctly configured pool. |
| `schema` | `str` | `'graphindex'` | The Postgres schema name housing the GraphIndex tables. |
| `tenant_id` | `Optional[str]` | `None` | Optional tenant binding. Bound instances reject calls whose context is absent or names a different tenant. |

### Method `PostgresPersistence.close`

Close the pool if this instance created it.

`close() -> None`

### Method `PostgresPersistence.persist_graph`

Persist all nodes and edges for a tenant graph.

Corrections close the current version's validity range and insert
a new row (spec D2); identical content is a no-op.

`persist_graph(ctx: TenantContext, nodes: list[UniversalNode], edges: list[UniversalEdge]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `nodes` | `list[UniversalNode]` |  | All graph nodes to persist. |
| `edges` | `list[UniversalEdge]` |  | All graph edges to persist. |

Returns: `dict[str, Any]` — ``{"nodes_persisted": N, "edges_persisted": M}``

### Method `PostgresPersistence.replace_document_slice`

Atomically replace all nodes/edges for a single document.

Closes the current versions/edges scoped to ``document_uri`` and
upserts the new slice, all in one transaction — a concurrent
reader never observes a partial state. Canonical nodes
(``source_uri`` starting with ``odoo-model://``) are never closed,
even if their own URI is passed as ``document_uri``.

Nodes present in the OLD slice but absent from the new ``nodes``
list are truly removed — any currently-open edge touching one of
them is ALSO closed, regardless of that edge's own ``source_id``
stamp (an incoming edge from a different document into a node
this slice just dropped would otherwise dangle: still "current"
per its own validity range, but pointing at a concept_id with no
current version — ``load_graph`` does not itself filter edges by
endpoint currency).

`replace_document_slice(ctx: TenantContext, document_uri: str, nodes: list[UniversalNode], edges: list[UniversalEdge]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `document_uri` | `str` |  | URI of the document to replace. |
| `nodes` | `list[UniversalNode]` |  | Replacement nodes. |
| `edges` | `list[UniversalEdge]` |  | Replacement edges. |

Returns: `dict[str, Any]` — ``{"nodes_replaced": N, "edges_replaced": M}``

### Method `PostgresPersistence.file_hashes`

Return every ``(source_uri, sha1)`` from ``{schema}.files``, sorted by ``source_uri``.

``files`` is keyed by ``source_uri`` within this instance's schema.

`file_hashes(ctx: TenantContext) -> list[tuple[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context, validated when this instance is bound. |

Returns: `list[tuple[str, str]]` — The sorted pairs.

### Method `PostgresPersistence.is_stale`

Check whether a source file needs re-extraction.

`is_stale(ctx: TenantContext, source_uri: str, mtime: float, sha1: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context, validated when this instance is bound. |
| `source_uri` | `str` |  | The file's source URI as stored in ``files``. |
| `mtime` | `float` |  | Current filesystem modification time. |
| `sha1` | `str` |  | SHA-1 hex digest of the current file content. |

Returns: `bool` — ``True`` if the file should be re-extracted; ``False`` if the stored snapshot is still valid.

### Method `PostgresPersistence.load_graph`

Load and rehydrate the CURRENT tenant graph as schema models.

Only rows with an open validity range (``upper_inf(validity)``)
are returned — the current-time read path (spec D3). Rows with
enum values unknown to this code version are skipped with a
warning (forward-compat, sibling parity).

`load_graph(ctx: TenantContext) -> tuple[list[UniversalNode], list[UniversalEdge]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context, validated when this instance is bound. |

Returns: `tuple[list[UniversalNode], list[UniversalEdge]]` — ``(nodes, edges)`` lists of validated models.

### Method `PostgresPersistence.apply_update`

Apply a :class:`GraphUpdate` in one audited transaction.

Captures the pre-image of every touched node/edge (including
implicit incident edges of ``removed_nodes``) into
``commit_items``, records the commit row, then applies the writes.
Each item also records every validity range moved by its writes,
including repeated writes and removals in the same commit, so an
exact revert can restore those ranges and their attached vectors.
Removals close the ``validity`` range rather than deleting it.

`apply_update(ctx: TenantContext, update: GraphUpdate) -> CommitReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `update` | `GraphUpdate` |  | The validated update batch to apply. |

Returns: `CommitReceipt` — class:`CommitReceipt` describing the recorded commit.

### Method `PostgresPersistence.get_commit`

Return a recorded commit with its decoded payload and items.

`get_commit(ctx: TenantContext, commit_id: str) -> Optional[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context, validated when this instance is bound. |
| `commit_id` | `str` |  | The commit to fetch. |

Returns: `Optional[dict[str, Any]]` — A dict with the commit row, decoded ``payload``, and its ``items``, or ``None`` when unknown.

### Method `PostgresPersistence.list_commits`

List recorded commits, newest (highest ``seq``) first.

`list_commits(ctx: TenantContext, run_id: Optional[str] = None, agent_id: Optional[str] = None, limit: int = 50) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context, validated when this instance is bound. |
| `run_id` | `Optional[str]` | `None` | Optional filter on the producing run. |
| `agent_id` | `Optional[str]` | `None` | Optional filter on the producing agent. |
| `limit` | `int` | `50` | Maximum rows returned. |

Returns: `list[dict[str, Any]]` — Commit summary rows (payload omitted) as dicts; ``[]`` when the schema has no commits yet.

### Method `PostgresPersistence.revert_commit`

Restore the ranges or pre-images captured by a commit.

Refused when a LATER, non-reverted commit (higher ``seq``)
touched any of the same item keys — reverting would silently
clobber the newer write. Commits with range undo also refuse when
a non-commit write moved one of those ranges; all items are checked
before any range is restored. Legacy items with ``NULL`` undo keep
the pre-image restoration path.

`revert_commit(ctx: TenantContext, commit_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `commit_id` | `str` |  | The commit to revert. |

Returns: `dict[str, Any]` — ``{"status": "reverted", ...}`` on success or ``{"error": ...}`` on refusal/unknown commit.

### Method `PostgresPersistence.as_of`

Return the graph snapshot valid at time ``t``.

A caller can swap ``load_graph()`` for ``as_of(now())`` transparently
— both filter on the same ``validity`` predicate, just expressed
differently (``upper_inf(validity)`` vs. ``validity @> $t``).

`as_of(ctx: TenantContext, t: datetime) -> tuple[list[UniversalNode], list[UniversalEdge]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context, validated when this instance is bound. |
| `t` | `datetime` |  | The point in time to snapshot (must be timezone-aware). |

Returns: `tuple[list[UniversalNode], list[UniversalEdge]]` — ``(nodes, edges)`` valid at ``t``.

### Method `PostgresPersistence.history`

Return every version row of a concept, ordered oldest first.

`history(ctx: TenantContext, concept_id: str) -> list[NodeVersionRow]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context, validated when this instance is bound. |
| `concept_id` | `str` |  | The concept to list version history for. |

Returns: `list[NodeVersionRow]` — Ordered ``NodeVersionRow`` list (including closed ranges); ``[]`` for an unknown ``concept_id``.

### Method `PostgresPersistence.diff`

Return a structured diff of a concept between two points in time.

LLM-consumable: version rows and edge deltas, never raw-text
comparison.

`diff(ctx: TenantContext, concept_id: str, t1: datetime, t2: datetime) -> TemporalDiff`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context, validated when this instance is bound. |
| `concept_id` | `str` |  | The concept to diff. |
| `t1` | `datetime` |  | Start of the comparison window (timezone-aware). |
| `t2` | `datetime` |  | End of the comparison window (timezone-aware). |

Returns: `TemporalDiff` — class:`TemporalDiff` with version changes and incident edge deltas.

### Method `PostgresPersistence.upsert_embeddings`

Attach vectors to the current version of each concept.

`upsert_embeddings(ctx: TenantContext, vectors: Mapping[str, Sequence[float]] | Sequence[tuple[str, Sequence[float]]], *, model: str = '', nodes: Optional[Sequence[UniversalNode]] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context, validated when this instance is bound. |
| `vectors` | `Mapping[str, Sequence[float]] \| Sequence[tuple[str, Sequence[float]]]` |  | Concept-id mapping or sequence of ``(concept_id, vector)`` pairs. |
| `model` | `str` | `''` | Embedding model identifier. |
| `nodes` | `Optional[Sequence[UniversalNode]]` | `None` | Nodes whose text produced the vectors. When provided, a vector is written only if the current title, summary, and body still match. |

Returns: `int` — Number of embedding rows actually written.

Raises:

- `ValueError` — When a vector does not have ``GRAPHINDEX_EMBEDDING_DIM`` numbers.

### Method `PostgresPersistence.hybrid_retrieve`

One-pass hybrid retrieval: graph + KNN + FTS, RRF-fused in SQL.

All three legs are CTEs of ONE SQL statement (one ``fetch`` call)
against the SAME ``as_of`` snapshot — no leg can see a version/edge
the others can't. RRF fusion (``Σ w_leg/(60+rank_leg)``, spec D6)
happens in SQL; the graph leg's "rank" is its BFS depth order
(closest-first) so all three legs share one fusion formula. CTE
order follows TASK-2770's spike decision: when both ``seeds`` and
``query_embedding`` are given, the KNN leg is restricted to the
graph hood (graph→semantic — the measured winner at depth <=3).

Re-ranking uses ``fts_terms`` as the query text (this call has no
separate ``query_text`` param — the normative signature is spec
§2's; when a reranker is supplied without ``fts_terms``, reranking
is skipped and the fused order is returned, documented here since
the spec left the choice open).

`hybrid_retrieve(ctx: TenantContext, *, query_embedding: Optional[Sequence[float]] = None, model: Optional[str] = None, fts_terms: Optional[str] = None, fts_fallback_terms: Optional[str] = None, seeds: Optional[list[str]] = None, as_of: Optional[datetime] = None, weights: Optional[dict[str, float]] = None, limit: int = 20, reranker: Optional[AbstractReranker] = None, rerank_top_k: int = 10) -> list[HybridCandidate]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context — its ``tenant_id`` doubles as the FTS regconfig namespace when ``fts_terms`` is given (this call has no per-row namespace to key off of, unlike the write paths). |
| `query_embedding` | `Optional[Sequence[float]]` | `None` | KNN leg query vector. |
| `model` | `Optional[str]` | `None` | Optional embedding model restriction for the KNN leg. |
| `fts_terms` | `Optional[str]` | `None` | FTS leg query text (``websearch_to_tsquery`` syntax) — also the re-ranking query text. |
| `fts_fallback_terms` | `Optional[str]` | `None` | Optional relaxed FTS query, used only if the primary FTS query has no matches in this snapshot. Evaluated before ranking/cutting, independently of vector/graph hits. |
| `seeds` | `Optional[list[str]]` | `None` | Graph leg seed ``concept_id``s. |
| `as_of` | `Optional[datetime]` | `None` | Point in time for all three legs; ``None`` selects current open-ended versions. Must be timezone-aware. |
| `weights` | `Optional[dict[str, float]]` | `None` | Per-leg RRF weight overrides (``{"graph": ..., "knn": ..., "fts": ...}``). |
| `limit` | `int` | `20` | Maximum fused candidates returned. |
| `reranker` | `Optional[AbstractReranker]` | `None` | Optional cross-encoder reranker. |
| `rerank_top_k` | `int` | `10` | Maximum results after re-ranking. |

Returns: `list[HybridCandidate]` — Fused (and optionally re-ranked) :class:`HybridCandidate` list.

Raises:

- `ValueError` — When none of ``query_embedding``/``fts_terms``/
``seeds`` is given, or ``as_of`` is a naive datetime.

### Method `PostgresPersistence.find_by_entities`

Return the current nodes that satisfy every part of ``query``, newest first, with the exact total.

`find_by_entities(ctx: TenantContext, query: EntityQuery) -> EntityPage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `query` | `EntityQuery` |  | The validated request. Every value travels as a parameter. |

Returns: `EntityPage`

Raises:

- `ValueError` — When ``query.cursor`` is not valid.

## Alias `SearchResult`

Re-exported from [`parrot.models.stores.SearchResult`](API-Reference-parrot.models.stores).

## Class `TemporalDiff`

Structured output of ``diff(concept_id, t1, t2)`` — LLM-consumable.

Never "compare these two texts": ``version_changes``/``edges_added``/
``edges_removed`` are structured rows, not prose.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  |  |
| `t1` | `datetime` |  |  |
| `t2` | `datetime` |  |  |
| `version_changes` | `list[dict]` |  |  |
| `edges_added` | `list[dict]` |  |  |
| `edges_removed` | `list[dict]` |  |  |

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Attribute `Undo`

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `create_pg_pool`

Re-exported from [`parrot.knowledge.graphindex.pg_schema.create_pg_pool`](API-Reference-parrot.knowledge.graphindex.pg_schema).

## Alias `decode_cursor`

Re-exported from [`parrot.knowledge.graphindex.crossing.decode_cursor`](API-Reference-parrot.knowledge.graphindex.crossing).

## Alias `encode_cursor`

Re-exported from [`parrot.knowledge.graphindex.crossing.encode_cursor`](API-Reference-parrot.knowledge.graphindex.crossing).

## Alias `ensure_schema`

Re-exported from [`parrot.knowledge.graphindex.pg_schema.ensure_schema`](API-Reference-parrot.knowledge.graphindex.pg_schema).

## Alias `fts_document`

Re-exported from [`parrot.knowledge.graphindex.crossing.fts_document`](API-Reference-parrot.knowledge.graphindex.crossing).

## Attribute `logger`

## Alias `resolve_regconfig`

Re-exported from [`parrot.knowledge.graphindex.pg_schema.resolve_regconfig`](API-Reference-parrot.knowledge.graphindex.pg_schema).

## Alias `validate_embedding_dim`

Re-exported from [`parrot.knowledge.graphindex.pg_schema.validate_embedding_dim`](API-Reference-parrot.knowledge.graphindex.pg_schema).
