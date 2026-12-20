# parrot.clients.google.client

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-client-google/src/parrot/clients/google/client.py)

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `AIMessageFactory`

Re-exported from [`parrot.models.AIMessageFactory`](API-Reference-parrot.models).

## Alias `ALL_VOICE_PROFILES`

Re-exported from [`parrot.models.google.ALL_VOICE_PROFILES`](API-Reference-parrot.models.google).

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.CompletionUsage`](API-Reference-parrot.models).

## Attribute `ComputerUseVocabulary`

## Alias `CredentialRequired`

Re-exported from [`parrot.auth.credentials.CredentialRequired`](API-Reference-parrot.auth.credentials).

## Alias `DEPRECATED_MODEL_WARNINGS`

Re-exported from [`parrot.clients.google.models.DEPRECATED_MODEL_WARNINGS`](API-Reference-parrot.clients.google.models).

## Alias `GenerationBudget`

Re-exported from [`parrot.clients.google.budget.GenerationBudget`](API-Reference-parrot.clients.google.budget).

## Alias `GenerationBudgetExceeded`

Re-exported from [`parrot.clients.google.budget.GenerationBudgetExceeded`](API-Reference-parrot.clients.google.budget).

## Alias `GoogleAnalysis`

Re-exported from [`parrot.clients.google.analysis.GoogleAnalysis`](API-Reference-parrot.clients.google.analysis).

## Class `GoogleGenAIClient`

Client for interacting with Google's Generative AI, with support for parallel function calling.

Supports both API Key (Gemini Developer API) and Service Account (Vertex AI).

**Combined tools + structured output**: for models whose identifier starts with a prefix
in ``_default_combined_call_prefixes`` (default: ``gemini-3.1-pro``, ``gemini-3.5-flash``,
``gemini-3.1-flash-lite``), ``ask()`` and ``ask_stream()`` send ``tools`` and
``response_schema`` in a single ``GenerateContentConfig`` (no reformat round-trip).
For all other models (e.g. ``gemini-2.0-flash``), the legacy two-phase flow is preserved.
Override the whitelist per-instance via ``GoogleGenAIClient(combined_call_prefixes=...)``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `vertexai` | `bool` | `False` |  |
| `model_garden` | `bool` | `False` |  |
| `reformat_model` | `Optional[Union[str, GoogleModel]]` | `None` |  |
| `combined_call_prefixes` | `Optional[tuple[str, ...]]` | `None` |  |
| `prompt_schema_prefixes` | `Optional[tuple[str, ...]]` | `None` |  |
| `generation_budget` | `Optional[GenerationBudget]` | `None` |  |
| `thinking_level` | `Optional[Union[str, Any]]` | `None` |  |
| `thinking_budget` | `Optional[int]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `client_type` | `str` |  |
| `client_name` | `str` |  |
| `provider_keys` | `tuple[str, ...]` |  |
| `models` | `type[Enum]` |  |
| `supports_enforced_request_tools` | `bool` |  |
| `vertexai` | `bool` |  |
| `thinking_level` | `Optional[Union[str, Any]]` |  |
| `thinking_budget` | `Optional[int]` |  |
| `enable_redaction` | `bool` |  |
| `computer_use` | `bool` |  |
| `MAX_TOOL_RESULT_CHARS` | `int` |  |

### Method `GoogleGenAIClient.get_client`

Construct and return a fresh Google GenAI client for the current loop.

Called by the base ``_ensure_client`` on a cache miss (or when
``_client_invalid_for_current`` signals staleness).  This method must
NOT cache anything — the per-loop cache in ``AbstractClient`` handles
that.

`get_client(model: str = None, **kwargs) -> genai.Client`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` | `None` | Model name to configure the client for. Gemini 3.x models    require location='global' on Vertex AI, and preview variants    additionally need api_version='v1beta1'. |
| `**kwargs` |  | `{}` | Extra keyword arguments forwarded to ``genai.Client``. |

Returns: `genai.Client` — A freshly constructed ``genai.Client`` instance.

Raises:

- `Exception` — Re-raised from the Vertex AI client constructor on failure.

### Method `GoogleGenAIClient.close`

Close all per-loop SDK clients.

Delegates to the base class ``close_all()`` which safely handles dead
or foreign loops without awaiting their coroutines.

`close() -> None`

### Method `GoogleGenAIClient.clean_google_schema`

Clean a Pydantic-generated schema for Google Function Calling compatibility.
NOW INCLUDES: Reference resolution.

`clean_google_schema(schema: dict) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `dict` |  |  |

Returns: `dict`

### Method `GoogleGenAIClient.ask`

Ask Google while keeping request-only tools scoped to this call.

`ask(prompt: str, model: Union[str, GoogleModel] = None, max_tokens: Optional[int] = None, temperature: Optional[float] = None, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, structured_output: Union[type, StructuredOutputConfig] = None, history: Optional[Sequence[HistoryMessage]] = None, tools: Optional[List[Dict[str, Any]]] = None, use_tools: Optional[bool] = None, use_thinking: Optional[bool] = None, thinking_level: Optional[Union[str, Any]] = None, thinking_budget: Optional[int] = None, deep_research: bool = False, file_search_store_names: Optional[List[str]] = None, lazy_loading: bool = False, max_iterations: int = 15, stop_tools: Optional[set] = None, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `model` | `Union[str, GoogleModel]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `Optional[float]` | `None` |  |
| `files` | `Optional[List[Union[str, Path]]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `structured_output` | `Union[type, StructuredOutputConfig]` | `None` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `use_tools` | `Optional[bool]` | `None` |  |
| `use_thinking` | `Optional[bool]` | `None` |  |
| `thinking_level` | `Optional[Union[str, Any]]` | `None` |  |
| `thinking_budget` | `Optional[int]` | `None` |  |
| `deep_research` | `bool` | `False` |  |
| `file_search_store_names` | `Optional[List[str]]` | `None` |  |
| `lazy_loading` | `bool` | `False` |  |
| `max_iterations` | `int` | `15` |  |
| `stop_tools` | `Optional[set]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `AIMessage`

### Method `GoogleGenAIClient.ask_stream`

Stream Google output with request-only tools isolated to its producer task.

`ask_stream(prompt: str, model: Union[str, GoogleModel] = None, max_tokens: Optional[int] = None, temperature: Optional[float] = None, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, structured_output: Union[type, StructuredOutputConfig] = None, history: Optional[Sequence[HistoryMessage]] = None, retry_config: Optional[StreamingRetryConfig] = None, on_max_tokens: Optional[str] = 'retry', tools: Optional[List[Dict[str, Any]]] = None, use_tools: Optional[bool] = None, use_thinking: Optional[bool] = None, thinking_level: Optional[Union[str, Any]] = None, thinking_budget: Optional[int] = None, deep_research: bool = False, agent_config: Optional[Dict[str, Any]] = None, lazy_loading: bool = False, max_iterations: int = 15, **kwargs) -> AsyncIterator[Union[str, AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `model` | `Union[str, GoogleModel]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `Optional[float]` | `None` |  |
| `files` | `Optional[List[Union[str, Path]]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `structured_output` | `Union[type, StructuredOutputConfig]` | `None` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `retry_config` | `Optional[StreamingRetryConfig]` | `None` |  |
| `on_max_tokens` | `Optional[str]` | `'retry'` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `use_tools` | `Optional[bool]` | `None` |  |
| `use_thinking` | `Optional[bool]` | `None` |  |
| `thinking_level` | `Optional[Union[str, Any]]` | `None` |  |
| `thinking_budget` | `Optional[int]` | `None` |  |
| `deep_research` | `bool` | `False` |  |
| `agent_config` | `Optional[Dict[str, Any]]` | `None` |  |
| `lazy_loading` | `bool` | `False` |  |
| `max_iterations` | `int` | `15` |  |
| `**kwargs` |  | `{}` |  |

Returns: `AsyncIterator[Union[str, AIMessage]]`

### Method `GoogleGenAIClient.batch_ask`

Process multiple requests in batch. Delegates to ask_batch for efficiency.

`batch_ask(requests: List[Dict[str, Any]]) -> List[AIMessage]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requests` | `List[Dict[str, Any]]` |  |  |

Returns: `List[AIMessage]`

### Method `GoogleGenAIClient.ask_batch`

Execute a list of requests using Gemini Batch Mode or Flex Inference.

`ask_batch(requests: List[Dict[str, Any]], use_flex: bool = False, wait_for_completion: bool = True, poll_interval: int = 30, webhook_uri: Optional[str] = None, display_name: Optional[str] = None, **kwargs) -> Union[Any, List[AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requests` | `List[Dict[str, Any]]` |  | List of request parameters matching ask() arguments. |
| `use_flex` | `bool` | `False` | If True, execute requests synchronously using Flex Inference tier (latency target 1-15 min).              If False, execute asynchronously using Gemini's Batch API (turnaround up to 24 hours). |
| `wait_for_completion` | `bool` | `True` | If True, wait/poll until job finishes and return parsed AIMessage objects.                        Only applicable when use_flex=False. |
| `poll_interval` | `int` | `30` | How often (in seconds) to poll for job completion. |
| `webhook_uri` | `Optional[str]` | `None` | Optional webhook URL to receive state notifications when job completes. |
| `display_name` | `Optional[str]` | `None` | Human-readable display name for the batch job. |
| `**kwargs` |  | `{}` | Extra arguments forwarded to batch creation or client initialization. |

Returns: `Union[Any, List[AIMessage]]`

### Method `GoogleGenAIClient.get_batch_job`

Retrieve status of an active or completed Batch Job.

`get_batch_job(job_name: str) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_name` | `str` |  |  |

Returns: `Any`

### Method `GoogleGenAIClient.cancel_batch_job`

Cancel an active Batch Job.

`cancel_batch_job(job_name: str) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job_name` | `str` |  |  |

Returns: `Any`

### Method `GoogleGenAIClient.list_batch_jobs`

List active or past Batch Jobs.

`list_batch_jobs() -> List[Any]`

Returns: `List[Any]`

### Method `GoogleGenAIClient.persist_batch_results`

Serialize and persist batch results (AIMessage objects, images, videos, and structured data)
to a local directory to prevent content loss.

`persist_batch_results(results: List[AIMessage], batch_id: str, save_dir: Optional[Union[str, Path]] = None) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `results` | `List[AIMessage]` |  | List of AIMessage objects from a batch execution. |
| `batch_id` | `str` |  | A unique identifier for the batch (e.g. job name, timestamp). |
| `save_dir` | `Optional[Union[str, Path]]` | `None` | Destination directory. Defaults to BASE_DIR / "batch_results". |

Returns: `Path` — The Path where the batch results were saved.

### Method `GoogleGenAIClient.download_and_parse_batch_results`

Download output file from completed Batch Job and parse to List[AIMessage].

`download_and_parse_batch_results(job: Any, original_requests: List[Dict[str, Any]]) -> List[AIMessage]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `job` | `Any` |  |  |
| `original_requests` | `List[Dict[str, Any]]` |  |  |

Returns: `List[AIMessage]`

### Method `GoogleGenAIClient.ask_to_image`

Ask a question to Google's Generative AI using a stateful chat session.

`ask_to_image(prompt: str, image: Union[Path, bytes], reference_images: Optional[Union[List[Path], List[bytes]]] = None, model: Union[str, GoogleModel] = None, max_tokens: Optional[int] = None, temperature: Optional[float] = None, structured_output: Union[type, StructuredOutputConfig] = None, count_objects: bool = False, history: Optional[Sequence[HistoryMessage]] = None, no_memory: bool = False) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `image` | `Union[Path, bytes]` |  |  |
| `reference_images` | `Optional[Union[List[Path], List[bytes]]]` | `None` |  |
| `model` | `Union[str, GoogleModel]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `Optional[float]` | `None` |  |
| `structured_output` | `Union[type, StructuredOutputConfig]` | `None` |  |
| `count_objects` | `bool` | `False` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `no_memory` | `bool` | `False` |  |

Returns: `AIMessage`

### Method `GoogleGenAIClient.deep_research`

Execute a Deep Research task, optionally uploading files first.

`deep_research(query: str, user_id: Optional[str] = None, session_id: Optional[str] = None, files: Optional[List[Union[str, Path]]] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The research query |
| `user_id` | `Optional[str]` | `None` | Optional user ID |
| `session_id` | `Optional[str]` | `None` | Optional session ID |
| `files` | `Optional[List[Union[str, Path]]]` | `None` | List of file paths to upload and include in research |

Returns: `AIMessage` — AIMessage containing the research results

### Method `GoogleGenAIClient.question`

Ask a question to Google's Generative AI in a stateless manner,
without conversation history and with optional internal tools.

`question(prompt: str, model: Union[str, GoogleModel] = GoogleModel.GEMINI_3_8_FLASH, max_tokens: Optional[int] = None, temperature: Optional[float] = None, files: Optional[List[Union[str, Path]]] = None, user_id: Optional[str] = None, session_id: Optional[str] = None, system_prompt: Optional[str] = None, structured_output: Union[type, StructuredOutputConfig] = None, use_internal_tools: bool = False, use_thinking: Optional[bool] = None, thinking_level: Optional[Union[str, Any]] = None, thinking_budget: Optional[int] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The input prompt for the model. |
| `model` | `Union[str, GoogleModel]` | `GoogleModel.GEMINI_3_8_FLASH` | The model to use, defaults to GEMINI_3_8_FLASH. |
| `max_tokens` | `Optional[int]` | `None` | Maximum number of tokens in the response. |
| `temperature` | `Optional[float]` | `None` | Sampling temperature for response generation. |
| `files` | `Optional[List[Union[str, Path]]]` | `None` | Optional files to include in the request. |
| `user_id` | `Optional[str]` | `None` | Optional user identifier for tracking. |
| `session_id` | `Optional[str]` | `None` | Optional session identifier for tracking. |
| `system_prompt` | `Optional[str]` | `None` | Optional system prompt to guide the model. |
| `structured_output` | `Union[type, StructuredOutputConfig]` | `None` | Optional structured output configuration. |
| `use_internal_tools` | `bool` | `False` | If True, Gemini's built-in tools (e.g., Google Search) will be made available to the model. Defaults to False. |
| `use_thinking` | `Optional[bool]` | `None` | If True, request thoughts with a bounded budget. |
| `thinking_level` | `Optional[Union[str, Any]]` | `None` | Per-call reasoning level. Excludes ``thinking_budget``. |
| `thinking_budget` | `Optional[int]` | `None` | Per-call reasoning token budget (Gemini 2.5/3.x only). |

Returns: `AIMessage`

Raises:

- `ValueError` — If ``thinking_level`` and ``thinking_budget`` are both given, or if the
model does not support the requested value.

### Method `GoogleGenAIClient.resume`

Resume a suspended model execution.

`resume(session_id: str, user_input: str, state: Dict[str, Any]) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | The session ID |
| `user_input` | `str` |  | The user's input to inject as tool result |
| `state` | `Dict[str, Any]` |  | The suspended state containing messages and tool_call_id |

Returns: `AIMessage` — The response from the LLM

### Method `GoogleGenAIClient.invoke`

Invoke Google with a request-tool overlay scoped to this call.

`invoke(prompt: str, *, output_type: Optional[type] = None, structured_output: Optional[StructuredOutputConfig] = None, model: Optional[str] = None, system_prompt: Optional[str] = None, max_tokens: Optional[int] = None, temperature: Optional[float] = None, use_tools: bool = False, tools: Optional[list] = None, thinking_level: Optional[Union[str, Any]] = None, thinking_budget: Optional[int] = None) -> InvokeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `output_type` | `Optional[type]` | `None` |  |
| `structured_output` | `Optional[StructuredOutputConfig]` | `None` |  |
| `model` | `Optional[str]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `Optional[float]` | `None` |  |
| `use_tools` | `bool` | `False` |  |
| `tools` | `Optional[list]` | `None` |  |
| `thinking_level` | `Optional[Union[str, Any]]` | `None` |  |
| `thinking_budget` | `Optional[int]` | `None` |  |

Returns: `InvokeResult`

## Alias `GoogleGeneration`

Re-exported from [`parrot.clients.google.generation.GoogleGeneration`](API-Reference-parrot.clients.google.generation).

## Alias `GoogleModel`

Re-exported from [`parrot.clients.google.models.GoogleModel`](API-Reference-parrot.clients.google.models).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Alias `HumanInteractionInterrupt`

Re-exported from [`parrot.core.exceptions.HumanInteractionInterrupt`](API-Reference-parrot.core.exceptions).

## Alias `InvokeError`

Re-exported from [`parrot.exceptions.InvokeError`](API-Reference-parrot.exceptions).

## Alias `InvokeResult`

Re-exported from [`parrot.models.responses.InvokeResult`](API-Reference-parrot.models.responses).

## Attribute `LLM_NO_FINAL_ANSWER`

## Alias `ObjectDetectionResult`

Re-exported from [`parrot.models.ObjectDetectionResult`](API-Reference-parrot.models).

## Alias `OutputFormat`

Re-exported from [`parrot.models.OutputFormat`](API-Reference-parrot.models).

## Alias `OutputScrubber`

Re-exported from [`parrot.security.redaction.OutputScrubber`](API-Reference-parrot.security.redaction).

## Alias `ScrubPolicy`

Re-exported from [`parrot.security.redaction.ScrubPolicy`](API-Reference-parrot.security.redaction).

## Alias `StreamingRetryConfig`

Re-exported from [`parrot.clients.base.StreamingRetryConfig`](API-Reference-parrot.clients.base).

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.StructuredOutputConfig`](API-Reference-parrot.models).

## Alias `ToolCall`

Re-exported from [`parrot.models.ToolCall`](API-Reference-parrot.models).

## Alias `ToolDefinition`

Re-exported from [`parrot.clients.base.ToolDefinition`](API-Reference-parrot.clients.base).

## Alias `ToolGuardDecision`

Re-exported from [`parrot.clients.tool_loop_guard.ToolGuardDecision`](API-Reference-parrot.clients.tool_loop_guard).

## Alias `ToolLoopGuard`

Re-exported from [`parrot.clients.tool_loop_guard.ToolLoopGuard`](API-Reference-parrot.clients.tool_loop_guard).

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).

## Alias `VoiceRegistry`

Re-exported from [`parrot.models.google.VoiceRegistry`](API-Reference-parrot.models.google).

## Alias `current_session_id`

Re-exported from [`parrot.observability.context.current_session_id`](API-Reference-parrot.observability.context).

## Alias `current_turn_recorder`

Re-exported from [`parrot.observability.turn.current_turn_recorder`](API-Reference-parrot.observability.turn).

## Alias `current_user_id`

Re-exported from [`parrot.observability.context.current_user_id`](API-Reference-parrot.observability.context).

## Alias `resolve_model_alias`

Re-exported from [`parrot.clients.google.models.resolve_model_alias`](API-Reference-parrot.clients.google.models).

## Alias `take_round_decision`

Re-exported from [`parrot.clients.tool_loop_guard.take_round_decision`](API-Reference-parrot.clients.tool_loop_guard).
