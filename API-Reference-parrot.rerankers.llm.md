# parrot.rerankers.llm

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-embeddings/src/parrot/rerankers/llm.py)

LLM-based debug reranker implementation.

This module provides ``LLMReranker``, a debug/fallback reranker that uses any
``AbstractClient`` to score ``(query, document)`` pairs via a structured-output
prompt.

**NOT intended for production hot-path use.**  It exists so engineers can
sanity-check ``LocalCrossEncoderReranker`` rankings against a strong reference
LLM (e.g. GPT-4, Claude) without external reranking services.

Throughput characteristics:

- Scores each document independently using the LLM's ``invoke()`` method.
- Uses ``asyncio.gather()`` to score documents concurrently.
- No batching, no caching — this is a debug tool only.

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Alias `AbstractReranker`

Re-exported from [`parrot.rerankers.abstract.AbstractReranker`](API-Reference-parrot.rerankers.abstract).

## Class `LLMReranker`

Debug reranker that uses an LLM to score query-passage pairs.

This reranker calls the LLM once per document to obtain a relevance score
in the range ``[0.0, 1.0]``.  Documents are scored concurrently via
``asyncio.gather()``.  Results are sorted in descending order by score.

On any failure (LLM error, parse error), the reranker logs a WARNING and
returns the original ordering with ``rerank_score=float('nan')``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `Optional[AbstractClient]` |  | Any concrete ``AbstractClient`` subclass (OpenAI, Anthropic, etc.). |
| `model_name` | `str` | `'llm-reranker'` | Optional display name for ``rerank_model`` in the output. Defaults to ``"llm-reranker"``. |
| `**kwargs` |  | `{}` | Reserved for future extension. |

### Method `LLMReranker.rerank`

Score ``(query, document)`` pairs via LLM and return sorted results.

Each document is scored independently with a single LLM call.  All
calls are issued concurrently via ``asyncio.gather()``.

`rerank(query: str, documents: list[SearchResult], top_n: Optional[int] = None) -> list[RerankedDocument]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | User query text. |
| `documents` | `list[SearchResult]` |  | Candidate documents from upstream retrieval. |
| `top_n` | `Optional[int]` | `None` | If set, return only the top N results.  ``None`` returns all. |

Returns: `list[RerankedDocument]` — ``RerankedDocument`` list sorted by descending ``rerank_score``. On failure, returns the original ordering with ``rerank_score=NaN``.

## Alias `RerankedDocument`

Re-exported from [`parrot.rerankers.models.RerankedDocument`](API-Reference-parrot.rerankers.models).

## Alias `SearchResult`

Re-exported from [`parrot.models.stores.SearchResult`](API-Reference-parrot.models.stores).
