# parrot.clients.anthropic.client

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-client-anthropic/src/parrot/clients/anthropic/client.py)

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `AIMessageFactory`

Re-exported from [`parrot.models.AIMessageFactory`](API-Reference-parrot.models).

## Alias `ANTHROPIC_AWS_API_KEY`

Re-exported from [`parrot.conf.ANTHROPIC_AWS_API_KEY`](API-Reference-parrot.conf).

## Alias `ANTHROPIC_AWS_WORKSPACE_ID`

Re-exported from [`parrot.conf.ANTHROPIC_AWS_WORKSPACE_ID`](API-Reference-parrot.conf).

## Alias `AWS_ACCESS_KEY`

Re-exported from [`parrot.conf.AWS_ACCESS_KEY`](API-Reference-parrot.conf).

## Alias `AWS_BEARER_TOKEN_BEDROCK`

Re-exported from [`parrot.conf.AWS_BEARER_TOKEN_BEDROCK`](API-Reference-parrot.conf).

## Alias `AWS_REGION_NAME`

Re-exported from [`parrot.conf.AWS_REGION_NAME`](API-Reference-parrot.conf).

## Alias `AWS_SECRET_KEY`

Re-exported from [`parrot.conf.AWS_SECRET_KEY`](API-Reference-parrot.conf).

## Alias `AWS_SESSION_TOKEN`

Re-exported from [`parrot.conf.AWS_SESSION_TOKEN`](API-Reference-parrot.conf).

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Attribute `AnthropicBackend`

## Alias `AnthropicBackendProtocol`

Re-exported from [`parrot.clients.anthropic.backends.AnthropicBackendProtocol`](API-Reference-parrot.clients.anthropic.backends).

## Class `AnthropicClient`

Client for interacting with the Anthropic API using the official SDK.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `api_key` | `str` | `None` | Anthropic API key.  For the ``direct`` backend this is the api.anthropic.com key, defaulting to the ``ANTHROPIC_API_KEY`` navconfig / env value.  For the ``aws`` backend it is the Claude-on-AWS workspace key, defaulting to ``ANTHROPIC_AWS_API_KEY`` (a different credential — the direct key is not valid against a workspace). |
| `base_url` | `str` | `'https://api.anthropic.com'` | Base URL for the direct Anthropic API. |
| `backend` | `AnthropicBackend` | `'direct'` | Transport backend — ``"direct"`` (default), ``"bedrock"``, or ``"aws"``. |
| `aws_access_key` | `Optional[str]` | `None` | AWS access key ID.  Resolved: kwarg → conf/env → None (SDK chain). |
| `aws_secret_key` | `Optional[str]` | `None` | AWS secret access key.  Same resolution order. |
| `aws_session_token` | `Optional[str]` | `None` | Optional STS session token.  Same resolution order. |
| `aws_region` | `Optional[str]` | `None` | AWS region (e.g. ``"us-east-1"``).  For the ``bedrock`` backend, prefers the Bedrock-specific ``BEDROCK_AWS_REGION`` env var over the general ``AWS_REGION_NAME`` to avoid region pollution from other services. |
| `workspace_id` | `Optional[str]` | `None` | Claude-on-AWS workspace ID (``aws`` backend only; **mandatory** for that backend — the SDK raises at construction without it).  Env/conf constant: ``ANTHROPIC_AWS_WORKSPACE_ID``. |
| `aws_profile` | `Optional[str]` | `None` | Optional AWS named profile.  Passed through to the SDK as-is; ``None`` → omitted. |
| `region_prefix` | `Optional[str]` | `None` | Cross-region inference-profile prefix for the ``bedrock`` backend (e.g. ``"us"``, ``"eu"``, ``"apac"``). When provided, model IDs are translated to ``"<prefix>.anthropic.<id>-vN:0"`` form.  ``None`` → no prefix. |
| `refusal_fallbacks` | `Union[None, Literal['default'], Sequence[Union[str, ClaudeModel]]]` | `None` | Opt-in direct-provider fallback mode. ``"default"`` delegates fallback selection to Anthropic; a sequence specifies fallback model IDs. Unsupported backends ignore this option. |
| `**kwargs` |  | `{}` | Forwarded to :class:`~parrot.clients.base.AbstractClient`. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `supports_enforced_request_tools` | `bool` |  |
| `version` | `str` |  |
| `client_type` | `str` |  |
| `client_name` | `str` |  |
| `provider_keys` | `tuple[str, ...]` |  |
| `models` | `type[Enum]` |  |
| `use_session` | `bool` |  |
| `REFUSAL_FALLBACK_BETA` | `str` |  |
| `REFUSAL_FALLBACK_MODEL_PREFIXES` | `tuple` |  |
| `backend` | `AnthropicBackend` |  |
| `SAMPLING_PARAMS` | `tuple` |  |

### Method `AnthropicClient.get_client`

Build and return the appropriate SDK client for the active backend.

Delegates to the backend strategy object's ``build_client()`` method.
On ``backend="direct"`` this is byte-for-byte equivalent to the
pre-FEAT-232 behaviour (``AsyncAnthropic(api_key=…, max_retries=2)``).

`get_client() -> 'Union[AsyncAnthropic, AsyncAnthropicBedrock, AsyncAnthropicAWS]'`

Returns: `'Union[AsyncAnthropic, AsyncAnthropicBedrock, AsyncAnthropicAWS]'` — An ``AsyncAnthropic``, ``AsyncAnthropicBedrock``, or ``AsyncAnthropicAWS`` instance depending on ``self.backend``.

Raises:

- `ImportError` — When the required SDK extra is not installed.
- `ValueError` — When mandatory fields for the ``"aws"`` backend are
missing (``aws_region`` / ``workspace_id``).

### Method `AnthropicClient.unsupported_params`

Request params ``model`` rejects (the Studio ``/catalog/model-params`` reports exactly these).

`unsupported_params(model) -> list`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` |  |  |  |

Returns: `list`

### Method `AnthropicClient.ask`

Ask Claude a question, optionally with rendered conversation history.

`ask(prompt: str, model: Union[Enum, str] = None, max_tokens: Optional[int] = None, temperature: Optional[float] = None, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, structured_output: Union[type, StructuredOutputConfig, None] = None, tools: Optional[List[Dict[str, Any]]] = None, use_tools: Optional[bool] = None, deep_research: bool = False, background: bool = False, lazy_loading: bool = False, context_1m: bool = False) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `model` | `Union[Enum, str]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `Optional[float]` | `None` |  |
| `files` | `Optional[List[Union[str, Path]]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` | Already-rendered conversation history supplied by the owning bot (FEAT-524). The client formats it for the Anthropic API and never loads or persists history itself. |
| `structured_output` | `Union[type, StructuredOutputConfig, None]` | `None` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `use_tools` | `Optional[bool]` | `None` | If None, uses instance default. If True/False, overrides for this call. |
| `deep_research` | `bool` | `False` | If True, use enhanced system prompt for thorough research |
| `background` | `bool` | `False` | If True, execute research in background mode (not yet supported) |
| `lazy_loading` | `bool` | `False` | If True, enable dynamic tool searching |
| `context_1m` | `bool` | `False` |  |

Returns: `AIMessage`

### Method `AnthropicClient.resume`

Resume a suspended model execution.

``tools`` re-supplies the per-call tools of the suspended ``ask()``; they are not kept across the pause.

`resume(session_id: str, user_input: str, state: Dict[str, Any], tools: list | None = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | The session ID |
| `user_input` | `str` |  | The user's input to inject as tool result |
| `state` | `Dict[str, Any]` |  | The suspended state containing messages and tool_call_id |
| `tools` | `list \| None` | `None` |  |

Returns: `AIMessage` — The response from the LLM

### Method `AnthropicClient.ask_stream`

Stream Claude's response with tool-use support.

Yields successive string chunks of the response followed by a single
final :class:`~parrot.models.responses.AIMessage` with full metadata
(usage, stop_reason, model, turn_id).

When the model requests a tool during streaming, the tool is executed
between streaming rounds: text from the current round is yielded as
it arrives, then the tool executes (a brief pause the caller sees as
a gap between chunks), and a new streaming round begins with the
tool result injected into the conversation.  This mirrors the
``while True`` tool loop in :meth:`ask`.

`ask_stream(prompt: str, model: Union[ClaudeModel, str] = None, max_tokens: Optional[int] = None, temperature: Optional[float] = None, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, retry_config: Optional[StreamingRetryConfig] = None, on_max_tokens: Optional[str] = 'retry', tools: Optional[List[Dict[str, Any]]] = None, use_tools: bool = True, deep_research: bool = False, agent_config: Optional[Dict[str, Any]] = None, lazy_loading: bool = False, context_1m: bool = False, **kwargs) -> AsyncIterator[Union[str, AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `model` | `Union[ClaudeModel, str]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `Optional[float]` | `None` |  |
| `files` | `Optional[List[Union[str, Path]]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` | Already-rendered conversation history supplied by the owning bot (FEAT-524). |
| `retry_config` | `Optional[StreamingRetryConfig]` | `None` |  |
| `on_max_tokens` | `Optional[str]` | `'retry'` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `use_tools` | `bool` | `True` | Whether to include tool definitions and run the streaming tool-call loop.  Defaults to ``True``. |
| `deep_research` | `bool` | `False` | If True, use enhanced system prompt for thorough research |
| `agent_config` | `Optional[Dict[str, Any]]` | `None` | Optional configuration (not used, for interface compatibility) |
| `lazy_loading` | `bool` | `False` |  |
| `context_1m` | `bool` | `False` |  |
| `**kwargs` |  | `{}` |  |

Returns: `AsyncIterator[Union[str, AIMessage]]`

### Method `AnthropicClient.batch_ask`

Process multiple requests through the Message Batches API.

`batch_ask(requests: List[BatchRequest], context_1m: bool = False) -> List[AIMessage]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requests` | `List[BatchRequest]` |  | Batch requests, each with a ``custom_id`` and Messages params. |
| `context_1m` | `bool` | `False` | Create the batch with the 1M-context beta flag. |

Returns: `List[AIMessage]` — One item per result line, in the order the API returns them (not necessarily request order). A succeeded request becomes an ``AIMessage`` whose ``metadata["custom_id"]`` names its request; an errored, canceled or expired request is returned as the dumped ``MessageBatchIndividualResponse`` dict.

### Method `AnthropicClient.ask_to_image`

Ask Claude a question about an image, optionally with conversation history.

`ask_to_image(prompt: str, image: Union[Path, bytes, Image.Image], reference_images: Optional[List[Union[Path, bytes, Image.Image]]] = None, model: Union[ClaudeModel, str, None] = None, max_tokens: Optional[int] = None, temperature: Optional[float] = None, structured_output: Union[type, StructuredOutputConfig] = None, count_objects: bool = False, history: Optional[Sequence[HistoryMessage]] = None, system_prompt: Optional[str] = None, context_1m: bool = False, no_memory: bool = False) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The question or prompt about the image. |
| `image` | `Union[Path, bytes, Image.Image]` |  | The primary image to analyze. |
| `reference_images` | `Optional[List[Union[Path, bytes, Image.Image]]]` | `None` | Optional reference images. |
| `model` | `Union[ClaudeModel, str, None]` | `None` | The Claude model to use. Resolution order: explicit ``model`` → the client's configured model → ``self.default_model``. |
| `max_tokens` | `Optional[int]` | `None` | Maximum tokens for the response. |
| `temperature` | `Optional[float]` | `None` | Sampling temperature. |
| `structured_output` | `Union[type, StructuredOutputConfig]` | `None` | Optional structured output format. |
| `count_objects` | `bool` | `False` | Whether to count objects in the image (enables default JSON output). |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` | Already-rendered conversation history supplied by the owning bot (FEAT-524). Replayed before the image turn. |
| `system_prompt` | `Optional[str]` | `None` | Optional system prompt. |
| `context_1m` | `bool` | `False` | Enable the 1M-context beta. |
| `no_memory` | `bool` | `False` | When True, skip replaying ``history`` (the method never reads or writes conversation memory itself). |

Returns: `AIMessage` — The response from Claude about the image.

### Method `AnthropicClient.detect_objects`

Detect objects in an image, mirroring the Google client's contract.

`detect_objects(image: Union[str, Path, Image.Image], prompt: str, reference_images: Optional[List[Union[str, Path, Image.Image]]] = None, output_dir: Optional[Union[str, Path]] = None, *, model: Union[ClaudeModel, str, None] = None) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Union[str, Path, Image.Image]` |  | Path (str or Path) or PIL image. |
| `prompt` | `str` |  | Caller-supplied detection prompt (no built-in prompt text). |
| `reference_images` | `Optional[List[Union[str, Path, Image.Image]]]` | `None` | Optional reference images. |
| `output_dir` | `Optional[Union[str, Path]]` | `None` | Created when given; nothing is written (no masks on Anthropic). |
| `model` | `Union[ClaudeModel, str, None]` | `None` | Optional model; same resolution order as ``ask_to_image``. |

Returns: `List[Dict[str, Any]]` — Dicts ``{"label", "box_2d": [x1, y1, x2, y2] in ORIGINAL-image pixels, "confidence", "mask_image": None, "overlay_image": None, **passthrough}``. ``[]`` when the answer cannot be parsed — never raises for a bad model answer.

### Method `AnthropicClient.summarize_text`

Generates a summary for a given text in a stateless manner.

`summarize_text(text: str, max_length: int = 500, min_length: int = 100, model: Union[ClaudeModel, str] = ClaudeModel.SONNET_5_5, temperature: Optional[float] = None, user_id: Optional[str] = None, session_id: Optional[str] = None, context_1m: bool = False) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The text content to summarize. |
| `max_length` | `int` | `500` | The maximum desired character length for the summary. |
| `min_length` | `int` | `100` | The minimum desired character length for the summary. |
| `model` | `Union[ClaudeModel, str]` | `ClaudeModel.SONNET_5_5` | The model to use. |
| `temperature` | `Optional[float]` | `None` | Sampling temperature for response generation. |
| `user_id` | `Optional[str]` | `None` | Optional user identifier for tracking. |
| `session_id` | `Optional[str]` | `None` | Optional session identifier for tracking. |
| `context_1m` | `bool` | `False` |  |

Returns: `AIMessage`

### Method `AnthropicClient.translate_text`

Translates a given text from a source language to a target language.

`translate_text(text: str, target_lang: str, source_lang: Optional[str] = None, model: Union[ClaudeModel, str] = ClaudeModel.SONNET_5_5, temperature: Optional[float] = 0.2, user_id: Optional[str] = None, session_id: Optional[str] = None, context_1m: bool = False) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The text content to translate. |
| `target_lang` | `str` |  | The target language name or ISO code (e.g., 'Spanish', 'es', 'French', 'fr'). |
| `source_lang` | `Optional[str]` | `None` | The source language name or ISO code. If None, Claude will attempt to detect it. |
| `model` | `Union[ClaudeModel, str]` | `ClaudeModel.SONNET_5_5` | The model to use. Defaults to SONNET_5_5. |
| `temperature` | `Optional[float]` | `0.2` | Sampling temperature for response generation. |
| `user_id` | `Optional[str]` | `None` | Optional user identifier for tracking. |
| `session_id` | `Optional[str]` | `None` | Optional session identifier for tracking. |
| `context_1m` | `bool` | `False` |  |

Returns: `AIMessage`

### Method `AnthropicClient.extract_key_points`

Extract key points from a given text.

`extract_key_points(text: str, num_points: int = 5, model: Union[ClaudeModel, str] = ClaudeModel.SONNET_5_5, temperature: Optional[float] = 0.3, user_id: Optional[str] = None, session_id: Optional[str] = None, context_1m: bool = False) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The text content to analyze. |
| `num_points` | `int` | `5` | The number of key points to extract. |
| `model` | `Union[ClaudeModel, str]` | `ClaudeModel.SONNET_5_5` | The model to use. |
| `temperature` | `Optional[float]` | `0.3` | Sampling temperature for response generation. |
| `user_id` | `Optional[str]` | `None` | Optional user identifier for tracking. |
| `session_id` | `Optional[str]` | `None` | Optional session identifier for tracking. |
| `context_1m` | `bool` | `False` |  |

Returns: `AIMessage`

### Method `AnthropicClient.analyze_sentiment`

Analyze the sentiment of a given text.

`analyze_sentiment(text: str, model: Union[ClaudeModel, str] = ClaudeModel.SONNET_5_5, temperature: Optional[float] = 0.1, user_id: Optional[str] = None, session_id: Optional[str] = None, use_structured: bool = False, context_1m: bool = False) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The text content to analyze. |
| `model` | `Union[ClaudeModel, str]` | `ClaudeModel.SONNET_5_5` | The model to use. |
| `temperature` | `Optional[float]` | `0.1` | Sampling temperature for response generation. |
| `user_id` | `Optional[str]` | `None` | Optional user identifier for tracking. |
| `session_id` | `Optional[str]` | `None` | Optional session identifier for tracking. |
| `use_structured` | `bool` | `False` |  |
| `context_1m` | `bool` | `False` |  |

Returns: `AIMessage`

### Method `AnthropicClient.analyze_product_review`

Analyze a product review and extract structured information.

`analyze_product_review(review_text: str, product_id: str, product_name: str, model: Union[ClaudeModel, str] = ClaudeModel.SONNET_5_5, temperature: Optional[float] = 0.1, user_id: Optional[str] = None, session_id: Optional[str] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `review_text` | `str` |  | The product review text to analyze. |
| `product_id` | `str` |  | Unique identifier for the product. |
| `product_name` | `str` |  | Name of the product being reviewed. |
| `model` | `Union[ClaudeModel, str]` | `ClaudeModel.SONNET_5_5` | The model to use. |
| `temperature` | `Optional[float]` | `0.1` | Sampling temperature for response generation. |
| `user_id` | `Optional[str]` | `None` | Optional user identifier for tracking. |
| `session_id` | `Optional[str]` | `None` | Optional session identifier for tracking. |

Returns: `AIMessage`

### Method `AnthropicClient.invoke`

Lightweight stateless invocation for AnthropicClient.

Uses schema-in-system-prompt for structured output (Claude does not
support native ``response_format`` JSON schema).  A single
``messages.create()`` call is made — no retry, no history, no
prompt builder.

`invoke(prompt: str, *, output_type: Optional[type] = None, structured_output: Optional[StructuredOutputConfig] = None, model: Optional[str] = None, system_prompt: Optional[str] = None, max_tokens: Optional[int] = None, temperature: float = 0.0, use_tools: bool = False, tools: Optional[list] = None) -> InvokeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | User prompt. |
| `output_type` | `Optional[type]` | `None` | Pydantic model or dataclass to parse the response into. |
| `structured_output` | `Optional[StructuredOutputConfig]` | `None` | Full :class:`StructuredOutputConfig`; takes precedence over ``output_type``. |
| `model` | `Optional[str]` | `None` | Model override. Falls back to an explicitly selected ``self.model``, then ``_lightweight_model``. |
| `system_prompt` | `Optional[str]` | `None` | System prompt override. |
| `max_tokens` | `Optional[int]` | `None` | Maximum completion tokens. |
| `temperature` | `float` | `0.0` | Sampling temperature. |
| `use_tools` | `bool` | `False` | Whether to inject registered tools. |
| `tools` | `Optional[list]` | `None` | Additional tool definitions. |

Returns: `InvokeResult` — class:`InvokeResult` with parsed output.

Raises:

- `` — class:`InvokeError`: On provider errors.

## Alias `BEDROCK_AWS_REGION`

Re-exported from [`parrot.conf.BEDROCK_AWS_REGION`](API-Reference-parrot.conf).

## Attribute `BETA_PAYLOAD_KEYS`

Type: `tuple`

## Alias `BatchRequest`

Re-exported from [`parrot.clients.base.BatchRequest`](API-Reference-parrot.clients.base).

## Attribute `ClaudeClient`

## Alias `ClaudeModel`

Re-exported from [`parrot.clients.anthropic.models.ClaudeModel`](API-Reference-parrot.clients.anthropic.models).

## Alias `ClientStreamChunkEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ClientStreamChunkEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.CompletionUsage`](API-Reference-parrot.models).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Alias `InvokeError`

Re-exported from [`parrot.exceptions.InvokeError`](API-Reference-parrot.exceptions).

## Alias `InvokeResult`

Re-exported from [`parrot.models.responses.InvokeResult`](API-Reference-parrot.models.responses).

## Alias `ObjectDetectionResult`

Re-exported from [`parrot.models.ObjectDetectionResult`](API-Reference-parrot.models).

## Alias `OutputFormat`

Re-exported from [`parrot.models.OutputFormat`](API-Reference-parrot.models).

## Alias `ProductReview`

Re-exported from [`parrot.models.outputs.ProductReview`](API-Reference-parrot.models.outputs).

## Alias `PromptCacheAppliedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.PromptCacheAppliedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `PromptCacheSkippedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.PromptCacheSkippedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Attribute `REFUSAL_STOP_REASON`

Type: `str`

## Alias `ResponseRefusedError`

Re-exported from [`parrot.exceptions.ResponseRefusedError`](API-Reference-parrot.exceptions).

## Alias `SentimentAnalysis`

Re-exported from [`parrot.models.outputs.SentimentAnalysis`](API-Reference-parrot.models.outputs).

## Alias `StreamingRetryConfig`

Re-exported from [`parrot.clients.base.StreamingRetryConfig`](API-Reference-parrot.clients.base).

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.StructuredOutputConfig`](API-Reference-parrot.models).

## Alias `ToolCall`

Re-exported from [`parrot.models.ToolCall`](API-Reference-parrot.models).

## Alias `current_session_id`

Re-exported from [`parrot.observability.context.current_session_id`](API-Reference-parrot.observability.context).

## Alias `current_user_id`

Re-exported from [`parrot.observability.context.current_user_id`](API-Reference-parrot.observability.context).

## Alias `quiet_http_loggers`

Re-exported from [`parrot.utils.http_logging.quiet_http_loggers`](API-Reference-parrot.utils.http_logging).

## Alias `request_scoped_tools`

Re-exported from [`parrot.clients.base.request_scoped_tools`](API-Reference-parrot.clients.base).
