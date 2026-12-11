# parrot.clients.groq.client

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-client-groq/src/parrot/clients/groq/client.py)

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `AIMessageFactory`

Re-exported from [`parrot.models.AIMessageFactory`](API-Reference-parrot.models).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.CompletionUsage`](API-Reference-parrot.models).

## Class `GroqClient`

Client for interacting with Groq's API.

FEAT-438 (TASK-2303): rebased onto ``OpenAIBaseClient`` — the
OpenAI-compatible wire protocol with none of OpenAI-the-provider's
defaults — while keeping Groq's native ``groq.AsyncGroq`` SDK behind
``get_client()`` (the ``AsyncOpenAI`` swap was explicitly rejected at
spec time; ``AsyncGroq`` mirrors the OpenAI SDK's
``chat.completions.create`` surface closely enough that the shared
``_chat_completion`` funnel seam drives it directly — this class
overrides it only to force ``.create()`` unconditionally, since
``AsyncGroq`` offers no ``.parse()`` guarantee).

``tool_format`` MUST be declared explicitly as ``ToolFormat.GROQ``
here: ``OpenAIBaseClient`` declares ``ToolFormat.OPENAI``, and an
explicit ``tool_format`` attribute wins over the ``client_type`` map
in ``AbstractClient._resolve_tool_format()`` (base.py:1392) — without
this override, Groq would silently inherit OPENAI's tool format and
start sending ``"strict": true``, which Groq rejects.

Note: Groq has a limitation where structured output (JSON mode) cannot be
combined with tool calling in the same request. When both are requested,
this client handles tools first, then makes a separate request for
structured output formatting.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `api_key` | `str` | `None` |  |
| `base_url` | `str` | `'https://api.groq.com/openai/v1'` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `client_type` | `str` |  |
| `client_name` | `str` |  |
| `provider_keys` | `tuple[str, ...]` |  |
| `models` | `type[Enum]` |  |
| `tool_format` | `ToolFormat` |  |
| `model` | `Optional[str]` |  |

### Method `GroqClient.get_client`

Initialize the Groq client.

NOTE (spec §7 known quirk, preserved verbatim): ``self.base_url``
is stored but deliberately NOT passed to ``AsyncGroq`` — the
official SDK resolves its own endpoint. Do not "fix" this.

`get_client() -> 'AsyncGroq'`

Returns: `'AsyncGroq'`

### Method `GroqClient.ask`

Ask Groq a question with optional conversation memory.

``model=None`` resolves explicit > the configured ``self.model`` >
``_default_model`` (``openai/gpt-oss-120b``); ``model=None`` is never sent.

`ask(prompt: str, model: Optional[Union[GroqModel, str]] = None, max_tokens: Optional[int] = None, temperature: float = 0.1, top_p: float = 0.9, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, structured_output: Union[type, StructuredOutputConfig, None] = None, tools: Optional[List[dict]] = None, use_tools: Optional[bool] = None, use_code_interpreter: Optional[bool] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `model` | `Optional[Union[GroqModel, str]]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `float` | `0.1` |  |
| `top_p` | `float` | `0.9` |  |
| `files` | `Optional[List[Union[str, Path]]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `structured_output` | `Union[type, StructuredOutputConfig, None]` | `None` |  |
| `tools` | `Optional[List[dict]]` | `None` |  |
| `use_tools` | `Optional[bool]` | `None` |  |
| `use_code_interpreter` | `Optional[bool]` | `None` |  |

Returns: `AIMessage`

### Method `GroqClient.ask_stream`

Stream Groq's response, running the tool loop between rounds.

Yields text chunks as they arrive (across all rounds), then one final
:class:`~parrot.models.responses.AIMessage` whose ``output`` is the full
streamed text and whose ``tool_calls`` lists every executed
:class:`~parrot.models.ToolCall` (FEAT-896).

Each round streams one completion. Streamed ``delta.tool_calls``
fragments are merged by index; when the round ends with tool calls they
are executed through ``_execute_tool`` and their results are fed back in
the next round. At most 10 rounds run: the last one is sent with
``tool_choice="none"`` and no ``tools`` so the model must answer in text.

`ask_stream(prompt: str, model: Optional[Union[GroqModel, str]] = None, max_tokens: Optional[int] = None, temperature: float = 0.1, top_p: float = 0.9, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, tools: Optional[List[dict]] = None, use_tools: Optional[bool] = None, deep_research: bool = False, agent_config: Optional[dict] = None, lazy_loading: bool = False, **kwargs: Any) -> AsyncIterator[Union[str, AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The user prompt. |
| `model` | `Optional[Union[GroqModel, str]]` | `None` | Explicit model; ``None`` resolves explicit > the configured ``self.model`` > ``_default_model``. |
| `max_tokens` | `Optional[int]` | `None` | Completion budget; ``None`` uses ``_resolve_max_tokens()``. |
| `temperature` | `float` | `0.1` | Sampling temperature. |
| `top_p` | `float` | `0.9` | Top-p sampling. |
| `files` | `Optional[List[Union[str, Path]]]` | `None` | Optional files attached to the user message. |
| `system_prompt` | `Optional[str]` | `None` | Optional system prompt. |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` | Already-rendered conversation history (FEAT-524). |
| `tools` | `Optional[List[dict]]` | `None` | Inline tools to register before the call; passing any implies ``use_tools`` when it is ``None``. |
| `use_tools` | `Optional[bool]` | `None` | Offer the registered tools. ``None`` resolves to ``self.enable_tools or bool(tools)``. |
| `deep_research` | `bool` | `False` | Accepted for interface parity; unused by Groq. |
| `agent_config` | `Optional[dict]` | `None` | Accepted for interface parity; unused by Groq. |
| `lazy_loading` | `bool` | `False` | Accepted for interface parity; unused by Groq. |
| `**kwargs` | `Any` | `{}` | Extra keywords callers such as ``BaseBot.ask_stream`` send (``structured_output``, ``tool_type``, ...). Accepted and ignored; a truthy ``structured_output`` logs a warning because Groq does not support structured output while streaming. |

Returns: `AsyncIterator[Union[str, AIMessage]]`

Raises:

- `HumanInteractionInterrupt` — Raised by a tool, annotated with
``session_id``, ``messages``, ``tool_call_id`` and ``agent_name``.
- `Exception` — Any ``_chat_completion`` failure, after
``_emit_failed_call_safe``.

### Method `GroqClient.resume`

Resume a suspended model execution after HandoffTool pause.

``tools`` re-supplies the per-call tools of the suspended ``ask()``; they are not kept across the pause.

`resume(session_id: str, user_input: str, state: dict, tools: list | None = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | The session ID. |
| `user_input` | `str` |  | The user's input to inject as tool result. |
| `state` | `dict` |  | The suspended state containing messages and tool_call_id. |
| `tools` | `list \| None` | `None` |  |

Returns: `AIMessage` — The response from the LLM.

### Method `GroqClient.summarize_text`

Summarize the given text using Groq API.

`summarize_text(text: str, model: Optional[Union[GroqModel, str]] = None, max_tokens: Optional[int] = None, temperature: float = 0.1, system_prompt: Optional[str] = None, top_p: float = 0.9, user_id: Optional[str] = None, session_id: Optional[str] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The text to be summarized. |
| `model` | `Optional[Union[GroqModel, str]]` | `None` | The Groq model to use. ``None`` resolves explicit > the configured ``self.model`` > ``_default_model``. |
| `max_tokens` | `Optional[int]` | `None` | Maximum tokens for the response. ``None`` (the default) resolves via ``_resolve_max_tokens()`` — the per-instance ``max_tokens``, then ``_default_max_tokens`` (4095 for Groq). |
| `temperature` | `float` | `0.1` | Sampling temperature. |
| `system_prompt` | `Optional[str]` | `None` |  |
| `top_p` | `float` | `0.9` | Top-p sampling. |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |

Returns: `AIMessage` — The summarized text.

### Method `GroqClient.analyze_sentiment`

Analyze the sentiment of a given text.

`analyze_sentiment(text: str, model: Union[GroqModel, str] = GroqModel.OPENAI_GPT_OSS_120B, temperature: Optional[float] = 0.1, max_tokens: Optional[int] = None, top_p: float = 0.9, user_id: Optional[str] = None, session_id: Optional[str] = None, use_structured: bool = False) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The text content to analyze. |
| `model` | `Union[GroqModel, str]` | `GroqModel.OPENAI_GPT_OSS_120B` | The model to use. |
| `temperature` | `Optional[float]` | `0.1` | Sampling temperature for response generation. |
| `max_tokens` | `Optional[int]` | `None` |  |
| `top_p` | `float` | `0.9` |  |
| `user_id` | `Optional[str]` | `None` | Optional user identifier for tracking. |
| `session_id` | `Optional[str]` | `None` | Optional session identifier for tracking. |
| `use_structured` | `bool` | `False` |  |

Returns: `AIMessage`

### Method `GroqClient.analyze_product_review`

Analyze a product review and extract structured information.

`analyze_product_review(review_text: str, product_id: str, product_name: str, model: Union[GroqModel, str] = GroqModel.OPENAI_GPT_OSS_120B, temperature: Optional[float] = 0.1, max_tokens: Optional[int] = None, top_p: float = 0.9, user_id: Optional[str] = None, session_id: Optional[str] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `review_text` | `str` |  | The product review text to analyze. |
| `product_id` | `str` |  | Unique identifier for the product. |
| `product_name` | `str` |  | Name of the product being reviewed. |
| `model` | `Union[GroqModel, str]` | `GroqModel.OPENAI_GPT_OSS_120B` | The model to use. |
| `temperature` | `Optional[float]` | `0.1` | Sampling temperature for response generation. |
| `max_tokens` | `Optional[int]` | `None` | Maximum tokens in response. ``None`` (the default) resolves via ``_resolve_max_tokens()`` — the per-instance ``max_tokens``, then ``_default_max_tokens`` (4095 for Groq). |
| `top_p` | `float` | `0.9` | Top-p sampling parameter. |
| `user_id` | `Optional[str]` | `None` | Optional user identifier for tracking. |
| `session_id` | `Optional[str]` | `None` | Optional session identifier for tracking. |

Returns: `AIMessage`

### Method `GroqClient.invoke`

Lightweight stateless invocation for GroqClient.

Uses JSON mode with ``_fix_schema_for_groq()`` normalization for
structured output.  Groq cannot combine JSON mode with tool calling,
so a two-call strategy is used when both are requested:

1. First call: tools enabled, no JSON mode — gets tool results.
2. Second call: raw result as input, JSON mode + schema — parses into schema.

`invoke(prompt: str, *, output_type: Optional[type] = None, structured_output: Optional[StructuredOutputConfig] = None, model: Optional[str] = None, system_prompt: Optional[str] = None, max_tokens: Optional[int] = None, temperature: float = 0.0, use_tools: bool = False, tools: Optional[list] = None) -> InvokeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | User prompt. |
| `output_type` | `Optional[type]` | `None` | Pydantic model or dataclass to parse the response into. |
| `structured_output` | `Optional[StructuredOutputConfig]` | `None` | Full :class:`StructuredOutputConfig`; takes precedence over ``output_type``. |
| `model` | `Optional[str]` | `None` | Model override. Falls back to an explicitly selected ``self.model``, then ``_lightweight_model`` (``kimi-k2-instruct``). |
| `system_prompt` | `Optional[str]` | `None` | System prompt override. |
| `max_tokens` | `Optional[int]` | `None` | Maximum completion tokens. |
| `temperature` | `float` | `0.0` | Sampling temperature. |
| `use_tools` | `bool` | `False` | Whether to inject registered tools. |
| `tools` | `Optional[list]` | `None` | Additional tool definitions. |

Returns: `InvokeResult` — class:`InvokeResult` with parsed output.

Raises:

- `` — class:`InvokeError`: On provider errors.

## Alias `GroqModel`

Re-exported from [`parrot.clients.groq.models.GroqModel`](API-Reference-parrot.clients.groq.models).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Alias `InvokeError`

Re-exported from [`parrot.exceptions.InvokeError`](API-Reference-parrot.exceptions).

## Alias `InvokeResult`

Re-exported from [`parrot.models.responses.InvokeResult`](API-Reference-parrot.models.responses).

## Alias `OpenAIBaseClient`

Re-exported from [`parrot.clients.openai_base.OpenAIBaseClient`](API-Reference-parrot.clients.openai_base).

## Alias `OutputFormat`

Re-exported from [`parrot.models.OutputFormat`](API-Reference-parrot.models).

## Alias `ProductReview`

Re-exported from [`parrot.models.outputs.ProductReview`](API-Reference-parrot.models.outputs).

## Attribute `STRUCTURED_OUTPUT_COMPATIBLE_MODELS`

## Alias `SentimentAnalysis`

Re-exported from [`parrot.models.outputs.SentimentAnalysis`](API-Reference-parrot.models.outputs).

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

## Alias `request_scoped_tools`

Re-exported from [`parrot.clients.base.request_scoped_tools`](API-Reference-parrot.clients.base).
