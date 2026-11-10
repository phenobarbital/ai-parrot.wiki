# parrot.loaders.splitters.md

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/loaders/splitters/md.py)

Rust-backed Markdown splitter (thin wrapper over semantic_text_splitter.MarkdownSplitter).

Respects fenced code blocks, headers, lists, and blockquotes natively.

## Alias `BaseTextSplitter`

Re-exported from [`parrot.loaders.splitters.base.BaseTextSplitter`](API-Reference-parrot.loaders.splitters.base).

## Class `MarkdownTextSplitter`

Markdown-aware splitter backed by the Rust crate. Never cuts inside
fenced code blocks, headers, or list items. Pass ``tokenizer=`` for
token-based capacity.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chunk_size` | `int` | `512` |  |
| `chunk_overlap` | `int` | `50` |  |
| `strip_headers` | `bool` | `False` |  |
| `return_each_line` | `bool` | `False` |  |
| `min_chunk_size` | `int` | `0` |  |
| `tokenizer` | `Optional[Union[str, Any]]` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `MarkdownTextSplitter.split_text`

Return chunk strings; never breaks inside fenced code blocks.

`split_text(text: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `List[str]`

### Method `MarkdownTextSplitter.create_chunks`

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
