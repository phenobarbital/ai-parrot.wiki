# parrot.knowledge.graphindex.persist_arango

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/graphindex/persist_arango.py)

Persistence stage for GraphIndex.

Writes assembled graph nodes and edges to ArangoDB via
a ``GraphDocumentStore`` and embeddings to pgvector.  Supports atomic
per-document replacement for incremental refresh via soft-delete-then-upsert.

Also implements the **graph commit protocol** (``apply_update`` /
``load_graph`` / ``get_commit`` / ``list_commits`` / ``revert_commit``)
so :class:`~parrot.knowledge.graphindex.publish.GraphPublisher` can use
ArangoDB as the durable agent-memory backend, mirroring
``SQLitePersistence``. Commits live in two per-tenant collections:

- ``gi_commits`` — one doc per commit (``_key`` = commit id) carrying
  op/agent_id/run_id/asserted_by/reason/committed_at/payload/reverted_at
  and a monotonic ``seq`` (Arango has no rowid; ``seq`` orders commits
  for revert-conflict detection).
- ``gi_commit_items`` — one doc per touched node/edge with its
  ``collection`` and pre-image (``prior``), enabling revert.

ArangoDB exposes no multi-statement transactions through the store, so
``apply_update`` is serialized by the per-tenant ``asyncio.Lock`` (the
same single-writer expectation ``replace_document_slice`` already
carries) and records the commit + items BEFORE applying mutations, so a
crash mid-apply is at least visible in the audit trail.

## Class `ArangoPersistence`

Persists GraphIndex nodes, edges, and embeddings to ArangoDB + pgvector.

Provides per-tenant locking to prevent race conditions during the
soft-delete-then-upsert sequence in ``replace_document_slice``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `'GraphDocumentStore'` |  | An initialised ``GraphDocumentStore`` (the ArangoDB ``ArangoOntologyGraphStore``). |

### Method `ArangoPersistence.close`

Close the client only when this persistence created it.

A caller-supplied ``graph_store`` (``_owned_client is None``) keeps
ownership of its own client and is never closed here.

`close() -> None`

### Method `ArangoPersistence.persist_graph`

Persist all nodes and edges to ArangoDB.

Nodes are routed to per-kind vertex collections.
Edges are routed to per-kind edge collections.

`persist_graph(ctx: TenantContext, nodes: list[UniversalNode], edges: list[UniversalEdge]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context (db name, schema, ontology). |
| `nodes` | `list[UniversalNode]` |  | All nodes to persist. |
| `edges` | `list[UniversalEdge]` |  | All edges to persist. |

Returns: `dict[str, Any]` — Summary dict with ``nodes_persisted`` and ``edges_persisted`` counts.

### Method `ArangoPersistence.replace_document_slice`

Atomic per-document replacement: soft-delete old slice, upsert new.

Acquires a per-tenant lock to serialise concurrent writes.

`replace_document_slice(ctx: TenantContext, document_uri: str, nodes: list[UniversalNode], edges: list[UniversalEdge]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `document_uri` | `str` |  | URI of the document being replaced.  Used to identify the old nodes for soft-deletion. |
| `nodes` | `list[UniversalNode]` |  | New nodes for this document. |
| `edges` | `list[UniversalEdge]` |  | New edges for this document. |

Returns: `dict[str, Any]` — Summary dict with counts.

### Method `ArangoPersistence.load_graph`

Load and rehydrate the full tenant graph as schema models.

Scans every vertex collection (active docs only — soft-deleted
nodes are excluded) and every edge collection. Documents with
enum values unknown to this code version are skipped with a
warning. Returns ``([], [])`` when the store is unreachable —
read parity with ``SQLitePersistence`` on a missing database.

`load_graph(ctx: TenantContext) -> tuple[list[UniversalNode], list[UniversalEdge]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |

Returns: `tuple[list[UniversalNode], list[UniversalEdge]]` — ``(nodes, edges)`` lists of validated models.

### Method `ArangoPersistence.apply_update`

Apply a :class:`GraphUpdate` as one audited, revertible commit.

Captures the pre-image of every touched document (including the
implicit incident edges of ``removed_nodes``) into
``gi_commit_items``, records the commit doc, then applies the
writes: node/edge upserts, soft-deletion of removed nodes (the
store's tombstone convention), and hard removal of removed
edges. The commit + items are written BEFORE the mutations so a
mid-apply failure remains visible in the audit trail.

`apply_update(ctx: TenantContext, update: GraphUpdate) -> CommitReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `update` | `GraphUpdate` |  | The validated update batch to apply. |

Returns: `CommitReceipt` — class:`CommitReceipt` describing the recorded commit.

### Method `ArangoPersistence.get_commit`

Return a recorded commit with its payload and items.

`get_commit(ctx: TenantContext, commit_id: str) -> Optional[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `commit_id` | `str` |  | The commit to fetch. |

Returns: `Optional[dict[str, Any]]` — A dict with the commit fields, ``payload``, and ``items``, or ``None`` when unknown.

### Method `ArangoPersistence.list_commits`

List recorded commits, newest first.

`list_commits(ctx: TenantContext, run_id: Optional[str] = None, agent_id: Optional[str] = None, limit: int = 50) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `run_id` | `Optional[str]` | `None` | Optional filter on the producing run. |
| `agent_id` | `Optional[str]` | `None` | Optional filter on the producing agent. |
| `limit` | `int` | `50` | Maximum rows returned. |

Returns: `list[dict[str, Any]]` — Commit summary dicts (payload omitted); ``[]`` when the commit collections are missing or the store is unreachable.

### Method `ArangoPersistence.revert_commit`

Restore the pre-images captured by a commit.

Documents that had a pre-image are restored to it; documents the
commit created (no pre-image) are hard-removed (so ``load_graph``
never sees them). The revert is refused when a LATER commit
(higher ``seq``, not itself reverted) touched any of the same
item keys.

`revert_commit(ctx: TenantContext, commit_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `TenantContext` |  | Tenant context. |
| `commit_id` | `str` |  | The commit to revert. |

Returns: `dict[str, Any]` — ``{"status": "reverted", ...}`` on success or ``{"error": ...}`` on refusal/unknown commit.

## Alias `AssertionMeta`

Re-exported from [`parrot.knowledge.graphindex.schema.AssertionMeta`](API-Reference-parrot.knowledge.graphindex.schema).

## Attribute `COMMITS_COLLECTION`

## Attribute `COMMIT_ITEMS_COLLECTION`

## Alias `CommitReceipt`

Re-exported from [`parrot.knowledge.graphindex.schema.CommitReceipt`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `EDGE_KIND_TO_COLLECTION`

Re-exported from [`parrot.knowledge.graphindex.meta_ontology.EDGE_KIND_TO_COLLECTION`](API-Reference-parrot.knowledge.graphindex.meta_ontology).

## Alias `GraphDocumentStore`

Re-exported from [`parrot.knowledge.ontology.contracts.GraphDocumentStore`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `GraphUpdate`

Re-exported from [`parrot.knowledge.graphindex.schema.GraphUpdate`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `KIND_TO_COLLECTION`

Re-exported from [`parrot.knowledge.graphindex.meta_ontology.KIND_TO_COLLECTION`](API-Reference-parrot.knowledge.graphindex.meta_ontology).

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Function `create_arango_persistence`

Build an :class:`ArangoPersistence` (graph backend registry target).

`create_arango_persistence(*, graph_store: 'GraphDocumentStore | None' = None, arango_params: dict[str, Any] | None = None, tenant_ctx: TenantContext | None = None) -> ArangoPersistence`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `graph_store` | `'GraphDocumentStore \| None'` | `None` | An existing document store to wrap. When omitted, an ``ArangoOntologyGraphStore`` is created (lazily importing the driver). |
| `arango_params` | `dict[str, Any] \| None` | `None` | Optional connection parameters; when given and no store is supplied, an asyncdb ArangoDB client is built from them. |
| `tenant_ctx` | `TenantContext \| None` | `None` | Accepted for registry-signature parity; unused (the tenant context is passed per call). |

Returns: `ArangoPersistence` — A ready ``ArangoPersistence``.

## Alias `edge_key`

Re-exported from [`parrot.knowledge.graphindex.protocols.edge_key`](API-Reference-parrot.knowledge.graphindex.protocols).

## Attribute `logger`
