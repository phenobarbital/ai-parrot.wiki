# parrot.knowledge.graphindex.protocols

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/graphindex/protocols.py)

Structural contracts the GraphIndex / wiki graph tree consumes (FEAT-540 M2 + M7).

Runtime imports are stdlib-only. Framework classes satisfy these Protocols structurally; they never inherit.

## Class `CapabilityUnavailable`

The selected graph backend does not implement an optional capability.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `str` |  |  |
| `capability` | `str` |  |  |

## Class `Embedder`

Vector provider for graph nodes — the subset builder/retriever/signals call.

### Method `Embedder.embed_nodes`

`embed_nodes(nodes: list[Any], batch_size: int = 64) -> list[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `list[Any]` |  |  |
| `batch_size` | `int` | `64` |  |

Returns: `list[Any]`

### Method `Embedder.get_embedding`

`get_embedding(node_id: str) -> Any | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  |  |

Returns: `Any | None`

### Method `Embedder.search_similar`

`search_similar(query: str, /, top_k: int = 10) -> list[tuple[str, float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `top_k` | `int` | `10` |  |

Returns: `list[tuple[str, float]]`

## Class `EmbeddingPersistence`

Backends that durably store vectors (durable vectors live here, not in the embedder).

### Method `EmbeddingPersistence.upsert_embeddings`

Attach vectors to the current version of each node id; return the rows written.

With ``nodes``, a vector is stored only when the current version has the same title, summary and body as the
node that was embedded. Ids without a current version are skipped.

`upsert_embeddings(ctx: Any, vectors: Mapping[str, Sequence[float]], *, model: str = '', nodes: Sequence[Any] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `vectors` | `Mapping[str, Sequence[float]]` |  |  |
| `model` | `str` | `''` |  |
| `nodes` | `Sequence[Any] \| None` | `None` |  |

Returns: `int`

## Class `EntityCrossingPersistence`

Backends that answer an exhaustive entity crossing.

### Method `EntityCrossingPersistence.find_by_entities`

Return one page of every current node that satisfies ``query``, newest first, with the exact total.

Raises ``ValueError`` on an invalid cursor. A tenant without data reads as an empty page.

`find_by_entities(ctx: Any, query: EntityQuery) -> EntityPage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `query` | `EntityQuery` |  |  |

Returns: `EntityPage`

## Alias `EntityPage`

Re-exported from [`parrot.knowledge.graphindex.crossing.EntityPage`](API-Reference-parrot.knowledge.graphindex.crossing).

## Alias `EntityQuery`

Re-exported from [`parrot.knowledge.graphindex.crossing.EntityQuery`](API-Reference-parrot.knowledge.graphindex.crossing).

## Class `GraphPersistence`

Base contract every GraphIndex backend satisfies (persist_sqlite.py is the reference).

Semantics:
- ``apply_update`` is atomic — all items land or none — and allocates ``CommitReceipt.seq``
  INSIDE the same transaction/batch, strictly monotonic per tenant (SQLite: rowid/seq table,
  Postgres: sequence, Arango: ``_next_seq`` doc; HelixDB: Meta counter);
- edge identity is ``edge_key(source_id, target_id, kind)`` — ``protocols.py`` exports one
  canonical ``edge_key()`` and a backend never duplicates an edge with the same key inside
  one commit;
- pre-images captured by a commit include the node state AND the incident edges removed with a
  node, so ``revert_commit`` restores both; revert is itself a new commit;
- revert conflict rule: a later commit (higher ``seq``) touching any item key of the commit being
  reverted => ``revert_commit`` is refused with the conflicting commit id;
- ``replace_document_slice`` is atomic per ``document_uri`` and idempotent on identical input;
- ``load_graph`` returns the CURRENT graph (no soft-deleted items);
- a missing tenant store is created lazily by the first write and reads as empty, never as an error;
- backend errors propagate as the driver's exception — a backend never swallows them into an
  empty result.
The conformance suite asserts every bullet against every registered backend.

### Method `GraphPersistence.persist_graph`

`persist_graph(ctx: Any, nodes: list[Any], edges: list[Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `nodes` | `list[Any]` |  |  |
| `edges` | `list[Any]` |  |  |

Returns: `dict[str, Any]`

### Method `GraphPersistence.replace_document_slice`

`replace_document_slice(ctx: Any, document_uri: str, nodes: list[Any], edges: list[Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `document_uri` | `str` |  |  |
| `nodes` | `list[Any]` |  |  |
| `edges` | `list[Any]` |  |  |

Returns: `dict[str, Any]`

### Method `GraphPersistence.load_graph`

`load_graph(ctx: Any) -> tuple[list[Any], list[Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |

Returns: `tuple[list[Any], list[Any]]`

### Method `GraphPersistence.apply_update`

`apply_update(ctx: Any, update: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `update` | `Any` |  |  |

Returns: `Any`

### Method `GraphPersistence.get_commit`

`get_commit(ctx: Any, commit_id: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `commit_id` | `str` |  |  |

Returns: `dict[str, Any] | None`

### Method `GraphPersistence.list_commits`

`list_commits(ctx: Any, *, run_id: str | None = None, agent_id: str | None = None, limit: int = 50) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `run_id` | `str \| None` | `None` |  |
| `agent_id` | `str \| None` | `None` |  |
| `limit` | `int` | `50` |  |

Returns: `list[dict[str, Any]]`

### Method `GraphPersistence.revert_commit`

`revert_commit(ctx: Any, commit_id: str, *, agent_id: str, run_id: str | None = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `commit_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `run_id` | `str \| None` | `None` |  |

Returns: `Any`

### Method `GraphPersistence.close`

`close() -> None`

## Class `HybridRetrievalPersistence`

Backends that implement hybrid (vector + lexical) retrieval.

### Method `HybridRetrievalPersistence.hybrid_retrieve`

Fuse graph, vector and text legs over one snapshot. ``model`` restricts the vector leg to that model.

`hybrid_retrieve(ctx: Any, *, query_embedding: Sequence[float] | None = None, model: str | None = None, fts_terms: str | None = None, seeds: list[str] | None = None, as_of: datetime | None = None, weights: dict[str, float] | None = None, limit: int = 20, reranker: Any = None, rerank_top_k: int = 10) -> list[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `query_embedding` | `Sequence[float] \| None` | `None` |  |
| `model` | `str \| None` | `None` |  |
| `fts_terms` | `str \| None` | `None` |  |
| `seeds` | `list[str] \| None` | `None` |  |
| `as_of` | `datetime \| None` | `None` |  |
| `weights` | `dict[str, float] \| None` | `None` |  |
| `limit` | `int` | `20` |  |
| `reranker` | `Any` | `None` |  |
| `rerank_top_k` | `int` | `10` |  |

Returns: `list[Any]`

## Class `IncrementalPersistence`

Backends that can tell whether a source file is stale.

### Method `IncrementalPersistence.is_stale`

`is_stale(ctx: Any, source_uri: str, mtime: float, sha1: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `source_uri` | `str` |  |  |
| `mtime` | `float` |  |  |
| `sha1` | `str` |  |  |

Returns: `bool`

## Class `LLMCaller`

Mirror of PageIndexLLMAdapter.ask / ask_structured / ask_json.

### Method `LLMCaller.ask`

`ask(prompt: str, structured_output: Any = None, temperature: float = 0.0, system_prompt: str | None = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `structured_output` | `Any` | `None` |  |
| `temperature` | `float` | `0.0` |  |
| `system_prompt` | `str \| None` | `None` |  |

Returns: `Any`

### Method `LLMCaller.ask_structured`

`ask_structured(prompt: str, output_type: Any, temperature: float = 0.0, system_prompt: str | None = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `output_type` | `Any` |  |  |
| `temperature` | `float` | `0.0` |  |
| `system_prompt` | `str \| None` | `None` |  |

Returns: `Any`

### Method `LLMCaller.ask_json`

`ask_json(prompt: str, temperature: float = 0.0, system_prompt: str | None = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `temperature` | `float` | `0.0` |  |
| `system_prompt` | `str \| None` | `None` |  |

Returns: `Any`

## Class `PageIndexer`

The six PageIndexToolkit methods the extractors call.

### Method `PageIndexer.list_trees`

`list_trees() -> list[str]`

Returns: `list[str]`

### Method `PageIndexer.create_tree`

`create_tree(tree_name: str, doc_name: str | None = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `doc_name` | `str \| None` | `None` |  |

Returns: `dict[str, Any]`

### Method `PageIndexer.delete_tree`

`delete_tree(tree_name: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `PageIndexer.get_tree`

`get_tree(tree_name: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `PageIndexer.insert_markdown`

`insert_markdown(tree_name: str, markdown: str, parent_node_id: str | None = None, doc_name: str | None = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `markdown` | `str` |  |  |
| `parent_node_id` | `str \| None` | `None` |  |
| `doc_name` | `str \| None` | `None` |  |

Returns: `dict[str, Any]`

### Method `PageIndexer.insert_ebook`

`insert_ebook(tree_name: str, sections: list[Any], parent_node_id: str | None = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `sections` | `list[Any]` |  |  |
| `parent_node_id` | `str \| None` | `None` |  |

Returns: `dict[str, Any]`

## Class `ProviderNotAvailable`

A required provider was never injected; the CLI maps it to exit code 2.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `role` | `str` |  |  |
| `distribution` | `str` |  |  |
| `extra` | `str \| None` | `None` |  |

## Class `SourceCoherencePersistence`

Backends exposing their ``files`` plane for source-coherence checks.

### Method `SourceCoherencePersistence.file_hashes`

Return every ``(source_uri, sha1)`` from the ``files`` plane, sorted by ``source_uri``.

`file_hashes(ctx: Any) -> list[tuple[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |

Returns: `list[tuple[str, str]]`

## Class `TemporalGraphPersistence`

Backends that support time-travel queries.

### Method `TemporalGraphPersistence.as_of`

`as_of(ctx: Any, when: Any) -> tuple[list[Any], list[Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `when` | `Any` |  |  |

Returns: `tuple[list[Any], list[Any]]`

### Method `TemporalGraphPersistence.history`

`history(ctx: Any, concept_id: str) -> list[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `concept_id` | `str` |  |  |

Returns: `list[Any]`

### Method `TemporalGraphPersistence.diff`

`diff(ctx: Any, concept_id: str, t1: Any, t2: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `concept_id` | `str` |  |  |
| `t1` | `Any` |  |  |
| `t2` | `Any` |  |  |

Returns: `Any`

## Function `edge_key`

Return the canonical edge identity shared by every backend.

`edge_key(source_id: str, target_id: str, kind: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  | Source node id. |
| `target_id` | `str` |  | Target node id. |
| `kind` | `str` |  | Edge kind. |

Returns: `str` — The ``source|target|kind`` item key.
