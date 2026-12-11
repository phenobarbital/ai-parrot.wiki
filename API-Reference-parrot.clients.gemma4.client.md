# parrot.clients.gemma4.client

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-client-gemma4/src/parrot/clients/gemma4/client.py)

Gemma4Client for ai-parrot framework.

Dedicated client for Google Gemma 4 multimodal models that use
AutoProcessor + AutoModelForMultimodalLM (processor-based architecture).

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `AIMessageFactory`

Re-exported from [`parrot.models.AIMessageFactory`](API-Reference-parrot.models).

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.CompletionUsage`](API-Reference-parrot.models).

## Class `Gemma4Client`

Client for Google Gemma 4 multimodal instruction-tuned models.

Gemma 4 models use AutoProcessor (not AutoTokenizer) and
AutoModelForMultimodalLM (not AutoModelForCausalLM). They support:
  - Text-only and multimodal (image/audio/video) input
  - Optional thinking/chain-of-thought mode via ``enable_thinking``
  - Function calling / tool use via ``tools`` parameter
  - Structured response parsing via ``processor.parse_response()``

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Union[str, Gemma4Model]` | `Gemma4Model.GEMMA_4_E2B` | Model name or Gemma4Model enum. |
| `device` | `Optional[str]` | `None` | Device to run on ('cpu', 'cuda', 'auto'). |
| `dtype` | `Optional[Any]` | `None` | PyTorch dtype for weights. Defaults to float16 on CUDA, float32 on CPU. |
| `trust_remote_code` | `bool` | `False` | Trust remote code from HuggingFace Hub. |
| `enable_thinking` | `bool` | `False` | Enable chain-of-thought thinking mode. |
| `**kwargs` |  | `{}` | Additional arguments for AbstractClient. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `client_type` | `str` |  |
| `provider_keys` | `tuple[str, ...]` |  |
| `models` | `type[Enum]` |  |
| `client_name` | `str` |  |
| `device` | `Optional[str]` |  |
| `dtype` | `Optional[Any]` |  |

### Method `Gemma4Client.get_client`

Initialize the client context and load the model.

`get_client() -> Any`

Returns: `Any`

### Method `Gemma4Client.close`

Clean up resources.

`close()`

### Method `Gemma4Client.ask`

Send a prompt and return the response.

When tools are provided (or registered via ``use_tools``), the
method enters a tool-calling loop:

1. The model generates a response that may include ``tool_calls``.
2. Each tool call is executed via ``_execute_tool()``.
3. Tool results are appended and the model is re-prompted.
4. The loop repeats until the model returns plain content or
   ``MAX_TOOL_ROUNDS`` is reached.

`ask(prompt: str, max_tokens: Optional[int] = None, temperature: float = 1.0, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, tools: Optional[List[Dict[str, Any]]] = None, structured_output: Optional[Union[type, StructuredOutputConfig]] = None, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The user prompt. |
| `max_tokens` | `Optional[int]` | `None` | Maximum tokens to generate. |
| `temperature` | `float` | `1.0` | Sampling temperature. |
| `files` | `Optional[List[Union[str, Path]]]` | `None` | File attachments (images, audio, video). |
| `system_prompt` | `Optional[str]` | `None` | System prompt. |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` | Ad-hoc tool definitions (Gemma 4 or ai-parrot format). |
| `structured_output` | `Optional[Union[type, StructuredOutputConfig]]` | `None` | Structured output configuration. |
| `**kwargs` |  | `{}` | Extra generation parameters. |

Returns: `AIMessage` — AIMessage with the model response.

### Method `Gemma4Client.ask_stream`

Pseudo-streaming: generates fully then yields chunks then final AIMessage.

Calls ``self.ask()`` which returns a full :class:`~parrot.models.responses.AIMessage`.
Yields the response text in small chunks for compatibility with streaming consumers,
then yields the ``AIMessage`` itself as the final element.

`ask_stream(prompt: str, model: Optional[str] = None, max_tokens: Optional[int] = None, temperature: float = 1.0, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, tools: Optional[List[Dict[str, Any]]] = None, **kwargs) -> AsyncIterator[Union[str, AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `model` | `Optional[str]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `float` | `1.0` |  |
| `files` | `Optional[List[Union[str, Path]]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `AsyncIterator[Union[str, AIMessage]]`

### Method `Gemma4Client.invoke`

Lightweight stateless invocation.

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

### Method `Gemma4Client.resume`

Resume a suspended tool-calling conversation.

Injects the user's input as a tool result and re-runs generation.

`resume(session_id: str, user_input: str, state: Dict[str, Any]) -> MessageResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_input` | `str` |  |  |
| `state` | `Dict[str, Any]` |  |  |

Returns: `MessageResponse`

### Method `Gemma4Client.get_model_info`

Get information about the loaded model.

`get_model_info() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `Gemma4Client.clear_model`

Clear model and processor from memory.

`clear_model()`

## Alias `Gemma4Model`

Re-exported from [`parrot.clients.gemma4.models.Gemma4Model`](API-Reference-parrot.clients.gemma4.models).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Alias `HitlAuditUnavailable`

Re-exported from [`parrot.human.journal.HitlAuditUnavailable`](API-Reference-parrot.human.journal).

## Alias `InvokeResult`

Re-exported from [`parrot.models.responses.InvokeResult`](API-Reference-parrot.models.responses).

## Attribute `MAX_TOOL_ROUNDS`

## Alias `MessageResponse`

Re-exported from [`parrot.clients.base.MessageResponse`](API-Reference-parrot.clients.base).

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.StructuredOutputConfig`](API-Reference-parrot.models).

## Alias `ToolCall`

Re-exported from [`parrot.models.basic.ToolCall`](API-Reference-parrot.models.basic).

## Alias `ToolFormat`

Re-exported from [`parrot.tools.manager.ToolFormat`](API-Reference-parrot.tools.manager).

## Alias `current_session_id`

Re-exported from [`parrot.observability.context.current_session_id`](API-Reference-parrot.observability.context).

## Alias `current_user_id`

Re-exported from [`parrot.observability.context.current_user_id`](API-Reference-parrot.observability.context).
