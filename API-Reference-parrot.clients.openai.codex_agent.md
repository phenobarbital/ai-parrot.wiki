# parrot.clients.openai.codex_agent

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-client-openai/src/parrot/clients/openai/codex_agent.py)

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Attribute `ApprovalPolicy`

## Attribute `Backend`

## Class `CodexAgentRunOptions`

Per-run options for :class:`OpenAICodexClient`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `Backend` | `'auto'` |  |
| `model` | `Optional[str]` | `None` |  |
| `cwd` | `Optional[str]` | `None` |  |
| `codex_bin` | `str` | `'codex'` |  |
| `sandbox` | `SandboxMode` | `'read-only'` |  |
| `approval_policy` | `ApprovalPolicy` | `'never'` |  |
| `expose_parrot_tools` | `bool` | `True` |  |
| `tool_bridge_name` | `str` | `'ai_parrot'` |  |
| `tool_bridge_max_tools` | `Optional[int]` | `None` |  |
| `tool_bridge_tool_names` | `Optional[list[str]]` | `None` |  |
| `ephemeral` | `bool` | `False` |  |
| `ignore_user_config` | `bool` | `False` |  |
| `ignore_rules` | `bool` | `False` |  |
| `extra_args` | `list[str]` | `list()` |  |
| `extra_config` | `dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `Backend` | `'auto'` |  |
| `model` | `Optional[str]` | `None` |  |
| `cwd` | `Optional[str]` | `None` |  |
| `codex_bin` | `str` | `'codex'` |  |
| `sandbox` | `SandboxMode` | `'read-only'` |  |
| `approval_policy` | `ApprovalPolicy` | `'never'` |  |
| `expose_parrot_tools` | `bool` | `True` |  |
| `tool_bridge_name` | `str` | `'ai_parrot'` |  |
| `tool_bridge_max_tools` | `Optional[int]` | `None` |  |
| `tool_bridge_tool_names` | `Optional[list[str]]` | `None` |  |
| `ephemeral` | `bool` | `False` |  |
| `ignore_user_config` | `bool` | `False` |  |
| `ignore_rules` | `bool` | `False` |  |
| `extra_args` | `list[str]` | `field(default_factory=list)` |  |
| `extra_config` | `dict[str, Any]` | `field(default_factory=dict)` |  |

## Alias `CodexToolBridge`

Re-exported from [`parrot.clients.openai.codex_tool_bridge.CodexToolBridge`](API-Reference-parrot.clients.openai.codex_tool_bridge).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.basic.CompletionUsage`](API-Reference-parrot.models.basic).

## Alias `InvokeError`

Re-exported from [`parrot.exceptions.InvokeError`](API-Reference-parrot.exceptions).

## Alias `InvokeResult`

Re-exported from [`parrot.models.responses.InvokeResult`](API-Reference-parrot.models.responses).

## Alias `MessageResponse`

Re-exported from [`parrot.clients.base.MessageResponse`](API-Reference-parrot.clients.base).

## Class `OpenAICodexClient`

ai-parrot LLM client backed by OpenAI Codex credentials/runtime.

The preferred path uses the optional ``openai-codex`` SDK when installed.
A verified ``codex exec`` backend is kept as a fallback so existing Codex
CLI credentials can be reused without reading credential files directly.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Optional[str]` | `None` |  |
| `run_options` | `Optional[CodexAgentRunOptions \| dict[str, Any]]` | `None` |  |
| `backend` | `Backend` | `'auto'` |  |
| `codex_bin` | `str` | `'codex'` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `provider_keys` | `tuple[str, ...]` |  |
| `models` | `type[Enum]` |  |

### Method `OpenAICodexClient.get_client`

Return the SDK client, or an inert handle for the CLI backend.

With ``backend="cli"`` there is no SDK client to build: ``ask()``
drives the ``codex`` binary itself and never touches the cached
handle (``AbstractClient`` only stores it per event loop). Importing
the SDK here would make the CLI backend depend on the very package
it exists to avoid — which is what happened to every caller that
goes through ``async with client`` instead of ``complete()``, e.g.
an agent turn via ``execute_llm_call()``.

`get_client() -> Any`

Returns: `Any` — The ``AsyncCodex`` SDK client, or ``_CLI_BACKEND_HANDLE`` when running the CLI backend.

### Method `OpenAICodexClient.ask`

`ask(prompt: str, model: Optional[str] = None, *, run_options: Optional[CodexAgentRunOptions | dict[str, Any]] = None, use_tools: Optional[bool] = None, system_prompt: Optional[str] = None, parent_trace: Optional[Any] = None, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `model` | `Optional[str]` | `None` |  |
| `run_options` | `Optional[CodexAgentRunOptions \| dict[str, Any]]` | `None` |  |
| `use_tools` | `Optional[bool]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `parent_trace` | `Optional[Any]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AIMessage`

### Method `OpenAICodexClient.ask_stream`

`ask_stream(prompt: str, **kwargs: Any) -> AsyncIterator[str | AIMessage]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AsyncIterator[str | AIMessage]`

### Method `OpenAICodexClient.complete`

Return a plain-text Codex reply without forcing SDK initialization.

The base ``AbstractClient.complete()`` enters the SDK client before
calling ``ask()``. That is useful for HTTP SDK clients, but it defeats
this client's CLI fallback because ``__aenter__`` would import
``openai-codex`` even when ``backend="cli"``. ``ask()`` already owns
the backend-specific lifecycle, so this wrapper delegates directly.

`complete(prompt: str, *, model: Optional[str] = None, system_prompt: Optional[str] = None, max_tokens: Optional[int] = None, temperature: Optional[float] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `model` | `Optional[str]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `Optional[float]` | `None` |  |

Returns: `str`

### Method `OpenAICodexClient.resume`

`resume(session_id: str, user_input: str, state: dict[str, Any]) -> MessageResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_input` | `str` |  |  |
| `state` | `dict[str, Any]` |  |  |

Returns: `MessageResponse`

### Method `OpenAICodexClient.invoke`

`invoke(prompt: str, *, output_type: Optional[type] = None, structured_output: Optional[StructuredOutputConfig] = None, model: Optional[str] = None, system_prompt: Optional[str] = None, max_tokens: Optional[int] = None, temperature: float = 0.0, use_tools: bool = False, tools: Optional[list[Any]] = None) -> InvokeResult`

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
| `tools` | `Optional[list[Any]]` | `None` |  |

Returns: `InvokeResult`

### Method `OpenAICodexClient.batch_ask`

`batch_ask(requests: list[Any], **kwargs: Any) -> list[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requests` | `list[Any]` |  |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `list[Any]`

## Alias `OpenAIModel`

Re-exported from [`parrot.clients.openai.models.OpenAIModel`](API-Reference-parrot.clients.openai.models).

## Attribute `SandboxMode`

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.StructuredOutputConfig`](API-Reference-parrot.models).

## Alias `ToolCall`

Re-exported from [`parrot.models.basic.ToolCall`](API-Reference-parrot.models.basic).
