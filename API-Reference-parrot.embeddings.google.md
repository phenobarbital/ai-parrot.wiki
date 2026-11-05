# parrot.embeddings.google

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-embeddings/src/parrot/embeddings/google.py)

## Alias `EmbeddingModel`

Re-exported from [`parrot.embeddings.base.EmbeddingModel`](API-Reference-parrot.embeddings.base).

## Class `GoogleEmbeddingModel`

A wrapper class for Google Embedding models using the Gemini API.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model_name` | `str` | `None` |  |
| `output_dimensionality` | `int` | `None` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `model_name` | `str` |  |

### Method `GoogleEmbeddingModel.encode`

`encode(texts: List[str], **kwargs) -> List[List[float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `texts` | `List[str]` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `List[List[float]]`

### Method `GoogleEmbeddingModel.embed_query`

`embed_query(text: str, as_nparray: bool = False) -> Union[List[float], List[np.ndarray]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `as_nparray` | `bool` | `False` |  |

Returns: `Union[List[float], List[np.ndarray]]`

### Method `GoogleEmbeddingModel.embed_documents`

`embed_documents(texts: List[str], batch_size: Optional[int] = None) -> List[List[float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `texts` | `List[str]` |  |  |
| `batch_size` | `Optional[int]` | `None` |  |

Returns: `List[List[float]]`
