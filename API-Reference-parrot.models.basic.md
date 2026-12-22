# parrot.models.basic

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/models/basic.py)

## Class `CompletionUsage`

Unified completion usage tracking across different LLM providers.

Speaks both token vocabularies. The canonical fields keep the OpenAI naming
(``prompt_tokens`` / ``completion_tokens``), but the model also accepts and
emits the OTel-GenAI / Anthropic naming (``input_tokens`` / ``output_tokens``)
so it interoperates with any framework regardless of which dialect it uses:

- **Construction** accepts either name (``CompletionUsage(input_tokens=17)``
  or ``CompletionUsage(prompt_tokens=17)``) via field ``validation_alias``.
- **Read access** exposes both (``usage.input_tokens`` and
  ``usage.prompt_tokens``).
- **Serialization** (``model_dump`` / ``model_dump_json``) includes both
  vocabularies via computed fields.

Multi-round accumulation: clients that loop over multiple LLM calls in
a single ``ask()`` invocation (tool-use rounds) accumulate per-round
usage via :meth:`__add__` and store the resulting round count under
``extra_usage["rounds"]`` (set by the caller, not by ``__add__``
itself — see FEAT-397).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt_tokens` | `int` |  |  |
| `completion_tokens` | `int` |  |  |
| `total_tokens` | `int` | `0` |  |
| `completion_time` | `Optional[float]` | `None` |  |
| `prompt_time` | `Optional[float]` | `None` |  |
| `queue_time` | `Optional[float]` | `None` |  |
| `total_time` | `Optional[float]` | `None` |  |
| `estimated_cost` | `Optional[float]` | `None` |  |
| `extra_usage` | `Dict[str, Any]` |  |  |
| `cache_read_tokens` | `int` |  |  |
| `cache_creation_tokens` | `int` |  |  |
| `reasoning_output_tokens` | `int` | `0` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `input_tokens` | `int` | Alias for :attr:`prompt_tokens` (OTel GenAI ``input_tokens``). |
| `output_tokens` | `int` | Alias for :attr:`completion_tokens` (OTel GenAI ``output_tokens``). |

### Method `CompletionUsage.from_openai`

Create from OpenAI usage object.

`from_openai(usage: Any) -> CompletionUsage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `usage` | `Any` |  |  |

Returns: `CompletionUsage`

### Method `CompletionUsage.from_groq`

Create from Groq usage object.

`from_groq(usage: Any) -> CompletionUsage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `usage` | `Any` |  |  |

Returns: `CompletionUsage`

### Method `CompletionUsage.from_claude`

Create from Claude usage dict.

`from_claude(usage: Dict[str, Any]) -> CompletionUsage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `usage` | `Dict[str, Any]` |  |  |

Returns: `CompletionUsage`

### Method `CompletionUsage.from_bedrock`

Create from AWS Bedrock Converse API usage dict.

Bedrock Converse returns camelCase usage fields (``inputTokens`` /
``outputTokens``), plus optional prompt-cache token counts
(``cacheReadInputTokens`` / ``cacheWriteInputTokens``) which are
preserved in ``extra_usage`` for observability.

`from_bedrock(usage: Dict[str, Any]) -> CompletionUsage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `usage` | `Dict[str, Any]` |  |  |

Returns: `CompletionUsage`

### Method `CompletionUsage.from_gemini`

Create from Gemini/Vertex AI usage dict.

`from_gemini(usage: Dict[str, Any]) -> CompletionUsage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `usage` | `Dict[str, Any]` |  |  |

Returns: `CompletionUsage`

### Method `CompletionUsage.from_claude_agent`

Create from a ``claude_agent_sdk.types.ResultMessage`` payload.

The agent SDK exposes usage at two levels: a per-turn ``usage`` dict on
each ``AssistantMessage`` (mirroring the Anthropic Messages API
``input_tokens`` / ``output_tokens`` shape) and an aggregate
``ResultMessage.usage`` plus ``ResultMessage.total_cost_usd`` and
``ResultMessage.num_turns``. We prefer the aggregate ``result_usage``
when present, falling back to zeros if the message stream produced no
``ResultMessage``.

`from_claude_agent(result_usage: Optional[Dict[str, Any]] = None, *, total_cost_usd: Optional[float] = None, num_turns: Optional[int] = None, model_usage: Optional[Dict[str, Any]] = None) -> CompletionUsage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result_usage` | `Optional[Dict[str, Any]]` | `None` | ``ResultMessage.usage`` dict — may include ``input_tokens``, ``output_tokens``, plus cache-related fields. |
| `total_cost_usd` | `Optional[float]` | `None` | ``ResultMessage.total_cost_usd`` — populates ``estimated_cost``. |
| `num_turns` | `Optional[int]` | `None` | ``ResultMessage.num_turns`` — stored under ``extra_usage["num_turns"]``. |
| `model_usage` | `Optional[Dict[str, Any]]` | `None` | ``ResultMessage.model_usage`` — stored under ``extra_usage["model_usage"]``. |

Returns: `CompletionUsage`

### Method `CompletionUsage.from_grok`

Create from Grok usage object (dict or xai_sdk protobuf).

`from_grok(usage: Any) -> CompletionUsage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `usage` | `Any` |  |  |

Returns: `CompletionUsage`

## Class `ModelConfig`

Model configuration for session-scoped LLM setup.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  |  |
| `model` | `str` |  |  |
| `temperature` | `float` | `0.1` |  |
| `max_tokens` | `int` | `8192` |  |

## Class `OutputFormat`

Supported output formats for structured responses.

## Class `ToolCall`

Unified tool call representation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `name` | `str` |  |  |
| `arguments` | `Dict[str, Any]` |  |  |
| `result` | `Optional[Any]` | `None` |  |
| `error` | `Optional[str]` | `None` |  |
| `execution_time` | `Optional[float]` | `None` |  |

## Class `ToolConfig`

Tool configuration for session-scoped ToolManager setup.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tools` | `List[Dict[str, Any]]` |  |  |
| `mcp_servers` | `List[Dict[str, Any]]` |  |  |
| `toolkits` | `List[str]` |  |  |
