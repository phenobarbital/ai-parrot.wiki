# parrot.clients.openai.client

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-client-openai/src/parrot/clients/openai/client.py)

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `AIMessageFactory`

Re-exported from [`parrot.models.AIMessageFactory`](API-Reference-parrot.models).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.CompletionUsage`](API-Reference-parrot.models).

## Attribute `DEFAULT_STRUCTURED_OUTPUT_MODEL`

## Alias `DEPRECATIONS`

Re-exported from [`parrot.clients.openai.models.DEPRECATIONS`](API-Reference-parrot.clients.openai.models).

## Alias `DetectionBox`

Re-exported from [`parrot.models.detections.DetectionBox`](API-Reference-parrot.models.detections).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Alias `IdentifiedProduct`

Re-exported from [`parrot.models.detections.IdentifiedProduct`](API-Reference-parrot.models.detections).

## Alias `InvokeError`

Re-exported from [`parrot.exceptions.InvokeError`](API-Reference-parrot.exceptions).

## Alias `OpenAIBaseClient`

Re-exported from [`parrot.clients.openai_base.OpenAIBaseClient`](API-Reference-parrot.clients.openai_base).

## Class `OpenAIClient`

Client for interacting with OpenAI's API.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `api_key` | `str` | `None` |  |
| `base_url` | `str` | `'https://api.openai.com/v1'` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `client_type` | `str` |  |
| `model` | `str` |  |
| `client_name` | `str` |  |
| `provider_keys` | `tuple[str, ...]` |  |
| `models` | `type[Enum]` |  |
| `deprecated_models` | `dict` |  |

### Method `OpenAIClient.get_client`

Initialize the OpenAI client.

`get_client() -> 'AsyncOpenAI'`

Returns: `'AsyncOpenAI'`

### Method `OpenAIClient.ask`

Ask OpenAI a question with optional conversation memory.

`ask(prompt: str, model: Union[str, OpenAIModel, None] = None, max_tokens: Optional[int] = None, temperature: Optional[float] = None, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, structured_output: Union[type, StructuredOutputConfig, None] = None, tools: Optional[List[Dict[str, Any]]] = None, use_tools: Optional[bool] = None, deep_research: bool = False, background: bool = False, vector_store_ids: Optional[List[str]] = None, enable_web_search: bool = True, enable_code_interpreter: bool = False, lazy_loading: bool = False) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The prompt to send to the model. |
| `model` | `Union[str, OpenAIModel, None]` | `None` | The model to use. Defaults to GPT5_4_MINI. |
| `max_tokens` | `Optional[int]` | `None` | Maximum tokens for the response. Defaults to None. |
| `temperature` | `Optional[float]` | `None` | Sampling temperature. Defaults to None. |
| `files` | `Optional[List[Union[str, Path]]]` | `None` | Files to upload. Defaults to None. |
| `system_prompt` | `Optional[str]` | `None` | System prompt to prepend. Defaults to None. |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `structured_output` | `Union[type, StructuredOutputConfig, None]` | `None` | Structured output definition, supporting Pydantic models, dataclasses, or explicit StructuredOutputConfig instances. Defaults to None. |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` | Tools to register for this call. Defaults to None. |
| `use_tools` | `Optional[bool]` | `None` | Whether to use tools. Defaults to None. |
| `deep_research` | `bool` | `False` | If True, use OpenAI's deep research models (o3/o4-deep-research). |
| `background` | `bool` | `False` | If True, execute research in background (not yet supported). |
| `vector_store_ids` | `Optional[List[str]]` | `None` | Vector store IDs for file_search tool. |
| `enable_web_search` | `bool` | `True` | Enable web search preview tool (default: True for deep research). |
| `enable_code_interpreter` | `bool` | `False` | Enable code interpreter tool. |
| `lazy_loading` | `bool` | `False` | If True, enable dynamic tool searching. |

Returns: `AIMessage` — The response from the model.

### Method `OpenAIClient.ask_stream`

Stream OpenAI's response with optional conversation memory.

Yields successive string chunks followed by a final
:class:`~parrot.models.responses.AIMessage` with metadata.

`ask_stream(prompt: str, model: Union[str, OpenAIModel, None] = None, max_tokens: int = None, temperature: float = None, files: Optional[List[Union[str, Path]]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, tools: Optional[List[Dict[str, Any]]] = None, use_tools: bool = True, structured_output: Union[type, StructuredOutputConfig, None] = None, deep_research: bool = False, agent_config: Optional[Dict[str, Any]] = None, vector_store_ids: Optional[List[str]] = None, enable_web_search: bool = True, enable_code_interpreter: bool = False, lazy_loading: bool = False, **kwargs) -> AsyncIterator[Union[str, AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `model` | `Union[str, OpenAIModel, None]` | `None` |  |
| `max_tokens` | `int` | `None` |  |
| `temperature` | `float` | `None` |  |
| `files` | `Optional[List[Union[str, Path]]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `use_tools` | `bool` | `True` |  |
| `structured_output` | `Union[type, StructuredOutputConfig, None]` | `None` |  |
| `deep_research` | `bool` | `False` | If True, use deep research models with streaming |
| `agent_config` | `Optional[Dict[str, Any]]` | `None` | Optional configuration (not used for OpenAI, for interface compatibility) |
| `vector_store_ids` | `Optional[List[str]]` | `None` | Vector store IDs for file_search tool |
| `enable_web_search` | `bool` | `True` | Enable web search preview tool |
| `enable_code_interpreter` | `bool` | `False` | Enable code interpreter tool |
| `lazy_loading` | `bool` | `False` | If True, enable dynamic tool searching |
| `**kwargs` |  | `{}` |  |

Returns: `AsyncIterator[Union[str, AIMessage]]`

### Method `OpenAIClient.ask_to_image`

Ask OpenAI a question about an image, optionally with conversation history.

`ask_to_image(prompt: str, image: Union[Path, bytes, Image.Image], reference_images: Optional[List[Union[Path, bytes, Image.Image]]] = None, model: str = OpenAIModel.GPT5_4_MINI.value, max_tokens: int = None, temperature: float = None, structured_output: Optional[type] = None, history: Optional[Sequence[HistoryMessage]] = None, no_memory: bool = False, low_quality: bool = False) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `image` | `Union[Path, bytes, Image.Image]` |  |  |
| `reference_images` | `Optional[List[Union[Path, bytes, Image.Image]]]` | `None` |  |
| `model` | `str` | `OpenAIModel.GPT5_4_MINI.value` |  |
| `max_tokens` | `int` | `None` |  |
| `temperature` | `float` | `None` |  |
| `structured_output` | `Optional[type]` | `None` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` | Already-rendered conversation history from the owning bot (FEAT-524). Ignored when ``no_memory=True``. |
| `no_memory` | `bool` | `False` |  |
| `low_quality` | `bool` | `False` |  |

Returns: `AIMessage`

### Method `OpenAIClient.summarize_text`

Generate a concise summary of *text* (single paragraph, stateless).

`summarize_text(text: str, max_length: int = 500, min_length: int = 100, model: Union[OpenAIModel, str] = OpenAIModel.GPT5_4_MINI, temperature: Optional[float] = None, user_id: Optional[str] = None, session_id: Optional[str] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `max_length` | `int` | `500` |  |
| `min_length` | `int` | `100` |  |
| `model` | `Union[OpenAIModel, str]` | `OpenAIModel.GPT5_4_MINI` |  |
| `temperature` | `Optional[float]` | `None` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |

Returns: `AIMessage`

### Method `OpenAIClient.translate_text`

Translate *text* from *source_lang* (auto‑detected if None) into *target_lang*.

`translate_text(text: str, target_lang: str, source_lang: Optional[str] = None, model: Union[OpenAIModel, str] = OpenAIModel.GPT5_4_MINI, temperature: float = 0.2, user_id: Optional[str] = None, session_id: Optional[str] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `target_lang` | `str` |  |  |
| `source_lang` | `Optional[str]` | `None` |  |
| `model` | `Union[OpenAIModel, str]` | `OpenAIModel.GPT5_4_MINI` |  |
| `temperature` | `float` | `0.2` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |

Returns: `AIMessage`

### Method `OpenAIClient.extract_key_points`

Extract *num_points* bullet‑point key ideas from *text* (stateless).

`extract_key_points(text: str, num_points: int = 5, model: Union[OpenAIModel, str] = OpenAIModel.GPT5_4_MINI, temperature: float = 0.3, user_id: Optional[str] = None, session_id: Optional[str] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `num_points` | `int` | `5` |  |
| `model` | `Union[OpenAIModel, str]` | `OpenAIModel.GPT5_4_MINI` |  |
| `temperature` | `float` | `0.3` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |

Returns: `AIMessage`

### Method `OpenAIClient.analyze_sentiment`

Perform sentiment analysis on *text* and return a structured explanation.

`analyze_sentiment(text: str, model: Union[OpenAIModel, str] = OpenAIModel.GPT5_4_MINI, temperature: float = 0.1, user_id: Optional[str] = None, session_id: Optional[str] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `model` | `Union[OpenAIModel, str]` | `OpenAIModel.GPT5_4_MINI` |  |
| `temperature` | `float` | `0.1` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |

Returns: `AIMessage`

### Method `OpenAIClient.analyze_product_review`

Analyze a product review and extract structured information.

`analyze_product_review(review_text: str, product_id: str, product_name: str, model: Union[OpenAIModel, str] = OpenAIModel.GPT5_4_MINI, temperature: float = 0.1, user_id: Optional[str] = None, session_id: Optional[str] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `review_text` | `str` |  | The product review text to analyze. |
| `product_id` | `str` |  | Unique identifier for the product. |
| `product_name` | `str` |  | Name of the product being reviewed. |
| `model` | `Union[OpenAIModel, str]` | `OpenAIModel.GPT5_4_MINI` | The model to use. |
| `temperature` | `float` | `0.1` | Sampling temperature for response generation. |
| `user_id` | `Optional[str]` | `None` | Optional user identifier for tracking. |
| `session_id` | `Optional[str]` | `None` | Optional session identifier for tracking. |

Returns: `AIMessage`

### Method `OpenAIClient.image_identification`

Step-2: Identify products using the detected boxes + reference images.

Returns a list[IdentifiedProduct] with bbox, type, model, confidence, features,
reference_match, shelf_location, and position_on_shelf.

`image_identification(*, image: Union[Path, bytes, 'Image.Image'], detections: List[DetectionBox], shelf_regions: List[ShelfRegion], reference_images: Optional[List[Union[Path, bytes, 'Image.Image']]] = None, model: Union[OpenAIModel, str] = OpenAIModel.GPT4_1_MINI, prompt: Optional[str] = None, temperature: float = 0.0, ocr_hints: bool = True, user_id: Optional[str] = None, session_id: Optional[str] = None, max_tokens: Optional[int] = None) -> List[IdentifiedProduct]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Union[Path, bytes, 'Image.Image']` |  |  |
| `detections` | `List[DetectionBox]` |  |  |
| `shelf_regions` | `List[ShelfRegion]` |  |  |
| `reference_images` | `Optional[List[Union[Path, bytes, 'Image.Image']]]` | `None` |  |
| `model` | `Union[OpenAIModel, str]` | `OpenAIModel.GPT4_1_MINI` |  |
| `prompt` | `Optional[str]` | `None` |  |
| `temperature` | `float` | `0.0` |  |
| `ocr_hints` | `bool` | `True` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |

Returns: `List[IdentifiedProduct]`

### Method `OpenAIClient.generate_video`

Generate a video with Sora using the Videos API and return an AIMessage.

Notes:
- Requires an openai 2.6.x build that exposes `client.videos`.
- This function intentionally does NOT fall back to Responses for video,
    because 2.6.0 rejects a `response` object (400 unknown_parameter).

`generate_video(prompt: Union[str, Any], *, model_name: str = 'sora-2', duration: Optional[int] = None, ratio: Optional[str] = None, output_path: Optional[Union[str, Path]] = None, poll_interval: float = 2.0, timeout: float = 15 * 60, extra: Optional[Dict[str, Any]] = None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `Union[str, Any]` |  |  |
| `model_name` | `str` | `'sora-2'` |  |
| `duration` | `Optional[int]` | `None` |  |
| `ratio` | `Optional[str]` | `None` |  |
| `output_path` | `Optional[Union[str, Path]]` | `None` |  |
| `poll_interval` | `float` | `2.0` |  |
| `timeout` | `float` | `15 * 60` |  |
| `extra` | `Optional[Dict[str, Any]]` | `None` |  |

## Alias `OpenAIModel`

Re-exported from [`parrot.clients.openai.models.OpenAIModel`](API-Reference-parrot.clients.openai.models).

## Alias `OutputFormat`

Re-exported from [`parrot.models.OutputFormat`](API-Reference-parrot.models).

## Alias `ProductReview`

Re-exported from [`parrot.models.outputs.ProductReview`](API-Reference-parrot.models.outputs).

## Attribute `STRUCTURED_OUTPUT_COMPATIBLE_MODELS`

## Alias `ShelfRegion`

Re-exported from [`parrot.models.detections.ShelfRegion`](API-Reference-parrot.models.detections).

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.StructuredOutputConfig`](API-Reference-parrot.models).

## Alias `ToolCall`

Re-exported from [`parrot.models.ToolCall`](API-Reference-parrot.models).

## Alias `current_session_id`

Re-exported from [`parrot.observability.context.current_session_id`](API-Reference-parrot.observability.context).

## Alias `current_user_id`

Re-exported from [`parrot.observability.context.current_user_id`](API-Reference-parrot.observability.context).

## Alias `get_shutoff_date`

Re-exported from [`parrot.clients.openai.models.get_shutoff_date`](API-Reference-parrot.clients.openai.models).

## Alias `is_deprecated`

Re-exported from [`parrot.clients.openai.models.is_deprecated`](API-Reference-parrot.clients.openai.models).

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).

## Alias `request_scoped_tools`

Re-exported from [`parrot.clients.base.request_scoped_tools`](API-Reference-parrot.clients.base).

## Alias `resolve_alias`

Re-exported from [`parrot.clients.openai.models.resolve_alias`](API-Reference-parrot.clients.openai.models).
