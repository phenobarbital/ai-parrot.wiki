# parrot.knowledge.pageindex.llm_adapter

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/pageindex/llm_adapter.py)

LLM adapter for PageIndex — wraps any AbstractClient for LLM-agnostic calls.

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Class `PageIndexLLMAdapter`

Wraps any AbstractClient for PageIndex-compatible LLM calls.

Provides structured output support via Pydantic models and
fallback JSON extraction for providers without native support.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `AbstractClient` |  |  |
| `model` | `Optional[str]` | `'gemini-3.1-flash-lite-preview'` |  |
| `max_retries` | `int` | `3` |  |
| `retry_delay` | `float` | `1.0` |  |

### Method `PageIndexLLMAdapter.ask`

Send a prompt and return raw text response.

If structured_output is given, the response will be parsed via
the provider's native structured output. Falls back to raw text
with manual JSON extraction on failure.

`ask(prompt: str, structured_output: Union[type, StructuredOutputConfig, None] = None, temperature: float = 0.0, system_prompt: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `structured_output` | `Union[type, StructuredOutputConfig, None]` | `None` |  |
| `temperature` | `float` | `0.0` |  |
| `system_prompt` | `Optional[str]` | `None` |  |

Returns: `str`

### Method `PageIndexLLMAdapter.ask_structured`

Send a prompt and return a parsed Pydantic model instance.

Tries native structured output first, falls back to manual
JSON extraction and model validation.

`ask_structured(prompt: str, output_type: type, temperature: float = 0.0, system_prompt: Optional[str] = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `output_type` | `type` |  |  |
| `temperature` | `float` | `0.0` |  |
| `system_prompt` | `Optional[str]` | `None` |  |

Returns: `Any`

### Method `PageIndexLLMAdapter.ask_with_finish_info`

LLM call that returns (text, finish_reason).

finish_reason is 'finished' or 'max_output_reached'.

`ask_with_finish_info(prompt: str, temperature: float = 0.0, chat_history: Optional[list[dict[str, str]]] = None, system_prompt: Optional[str] = None) -> tuple[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `temperature` | `float` | `0.0` |  |
| `chat_history` | `Optional[list[dict[str, str]]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |

Returns: `tuple[str, str]`

### Method `PageIndexLLMAdapter.ask_json`

Send a prompt and return parsed JSON (dict or list).

`ask_json(prompt: str, temperature: float = 0.0, system_prompt: Optional[str] = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `temperature` | `float` | `0.0` |  |
| `system_prompt` | `Optional[str]` | `None` |  |

Returns: `Any`

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.outputs.StructuredOutputConfig`](API-Reference-parrot.models.outputs).

## Function `extract_json`

Extract JSON from LLM text that may contain ```json fences.

`extract_json(content: str) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  |  |

Returns: `Any`

## Attribute `logger`
