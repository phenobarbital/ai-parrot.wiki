# parrot.loaders.splitters.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/loaders/splitters/base.py)

## Class `BaseTextSplitter`

Base class for all text splitters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chunk_size` | `int` | `512` |  |
| `chunk_overlap` | `int` | `50` |  |
| `keep_separator` | `bool` | `True` |  |
| `add_start_index` | `bool` | `True` |  |
| `min_chunk_size` | `int` | `0` |  |
| `**kwargs` |  | `{}` |  |

### Method `BaseTextSplitter.split_text`

Split text into chunks

`split_text(text: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `List[str]`

### Method `BaseTextSplitter.create_chunks`

Create TextChunk objects with metadata

`create_chunks(text: str, metadata: Optional[Dict[str, Any]] = None) -> List[TextChunk]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

Returns: `List[TextChunk]`

## Class `TextChunk`

Represents a chunk of text with metadata

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `start_position` | `int` |  |  |
| `end_position` | `int` |  |  |
| `token_count` | `int` |  |  |
| `metadata` | `Dict[str, Any]` |  |  |
| `chunk_id` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `start_position` | `int` |  |  |
| `end_position` | `int` |  |  |
| `token_count` | `int` |  |  |
| `metadata` | `Dict[str, Any]` |  |  |
| `chunk_id` | `Optional[str]` | `None` |  |
