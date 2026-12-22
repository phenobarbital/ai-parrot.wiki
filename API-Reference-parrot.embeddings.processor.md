# parrot.embeddings.processor

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/embeddings/processor.py)

## Class `LateChunkingProcessor`

Processor for handling late chunking of documents using embeddings.
This class processes documents by generating embeddings for the entire document first,
then splitting it into semantic chunks while preserving boundaries.
It uses the SentenceTransformerModel to generate embeddings and chunk metadata.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embedding_generator` | `SentenceTransformerModel` |  |  |
| `chunk_size` | `int` | `8192` |  |

### Method `LateChunkingProcessor.process_document_late_chunking`

Process document with late chunking strategy

`process_document_late_chunking(document_text: str, document_id: str) -> Tuple[List[np.ndarray], List[Dict[str, Any]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `document_text` | `str` |  |  |
| `document_id` | `str` |  |  |

Returns: `Tuple[List[np.ndarray], List[Dict[str, Any]]]`

## Alias `SentenceTransformerModel`

Re-exported from [`parrot.embeddings.huggingface.SentenceTransformerModel`](API-Reference-parrot.embeddings.huggingface).
