# parrot.clients.grok.client

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-client-grok/src/parrot/clients/grok/client.py)

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.CompletionUsage`](API-Reference-parrot.models).

## Class `GrokClient`

Client for interacting with xAI's Grok models.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `api_key` | `Optional[str]` | `None` | xAI API key (defaults to XAI_API_KEY env var) |
| `timeout` | `int` | `3600` | Request timeout in seconds |
| `**kwargs` |  | `{}` | Additional arguments for AbstractClient |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `client_type` | `str` |  |
| `client_name` | `str` |  |
| `provider_keys` | `tuple[str, ...]` |  |
| `models` | `type[Enum]` |  |

### Method `GrokClient.get_client`

Construct and return a fresh xAI AsyncClient for the current loop.

`get_client() -> 'AsyncClient'`

Returns: `'AsyncClient'`

### Method `GrokClient.close`

Close all per-loop SDK clients.

`close() -> None`

### Method `GrokClient.ask`

Send a prompt to Grok and return the response.

`ask(prompt: str, model: str = None, max_tokens: Optional[int] = None, temperature: float = 0.7, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, structured_output: Union[type, StructuredOutputConfig, None] = None, tools: Optional[List[Dict[str, Any]]] = None, use_tools: Optional[bool] = None) -> MessageResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `model` | `str` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `float` | `0.7` |  |
| `files` | `Optional[List[Union[str, Path]]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `structured_output` | `Union[type, StructuredOutputConfig, None]` | `None` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `use_tools` | `Optional[bool]` | `None` |  |

Returns: `MessageResponse`

### Method `GrokClient.ask_stream`

Stream response from Grok.

Yields successive string chunks followed by a final
:class:`~parrot.models.responses.AIMessage` with metadata.

`ask_stream(prompt: str, model: str = None, max_tokens: Optional[int] = None, temperature: float = 0.7, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, structured_output: Union[type, StructuredOutputConfig, None] = None, tools: Optional[List[Dict[str, Any]]] = None, deep_research: bool = False, agent_config: Optional[Dict[str, Any]] = None, lazy_loading: bool = False) -> AsyncIterator[Union[str, AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `model` | `str` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `float` | `0.7` |  |
| `files` | `Optional[List[Union[str, Path]]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `structured_output` | `Union[type, StructuredOutputConfig, None]` | `None` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `deep_research` | `bool` | `False` |  |
| `agent_config` | `Optional[Dict[str, Any]]` | `None` |  |
| `lazy_loading` | `bool` | `False` |  |

Returns: `AsyncIterator[Union[str, AIMessage]]`

### Method `GrokClient.resume`

Resume a suspended Grok execution after a HandoffTool / HITL pause.

Replays the suspended message history into a fresh xAI ``chat`` object,
injects ``user_input`` as the resumption signal (as a ``tool_result``
when a ``tool_call_id`` is present in ``state``, otherwise as a normal
``user`` turn) and continues the tool-call loop until a final response
is produced.

`resume(session_id: str, user_input: str, state: Dict[str, Any]) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_input` | `str` |  |  |
| `state` | `Dict[str, Any]` |  |  |

Returns: `AIMessage`

### Method `GrokClient.batch_ask`

Batch processing not yet implemented for Grok.

`batch_ask(requests: List[Any]) -> List[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requests` | `List[Any]` |  |  |

Returns: `List[Any]`

### Method `GrokClient.invoke`

Lightweight stateless invocation for GrokClient.

Uses the xai_sdk stateful chat API with ``response_format`` for
structured output. A single ``chat.sample()`` or ``chat.parse()``
call is made — no retry, no history, no prompt builder.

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

## Alias `GrokModel`

Re-exported from [`parrot.clients.grok.models.GrokModel`](API-Reference-parrot.clients.grok.models).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Alias `InvokeError`

Re-exported from [`parrot.exceptions.InvokeError`](API-Reference-parrot.exceptions).

## Alias `InvokeResult`

Re-exported from [`parrot.models.responses.InvokeResult`](API-Reference-parrot.models.responses).

## Alias `MessageResponse`

Re-exported from [`parrot.models.MessageResponse`](API-Reference-parrot.models).

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.StructuredOutputConfig`](API-Reference-parrot.models).

## Alias `ToolCall`

Re-exported from [`parrot.models.ToolCall`](API-Reference-parrot.models).

## Alias `ToolFormat`

Re-exported from [`parrot.tools.manager.ToolFormat`](API-Reference-parrot.tools.manager).

## Alias `current_session_id`

Re-exported from [`parrot.observability.context.current_session_id`](API-Reference-parrot.observability.context).

## Alias `current_user_id`

Re-exported from [`parrot.observability.context.current_user_id`](API-Reference-parrot.observability.context).
