# parrot.stores.cache

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/stores/cache.py)

## Alias `REDIS_HISTORY_URL`

Re-exported from [`parrot.conf.REDIS_HISTORY_URL`](API-Reference-parrot.conf).

## Class `SemanticVectorCache`

A class to handle caching of semantic vectors using Redis.
It allows storing and retrieving semantically similar query results
based on cosine similarity of embeddings.
It uses Redis for storage and retrieval, with a configurable similarity threshold.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_url` | `str` | `None` |  |
| `similarity_threshold` | `float` | `0.95` |  |

### Method `SemanticVectorCache.get_similar_cached_results`

Search for semantically similar cached queries

`get_similar_cached_results(query_embedding: np.ndarray, top_k: int = 10) -> Optional[List[Dict]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query_embedding` | `np.ndarray` |  |  |
| `top_k` | `int` | `10` |  |

Returns: `Optional[List[Dict]]`

### Method `SemanticVectorCache.cache_search_results`

Cache search results with semantic indexing

`cache_search_results(query_embedding: np.ndarray, results: List[Dict], ttl: int = 1800)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query_embedding` | `np.ndarray` |  |  |
| `results` | `List[Dict]` |  |  |
| `ttl` | `int` | `1800` |  |
