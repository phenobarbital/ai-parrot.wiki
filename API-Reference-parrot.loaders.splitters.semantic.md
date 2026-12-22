# parrot.loaders.splitters.semantic

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/loaders/splitters/semantic.py)

Rust-backed semantic text splitter (thin wrapper over TextSplitter from semantic_text_splitter).

## Alias `BaseTextSplitter`

Re-exported from [`parrot.loaders.splitters.base.BaseTextSplitter`](API-Reference-parrot.loaders.splitters.base).

## Class `SemanticTextSplitter`

Sentence/paragraph-aware splitter backed by the Rust crate. Never
produces mid-word cuts. Pass ``tokenizer=`` for token-based capacity.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chunk_size` | `int` | `512` |  |
| `chunk_overlap` | `int` | `50` |  |
| `min_chunk_size` | `int` | `30` |  |
| `model_name` | `str` | `'gpt-4'` |  |
| `encoding_name` | `Optional[str]` | `None` |  |
| `sentence_endings` | `Optional[str]` | `None` |  |
| `preserve_code_blocks` | `bool` | `True` |  |
| `preserve_tables` | `bool` | `True` |  |
| `tokenizer` | `Optional[Union[str, Any]]` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `SemanticTextSplitter.split_text`

Return chunk strings; never produces mid-word cuts.

`split_text(text: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `List[str]`

### Method `SemanticTextSplitter.create_chunks`

Return TextChunk objects with char offsets and metadata.

`create_chunks(text: str, metadata: Optional[Dict[str, Any]] = None) -> List[TextChunk]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

Returns: `List[TextChunk]`

## Alias `TextChunk`

Re-exported from [`parrot.loaders.splitters.base.TextChunk`](API-Reference-parrot.loaders.splitters.base).

## Attribute `logger`
