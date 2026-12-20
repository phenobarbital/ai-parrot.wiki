# parrot.loaders.splitters.token

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/loaders/splitters/token.py)

## Alias `BaseTextSplitter`

Re-exported from [`parrot.loaders.splitters.base.BaseTextSplitter`](API-Reference-parrot.loaders.splitters.base).

## Class `TokenTextSplitter`

Text splitter that splits based on token count using various tokenizers.

Supports:
- OpenAI tiktoken tokenizers (gpt-3.5-turbo, gpt-4, etc.)
- Hugging Face transformers tokenizers
- Custom tokenization functions

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chunk_size` | `int` | `512` | Maximum number of tokens per chunk |
| `chunk_overlap` | `int` | `50` | Number of tokens to overlap between chunks |
| `model_name` | `str` | `'gpt-3.5-turbo'` | Name of the model for tiktoken (e.g., 'gpt-3.5-turbo', 'gpt-4') |
| `encoding_name` | `Optional[str]` | `None` | Specific encoding name for tiktoken (e.g., 'cl100k_base') |
| `tokenizer` | `Optional[Any]` | `None` | Custom tokenizer object (Hugging Face or other) |
| `tokenizer_function` | `Optional[Callable[[str], List[str]]]` | `None` | Custom function that takes text and returns tokens |
| `allowed_special` | `Union[str, set]` | `'all'` | Special tokens allowed during encoding |
| `disallowed_special` | `Union[str, set, List]` | `()` | Special tokens that raise errors during encoding |
| `**kwargs` |  | `{}` |  |

### Method `TokenTextSplitter.split_text`

Split text based on token count

`split_text(text: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `List[str]`
