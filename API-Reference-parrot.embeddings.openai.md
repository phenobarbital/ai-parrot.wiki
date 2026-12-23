# parrot.embeddings.openai

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-embeddings/src/parrot/embeddings/openai.py)

## Alias `EmbeddingModel`

Re-exported from [`parrot.embeddings.base.EmbeddingModel`](API-Reference-parrot.embeddings.base).

## Class `OpenAIEmbeddingModel`

A wrapper class for OpenAI Embedding models.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model_name` | `str` | `None` |  |
| `dimensions` | `int` | `None` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `model_name` | `str` |  |

### Method `OpenAIEmbeddingModel.encode`

Generate embeddings for a list of texts using AsyncOpenAI.

This mirrors the official OpenAI embeddings guide, allowing callers to
override the model or dimensions per request while keeping asynchronous
semantics.

`encode(texts: List[str], **kwargs) -> List[List[float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `texts` | `List[str]` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `List[List[float]]`

### Method `OpenAIEmbeddingModel.embed_query`

Generates an embedding for a single query string asynchronously.

`embed_query(text: str, as_nparray: bool = False) -> Union[List[float], List[np.ndarray]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `as_nparray` | `bool` | `False` |  |

Returns: `Union[List[float], List[np.ndarray]]`

### Method `OpenAIEmbeddingModel.embed_documents`

Generates embeddings for a list of documents asynchronously.

`embed_documents(texts: List[str], batch_size: Optional[int] = None) -> List[List[float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `texts` | `List[str]` |  |  |
| `batch_size` | `Optional[int]` | `None` |  |

Returns: `List[List[float]]`
