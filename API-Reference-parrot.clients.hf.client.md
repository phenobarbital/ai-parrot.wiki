# parrot.clients.hf.client

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-client-hf/src/parrot/clients/hf/client.py)

TransformersClient for ai-parrot framework.
Supports micro-LLMs from HuggingFace transformers for small tasks.

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `AIMessageFactory`

Re-exported from [`parrot.models.AIMessageFactory`](API-Reference-parrot.models).

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.CompletionUsage`](API-Reference-parrot.models).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Alias `InvokeResult`

Re-exported from [`parrot.models.responses.InvokeResult`](API-Reference-parrot.models.responses).

## Alias `MessageResponse`

Re-exported from [`parrot.clients.base.MessageResponse`](API-Reference-parrot.clients.base).

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.StructuredOutputConfig`](API-Reference-parrot.models).

## Class `TransformersClient`

Client for interacting with HuggingFace transformers micro-LLMs.

This client is designed for small, local models that can run efficiently
on CPU or single GPU setups for quick tasks and lightweight inference.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Union[str, TransformersModel]` | `TransformersModel.QWEN_3B` | Model name or TransformersModel enum |
| `device` | `Optional[str]` | `None` | Device to run the model on ('cpu', 'cuda', 'auto') |
| `torch_dtype` | `Optional[torch.dtype]` | `None` | PyTorch data type for the model |
| `trust_remote_code` | `bool` | `False` | Whether to trust remote code |
| `use_fast_tokenizer` | `bool` | `True` | Whether to use fast tokenizer |
| `**kwargs` |  | `{}` | Additional arguments for AbstractClient |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `client_type` | `str` |  |
| `supports_tool_loop` | `bool` |  |
| `provider_keys` | `tuple[str, ...]` |  |
| `models` | `type[Enum]` |  |
| `client_name` | `str` |  |

### Method `TransformersClient.get_client`

Initialize the client context and load the model.

`get_client() -> Any`

Returns: `Any`

### Method `TransformersClient.close`

Clean up resources.

`close()`

### Method `TransformersClient.ask`

Send a prompt to the transformer model and return the response.

`ask(prompt: str, max_tokens: Optional[int] = None, temperature: float = 0.7, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, tools: Optional[List[Dict[str, Any]]] = None, structured_output: Optional[Union[type, StructuredOutputConfig]] = None, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The input prompt |
| `max_tokens` | `Optional[int]` | `None` | Maximum tokens to generate |
| `temperature` | `float` | `0.7` | Sampling temperature |
| `files` | `Optional[List[Union[str, Path]]]` | `None` | File attachments (not supported by transformers) |
| `system_prompt` | `Optional[str]` | `None` | System prompt |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` | Tool definitions (not supported) |
| `structured_output` | `Optional[Union[type, StructuredOutputConfig]]` | `None` | Structured output configuration |
| `**kwargs` |  | `{}` | Additional generation parameters |

Returns: `AIMessage` — AIMessage response

### Method `TransformersClient.ask_stream`

Stream the model's response.

Pseudo-streaming: calls ``self.ask()`` (which returns a full
:class:`~parrot.models.responses.AIMessage`), then yields the
response text in small chunks for compatibility with streaming
consumers, then yields the ``AIMessage`` itself as the final element.

Note: True streaming is not easily available with transformers.

`ask_stream(prompt: str, model: Optional[str] = None, max_tokens: Optional[int] = None, temperature: float = 0.7, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, tools: Optional[List[Dict[str, Any]]] = None, **kwargs) -> AsyncIterator[Union[str, AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `model` | `Optional[str]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `float` | `0.7` |  |
| `files` | `Optional[List[Union[str, Path]]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `AsyncIterator[Union[str, AIMessage]]`

### Method `TransformersClient.batch_ask`

Process multiple requests in batch.

Note: This processes requests sequentially to avoid memory issues
with multiple models loaded simultaneously.

`batch_ask(requests: List[Dict[str, Any]]) -> List[AIMessage]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requests` | `List[Dict[str, Any]]` |  |  |

Returns: `List[AIMessage]`

### Method `TransformersClient.invoke`

Lightweight stateless invocation for TransformersClient.

Local transformer models do not support native structured output,
so this falls back to schema-in-system-prompt when output_type
or structured_output is provided.

`invoke(prompt: str, *, output_type: Optional[type] = None, structured_output: Optional[StructuredOutputConfig] = None, model: Optional[str] = None, system_prompt: Optional[str] = None, max_tokens: Optional[int] = None, temperature: float = 0.0, use_tools: bool = False, tools: Optional[list] = None) -> InvokeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `output_type` | `Optional[type]` | `None` |  |
| `structured_output` | `Optional[StructuredOutputConfig]` | `None` |  |
| `model` | `Optional[str]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `float` | `0.0` |  |
| `use_tools` | `bool` | `False` |  |
| `tools` | `Optional[list]` | `None` |  |

Returns: `InvokeResult`

### Method `TransformersClient.resume`

Resume is not supported by TransformersClient.

Local transformer models do not support tool calling or handoff,
so resume is a no-op that returns the user input as a simple response.

`resume(session_id: str, user_input: str, state: Dict[str, Any]) -> MessageResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_input` | `str` |  |  |
| `state` | `Dict[str, Any]` |  |  |

Returns: `MessageResponse`

### Method `TransformersClient.get_model_info`

Get information about the loaded model.

`get_model_info() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `TransformersClient.clear_model`

Clear the model from memory.

`clear_model()`

## Alias `TransformersModel`

Re-exported from [`parrot.clients.hf.models.TransformersModel`](API-Reference-parrot.clients.hf.models).

## Alias `current_session_id`

Re-exported from [`parrot.observability.context.current_session_id`](API-Reference-parrot.observability.context).

## Alias `current_user_id`

Re-exported from [`parrot.observability.context.current_user_id`](API-Reference-parrot.observability.context).
