# parrot.clients.google.gemini4_io

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-client-google/src/parrot/clients/google/gemini4_io.py)

Typed Gemini 4 Interactions wire conversion helpers.

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.basic.CompletionUsage`](API-Reference-parrot.models.basic).

## Class `EnvironmentConfig`

Remote sandbox environment specification for Interactions API.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['remote']` | `'remote'` |  |
| `environment_id` | `Optional[str]` | `None` |  |
| `mode` | `Optional[Literal['on_demand', 'self_hosted']]` | `None` |  |
| `sources` | `List[EnvironmentSource]` |  |  |
| `env` | `Optional[Dict[str, str]]` | `None` |  |
| `network` | `Optional[Dict[str, Any]]` | `None` |  |
| `system_instruction` | `Optional[str]` | `None` |  |

### Method `EnvironmentConfig.to_wire_dict`

Serialize non-None fields to an Interactions API Environment dict.

`to_wire_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Class `EnvironmentSource`

Inline file mounted into a remote sandbox environment.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['inline']` | `'inline'` |  |
| `target` | `str` |  |  |
| `content` | `str` |  |  |

## Attribute `GEMINI4_THINKING_LEVELS`

Type: `Dict[str, Tuple[str, ...]]`

## Alias `Gemini4Model`

Re-exported from [`parrot.clients.google.models.Gemini4Model`](API-Reference-parrot.clients.google.models).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Class `InteractionHandle`

Normalized snapshot of an Interactions API resource.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `status` | `str` |  |  |
| `model` | `Optional[str]` | `None` |  |
| `agent` | `Optional[str]` | `None` |  |
| `environment_id` | `Optional[str]` | `None` |  |
| `previous_interaction_id` | `Optional[str]` | `None` |  |
| `continuation_token` | `Optional[str]` | `None` |  |
| `continuation_ids` | `List[str]` |  |  |
| `output_text` | `Optional[str]` | `None` |  |
| `usage` | `Optional[CompletionUsage]` | `None` |  |
| `errors` | `List[Dict[str, Any]]` |  |  |

## Attribute `MAX_INLINE_MEDIA_BYTES`

## Alias `ManagedAgent`

Re-exported from [`parrot.clients.google.models.ManagedAgent`](API-Reference-parrot.clients.google.models).

## Class `ManagedAgentConfig`

Managed agent invocation settings (Antigravity / Deep Research / dynamic).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `Union[str, ManagedAgent]` | `ManagedAgent.ANTIGRAVITY` |  |
| `agent_type` | `Optional[Literal['antigravity', 'deep-research', 'dynamic']]` | `None` |  |
| `model` | `Optional[Union[str, Gemini4Model]]` | `None` |  |
| `max_total_tokens` | `Optional[int]` | `None` |  |
| `thinking_summaries` | `Optional[Literal['auto', 'none']]` | `None` |  |

### Method `ManagedAgentConfig.to_agent_config_dict`

Validate optional ``model`` against ``Gemini4Model`` and return ``agent_config`` dict.

`to_agent_config_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Class `MediaInput`

Typed multimodal attachment for Gemini 4 Interactions API.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Optional[Path]` | `None` |  |
| `data` | `Optional[bytes]` | `None` |  |
| `uri` | `Optional[str]` | `None` |  |
| `mime_type` | `Optional[str]` | `None` |  |
| `resolution` | `Optional[Literal['low', 'medium', 'high', 'ultra_high']]` | `None` |  |

## Class `ParsedSSEEvent`

Normalized record extracted from a v3.6.1 ``InteractionSSEEvent``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `event_type` | `str` |  |  |
| `event_id` | `Optional[str]` | `None` |  |
| `interaction_id` | `Optional[str]` | `None` |  |
| `status` | `Optional[str]` | `None` |  |
| `text_delta` | `Optional[str]` | `None` |  |
| `thought_delta` | `Optional[str]` | `None` |  |
| `thought_signature` | `Optional[str]` | `None` |  |
| `media_delta` | `Optional[Dict[str, Any]]` | `None` |  |
| `function_calls` | `List[Dict[str, Any]]` |  |  |
| `usage` | `Optional[CompletionUsage]` | `None` |  |
| `is_terminal` | `bool` | `False` |  |
| `error_message` | `Optional[str]` | `None` |  |

## Attribute `SUPPORTED_DOCUMENT_MIME_TYPES`

Type: `frozenset[str]`

## Alias `ToolDefinition`

Re-exported from [`parrot.tools.manager.ToolDefinition`](API-Reference-parrot.tools.manager).

## Function `build_generation_config`

Build an Interactions API ``generation_config`` dict for a Gemini 4 model.

`build_generation_config(*, model: str, thinking_level: Optional[Union[str, Any]] = None, thinking_summaries: Optional[Literal['auto', 'none']] = None, max_tokens: Optional[int] = None, top_p: Optional[float] = None, stop_sequences: Optional[Sequence[str]] = None, seed: Optional[int] = None) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  |  |
| `thinking_level` | `Optional[Union[str, Any]]` | `None` |  |
| `thinking_summaries` | `Optional[Literal['auto', 'none']]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `top_p` | `Optional[float]` | `None` |  |
| `stop_sequences` | `Optional[Sequence[str]]` | `None` |  |
| `seed` | `Optional[int]` | `None` |  |

Returns: `Optional[Dict[str, Any]]`

## Function `build_interaction_input`

Build ``InteractionsInputParam`` from prompt, history, local files, and media items.

`build_interaction_input(prompt: str, *, history: Optional[Sequence[HistoryMessage]] = None, files: Optional[Sequence[Union[str, Path]]] = None, media: Optional[Sequence[MediaInput]] = None) -> Union[str, List[Dict[str, Any]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` |  |
| `files` | `Optional[Sequence[Union[str, Path]]]` | `None` |  |
| `media` | `Optional[Sequence[MediaInput]]` | `None` |  |

Returns: `Union[str, List[Dict[str, Any]]]`

## Function `build_interaction_tools`

Convert AI-Parrot tools and native Gemini 4 built-in tools to Interactions tool dicts.

`build_interaction_tools(tool_sources: Sequence[Any], *, sanitize_name: Callable[[str], str], prepare_schema: Callable[[Dict[str, Any]], Dict[str, Any]], google_search: bool = False, code_execution: bool = False, url_context: bool = False, file_search_store_names: Optional[Sequence[str]] = None, mcp_servers: Optional[Sequence[Dict[str, Any]]] = None) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_sources` | `Sequence[Any]` |  |  |
| `sanitize_name` | `Callable[[str], str]` |  |  |
| `prepare_schema` | `Callable[[Dict[str, Any]], Dict[str, Any]]` |  |  |
| `google_search` | `bool` | `False` |  |
| `code_execution` | `bool` | `False` |  |
| `url_context` | `bool` | `False` |  |
| `file_search_store_names` | `Optional[Sequence[str]]` | `None` |  |
| `mcp_servers` | `Optional[Sequence[Dict[str, Any]]]` | `None` |  |

Returns: `List[Dict[str, Any]]`

## Function `extract_interaction_outputs`

Extract ``(text, reasoning, function_calls, media_outputs, usage)`` from an ``Interaction``.

`extract_interaction_outputs(interaction: Any) -> Tuple[str, Optional[str], List[Dict[str, Any]], List[Dict[str, Any]], CompletionUsage]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `Any` |  |  |

Returns: `Tuple[str, Optional[str], List[Dict[str, Any]], List[Dict[str, Any]], CompletionUsage]`

## Function `extract_interaction_usage`

Map ``interactions.Usage`` to ``CompletionUsage`` including cache and thought tokens.

`extract_interaction_usage(usage_obj: Any, *, total_time: Optional[float] = None) -> CompletionUsage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `usage_obj` | `Any` |  |  |
| `total_time` | `Optional[float]` | `None` |  |

Returns: `CompletionUsage`

## Function `interaction_to_handle`

Convert a raw SDK ``Interaction`` into a validated ``InteractionHandle``.

`interaction_to_handle(interaction: Any) -> InteractionHandle`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `Any` |  |  |

Returns: `InteractionHandle`

## Function `managed_agent_type`

Derive the ``agent_config`` type from a managed-agent identifier.

`managed_agent_type(agent: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `str` |  |  |

Returns: `str`

## Function `parse_sse_event`

Normalize a v3.6.1 ``InteractionSSEEvent`` into a ``ParsedSSEEvent``.

Streamed function calls arrive in pieces. A ``step.start`` entry in ``function_calls`` carries
``call_id``, ``name``, the initial ``arguments`` and the step ``index``. Each following
``arguments_delta`` yields ``{"index": ..., "arguments_delta": <JSON fragment>}``; the consumer
concatenates the fragments of one ``index`` and decodes them as that call's arguments.

`parse_sse_event(event: Any) -> ParsedSSEEvent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `Any` |  |  |

Returns: `ParsedSSEEvent`

## Function `validate_gemini4_model`

Normalize and validate that ``model`` is an active ``Gemini4Model`` value.

`validate_gemini4_model(model: Union[str, Gemini4Model, None], *, default: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Union[str, Gemini4Model, None]` |  |  |
| `default` | `str` |  |  |

Returns: `str`
