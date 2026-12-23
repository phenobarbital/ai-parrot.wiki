# parrot.bots.flows.core.storage.mixin

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/flows/core/storage/mixin.py)

Flow Primitives — VectorStoreMixin.

Copied from ``parrot.bots.flow.storage.mixin`` into the shared core
storage location.  Relative imports updated for the new package depth.

Updated (TASK-976): ``AgentResult`` → ``NodeResult`` from ``flows.core.result``.

## Alias `NodeResult`

Re-exported from [`parrot.bots.flows.core.result.NodeResult`](API-Reference-parrot.bots.flows.core.result).

## Class `VectorStoreMixin`

Mixin to add FAISS vector store capabilities to ExecutionMemory.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `embedding_model` | `Optional[VectorStoreProtocol]` | `None` |  |
| `dimension` | `int` | `384` |  |
| `index_type` | `str` | `'Flat'` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `embedding_model` |  | Return the raw (sync) embedding model for FAISS operations.  If the stored model is an ``EmbeddingModel`` wrapper (async encode), extract the underlying library model via its ``.model`` property. |

### Method `VectorStoreMixin.search_similar`

Search for semantically similar result chunks.

Note: This is a synchronous method — the underlying ``encode`` call is
CPU-bound.  Callers running inside an async context should use
``asyncio.to_thread(memory.search_similar, query, top_k)`` to avoid
blocking the event loop.

`search_similar(query: str, top_k: int = 5) -> List[Tuple[str, NodeResult, float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `top_k` | `int` | `5` |  |

Returns: `List[Tuple[str, NodeResult, float]]`

## Alias `VectorStoreProtocol`

Re-exported from [`parrot.models.crew.VectorStoreProtocol`](API-Reference-parrot.models.crew).

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).
