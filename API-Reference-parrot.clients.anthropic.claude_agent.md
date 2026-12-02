# parrot.clients.anthropic.claude_agent

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-client-anthropic/src/parrot/clients/anthropic/claude_agent.py)

ClaudeAgentClient — dispatch tasks to Claude Code agents via the agent SDK.

This module exposes :class:`ClaudeAgentClient`, an
:class:`AbstractClient` subclass that drives Anthropic's
``claude-agent-sdk`` (which itself wraps the bundled ``claude`` CLI) so
ai-parrot Agents can delegate file-aware, bash-capable, tool-using work
to a Claude Code sub-agent.

Highlights:

* The ``claude_agent_sdk`` import is **strictly lazy** — performed inside
  every method that needs it. ``import parrot.clients.anthropic.claude_agent`` is
  therefore safe even when the optional ``ai-parrot[claude-agent]`` extra
  is not installed; the failure surfaces only when the user actually
  calls a method (with a clear ``ImportError``).

* ``ask`` runs a one-shot ``query()``, collects the entire SDK message
  stream, and renders an :class:`AIMessage` via
  :py:meth:`AIMessageFactory.from_claude_agent`.

* ``ask_stream`` yields :class:`TextBlock` text incrementally as each
  ``AssistantMessage`` arrives.

* ``invoke`` produces a stateless structured-output extraction by
  embedding the JSON schema of ``output_type`` directly in the prompt and
  parsing the assistant's text response. The agent SDK has no native
  ``response_format`` parameter equivalent to OpenAI's, so we follow the
  ``AnthropicClient.invoke`` schema-in-prompt pattern.

* ``resume`` continues a conversation by passing
  ``ClaudeAgentOptions.resume = session_id`` to ``query()``.

* Methods that the upstream SDK does not support (``batch_ask``,
  ``ask_to_image``, the analytic helpers) raise ``NotImplementedError``
  with a redirect message pointing at :class:`AnthropicClient`.

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `AIMessageFactory`

Re-exported from [`parrot.models.AIMessageFactory`](API-Reference-parrot.models).

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Attribute `AgentsMapping`

## Class `ClaudeAgentClient`

Dispatch tasks to a Claude Code agent via ``claude-agent-sdk``.

This client wraps the bundled ``claude`` CLI as a subprocess and is
intended for ai-parrot Agents that need to delegate file-aware,
bash-capable, tool-using work to a Claude Code sub-agent.

Authentication is delegated to the CLI. When this process runs inside a
logged-in Claude Code session (an SDD flow, a local MCP server such as
bookstore or pageindex), that session's auth is preferred: the spawned
CLI gets ``ANTHROPIC_API_KEY=""`` so an API key that merely happens to be
in the environment is not billed. Outside a session, or with
``prefer_session_auth=False`` / ``PARROT_CLAUDE_AGENT_PREFER_SESSION=0``,
the CLI picks up ``ANTHROPIC_API_KEY`` as usual. An ``ANTHROPIC_API_KEY``
passed explicitly in ``run_options.env`` always wins.

Methods that have no SDK equivalent (``batch_ask``, ``ask_to_image``,
the analytic helpers) raise ``NotImplementedError`` with a redirect to
:class:`AnthropicClient`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cli_path` | `Optional[str]` | `None` | Optional override for the bundled ``claude`` CLI binary. |
| `cwd` | `Optional[str]` | `None` | Optional default working directory for every run. |
| `permission_mode` | `Optional[str]` | `None` | Optional default permission mode (``"default"``, ``"acceptEdits"``, ``"plan"``, ``"bypassPermissions"``). |
| `run_options` | `Optional[ClaudeAgentRunOptions]` | `None` | Optional default :class:`ClaudeAgentRunOptions` applied to every call. Per-call overrides are still honoured. |
| `prefer_session_auth` | `Optional[bool]` | `None` | Prefer a detected Claude Code session's auth over ``ANTHROPIC_API_KEY``. ``None`` reads ``PARROT_CLAUDE_AGENT_PREFER_SESSION`` (default on). |
| `**kwargs` | `Any` | `{}` | Forwarded to :class:`AbstractClient`. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `client_type` | `str` |  |
| `client_name` | `str` |  |
| `provider_keys` | `tuple[str, ...]` |  |
| `models` | `type[Enum]` |  |
| `use_session` | `bool` |  |
| `base_headers` | `Dict[str, str]` |  |
| `prefer_session_auth` | `bool` |  |
| `default_run_options` | `ClaudeAgentRunOptions` |  |

### Method `ClaudeAgentClient.get_client`

Return a fresh ``ClaudeSDKClient`` instance.

``ClaudeSDKClient`` is a stateful object (it can ``connect()`` to
the CLI subprocess and exchange messages over its lifetime). One
instance per event loop is built and cached by the inherited
``_ensure_client()`` machinery.

`get_client() -> Any`

Returns: `Any`

Raises:

- `ImportError` — When ``claude_agent_sdk`` is not installed.

### Method `ClaudeAgentClient.ask`

Dispatch ``prompt`` to a Claude Code agent and return an AIMessage.

The full SDK message stream is collected first, then converted via
:py:meth:`AIMessageFactory.from_claude_agent`. ``max_tokens`` and
``temperature`` are accepted for ``AbstractClient`` compatibility but
are not propagated to the agent SDK (which has no equivalent on the
``ClaudeAgentOptions`` surface). ``tools`` (the inline per-call tool
list) is likewise not consumed — FEAT-434's bridge exposes the
agent's registered ``ToolManager`` tools instead, governed by
``run_options.expose_parrot_tools``, not this argument.

`ask(prompt: str, model: Optional[Union[str, Any]] = None, max_tokens: Optional[int] = None, temperature: float = 0.7, files: Optional[List[Any]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, structured_output: Any = None, tools: Optional[List[Dict[str, Any]]] = None, use_tools: Optional[bool] = None, deep_research: bool = False, background: bool = False, lazy_loading: bool = False, *, run_options: Optional[ClaudeAgentRunOptions] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | User prompt to send to the agent. |
| `model` | `Optional[Union[str, Any]]` | `None` | Optional model override. |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `float` | `0.7` |  |
| `files` | `Optional[List[Any]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` | Accepted for ``AbstractClient`` compatibility (FEAT-524) but NOT replayed: the Claude Code CLI keeps its own server-side conversation, resumed via ``--resume``, so re-sending ai-parrot's history would duplicate every turn. |
| `structured_output` | `Any` | `None` | Optional pre-parsed structured payload to replace the assistant text in the returned ``AIMessage``. |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `use_tools` | `Optional[bool]` | `None` | FEAT-434 — ``False`` disables bridging the agent's registered tools to the sub-agent for this call only. ``None`` (default) or ``True`` leave ``run_options.expose_parrot_tools`` in charge (default ``True`` — automatic exposure). |
| `deep_research` | `bool` | `False` |  |
| `background` | `bool` | `False` |  |
| `lazy_loading` | `bool` | `False` |  |
| `run_options` | `Optional[ClaudeAgentRunOptions]` | `None` | Optional :class:`ClaudeAgentRunOptions` for this call. |

Returns: `AIMessage` — A populated :class:`AIMessage` with ``provider="claude-agent"``.

Raises:

- `ImportError` — When ``claude_agent_sdk`` is not installed.

### Method `ClaudeAgentClient.stream_messages`

Yield raw Claude Agent SDK messages as they arrive.

Unlike :meth:`ask_stream` (which yields only ``TextBlock`` text
strings for end-user UIs), this yields every SDK message object
the agent loop produces — ``AssistantMessage`` with full
content blocks (``TextBlock`` / ``ToolUseBlock`` /
``ToolResultBlock``), plus ``UserMessage``, ``SystemMessage``,
and the terminal ``ResultMessage``. Callers that need to
inspect message structure (e.g.
:class:`parrot.flows.dev_loop.dispatchers.ClaudeCodeDispatcher`,
which publishes per-event Redis envelopes and parses the final
JSON payload) consume this generator without buffering.

`stream_messages(prompt: str, *, run_options: Optional[ClaudeAgentRunOptions] = None, model: Optional[str] = None, system_prompt: Optional[str] = None, session_id: Optional[str] = None) -> AsyncIterator[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | User prompt to send to the agent. |
| `run_options` | `Optional[ClaudeAgentRunOptions]` | `None` | Optional :class:`ClaudeAgentRunOptions` for this call (cwd, agents, allowed_tools, permission_mode, ...). |
| `model` | `Optional[str]` | `None` | Optional model override. |
| `system_prompt` | `Optional[str]` | `None` | Optional system-prompt override. |
| `session_id` | `Optional[str]` | `None` | Optional session id for replay/resume. |

Returns: `AsyncIterator[Any]`

Raises:

- `ImportError` — When ``claude_agent_sdk`` is not installed.

### Method `ClaudeAgentClient.ask_stream`

Yield the agent's text output incrementally as ``TextBlock``s arrive.

The agent SDK does not expose a token-by-token streaming primitive
equivalent to Anthropic's ``messages.stream``; instead we yield each
``TextBlock.text`` payload as soon as the corresponding
``AssistantMessage`` is received.

After all text chunks are yielded, yields a final
:class:`~parrot.models.responses.AIMessage` with full metadata via
:py:meth:`AIMessageFactory.from_claude_agent`.

Tool-use blocks are not yielded (they have no user-facing text); the
full tool-call list is recoverable via ``ask`` if needed.

``tools`` (the inline per-call tool list) is not consumed —
FEAT-434's bridge exposes the agent's registered ``ToolManager``
tools instead, governed by ``run_options.expose_parrot_tools``.

`ask_stream(prompt: str, model: Optional[str] = None, max_tokens: Optional[int] = None, temperature: float = 0.7, files: Optional[List[Any]] = None, system_prompt: Optional[str] = None, history: Optional[Sequence[HistoryMessage]] = None, tools: Optional[List[Dict[str, Any]]] = None, deep_research: bool = False, agent_config: Optional[Dict[str, Any]] = None, lazy_loading: bool = False, *, run_options: Optional[ClaudeAgentRunOptions] = None) -> AsyncIterator[Union[str, AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | User prompt to send to the agent. |
| `model` | `Optional[str]` | `None` | Optional model override. |
| `max_tokens` | `Optional[int]` | `None` |  |
| `temperature` | `float` | `0.7` |  |
| `files` | `Optional[List[Any]]` | `None` |  |
| `system_prompt` | `Optional[str]` | `None` |  |
| `history` | `Optional[Sequence[HistoryMessage]]` | `None` | Accepted for compatibility, not replayed — see ``ask``. |
| `tools` | `Optional[List[Dict[str, Any]]]` | `None` |  |
| `deep_research` | `bool` | `False` |  |
| `agent_config` | `Optional[Dict[str, Any]]` | `None` |  |
| `lazy_loading` | `bool` | `False` |  |
| `run_options` | `Optional[ClaudeAgentRunOptions]` | `None` | Optional :class:`ClaudeAgentRunOptions` for this call. |

Returns: `AsyncIterator[Union[str, AIMessage]]`

Raises:

- `ImportError` — When ``claude_agent_sdk`` is not installed.

### Method `ClaudeAgentClient.resume`

Continue a previous Claude Code agent session.

Wraps ``query()`` with ``ClaudeAgentOptions.resume = session_id`` so
the agent picks up where it left off.

`resume(session_id: str, user_input: str, state: Optional[Dict[str, Any]] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | The session id returned by a previous ``ask`` / ``ask_stream`` run (typically read from ``AIMessage.session_id``). |
| `user_input` | `str` |  | The new user message to inject into the resumed run. |
| `state` | `Optional[Dict[str, Any]]` | `None` | Optional caller-managed state. Currently unused — accepted for ``AbstractClient`` compatibility. |

Returns: `AIMessage` — A populated :class:`AIMessage` with ``provider="claude-agent"``.

### Method `ClaudeAgentClient.invoke`

Stateless structured-output extraction.

The agent SDK has no native structured-output primitive analogous to
OpenAI's ``response_format``. We follow the
:py:meth:`AnthropicClient.invoke` pattern: embed the JSON schema of
``output_type`` directly in the prompt, parse the assistant's text
response, and return an :class:`InvokeResult`.

``invoke`` runs with ``permission_mode="plan"`` by default (no file
writes), in line with the spec's "decide during implementation"
guidance — extraction tasks should not mutate the filesystem.
Callers can override via ``run_options.permission_mode``.

`invoke(prompt: str, *, output_type: Optional[type] = None, structured_output: Any = None, model: Optional[str] = None, system_prompt: Optional[str] = None, max_tokens: Optional[int] = None, temperature: float = 0.0, use_tools: bool = False, tools: Optional[list] = None, run_options: Optional[ClaudeAgentRunOptions] = None) -> InvokeResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The user prompt. |
| `output_type` | `Optional[type]` | `None` | Pydantic model class or dataclass to parse into. |
| `structured_output` | `Any` | `None` | Pre-parsed payload, takes precedence. |
| `model` | `Optional[str]` | `None` | Override model. Falls back to an explicitly selected ``self.model``, then ``_lightweight_model``. |
| `system_prompt` | `Optional[str]` | `None` | Override the agent's system prompt. |
| `max_tokens` | `Optional[int]` | `None` | Accepted for parity; not propagated. |
| `temperature` | `float` | `0.0` | Accepted for parity; not propagated. |
| `use_tools` | `bool` | `False` | FEAT-434 — mirrors its existing default (``False``): bridging the agent's registered tools to the sub-agent for this stateless extraction call is opt-in. Pass ``True`` to bridge them; ``run_options.expose_parrot_tools`` is honoured either way. |
| `tools` | `Optional[list]` | `None` | Accepted for parity; ignored — FEAT-434's bridge exposes the agent's registered ``ToolManager`` tools instead, not this inline list. |
| `run_options` | `Optional[ClaudeAgentRunOptions]` | `None` | Optional :class:`ClaudeAgentRunOptions` for this call. |

Returns: `InvokeResult` — class:`InvokeResult` with ``output``, ``output_type``, ``model``, ``usage`` and ``raw_response``.

Raises:

- `InvokeError` — If the agent fails or its output cannot be parsed
into ``output_type``.

### Method `ClaudeAgentClient.batch_ask`

Always raises — the agent SDK has no batch primitive.

Use :class:`AnthropicClient` for the Messages Batches API.

`batch_ask(requests: List[Any], **kwargs: Any) -> List[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requests` | `List[Any]` |  |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `List[Any]`

### Method `ClaudeAgentClient.ask_to_image`

`ask_to_image(*args: Any, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AIMessage`

### Method `ClaudeAgentClient.summarize_text`

`summarize_text(*args: Any, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AIMessage`

### Method `ClaudeAgentClient.translate_text`

`translate_text(*args: Any, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AIMessage`

### Method `ClaudeAgentClient.analyze_sentiment`

`analyze_sentiment(*args: Any, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AIMessage`

### Method `ClaudeAgentClient.analyze_product_review`

`analyze_product_review(*args: Any, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AIMessage`

### Method `ClaudeAgentClient.extract_key_points`

`extract_key_points(*args: Any, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AIMessage`

## Class `ClaudeAgentRunOptions`

Run-time options forwarded to ``claude_agent_sdk.ClaudeAgentOptions``.

The agent SDK exposes a fairly large dataclass (``ClaudeAgentOptions``)
with about 30 fields. We surface only the subset that is meaningful for
typical ai-parrot agent dispatch scenarios — file/bash agents, tool
whitelisting, working-directory pinning, model selection. Unknown
options can still be passed by callers via the ``extra_options`` mapping.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `allowed_tools` | `Optional[List[str]]` | `None` | Whitelist of CC tools (``Read``, ``Write``, ``Bash``, ``Edit``, …). When set, every tool not in this list is forbidden. |
| `disallowed_tools` | `Optional[List[str]]` | `None` | Tools that must never be used during this run. |
| `permission_mode` | `Optional[str]` | `None` | One of ``default`` / ``acceptEdits`` / ``plan`` / ``bypassPermissions`` (see the SDK for the exhaustive list). The spec recommends ``"default"`` as the safest library default. |
| `cwd` | `Optional[str]` | `None` | Working directory the agent should operate from. |
| `cli_path` | `Optional[str]` | `None` | Override the bundled ``claude`` CLI binary location. |
| `system_prompt` | `Optional[str]` | `None` | Override the agent's system prompt. |
| `max_turns` | `Optional[int]` | `None` | Hard cap on agent reasoning turns. |
| `max_budget_usd` | `Optional[float]` | `None` | Hard cap on total spend for the run. |
| `model` | `Optional[str]` | `None` | Model id passed to the SDK (e.g. ``claude-sonnet-4-6``). |
| `fallback_model` | `Optional[str]` | `None` | Model id used if the primary model is unavailable. |
| `add_dirs` | `Optional[List[str]]` | `None` | Extra directories the agent is permitted to access. |
| `env` | `Optional[Dict[str, str]]` | `None` | Extra environment variables for the spawned CLI. |
| `extra_options` | `Dict[str, Any]` |  | Escape hatch — keys forwarded to ``ClaudeAgentOptions`` verbatim. Use sparingly; prefer adding fields here. |
| `agents` | `Optional[AgentsMapping]` | `None` | Programmatic subagent definitions, forwarded as ClaudeAgentOptions.agents. Keys are subagent names (e.g. 'sdd-worker') and values are claude_agent_sdk AgentDefinition objects. The runtime annotation falls back to Dict[str, Any] so this module stays importable without the [claude-agent] extra. |
| `setting_sources` | `Optional[List[Literal['user', 'project', 'local']]]` | `None` | Source folders the SDK should load .claude/agents/ definitions from. Forwarded as ClaudeAgentOptions.setting_sources. |
| `strict_mcp_config` | `Optional[bool]` | `None` | When True, only MCP servers explicitly passed via ClaudeAgentOptions.mcp_servers are used — claude.ai account connectors and filesystem .mcp.json are ignored. Essential for headless/server dispatches so the spawned CLI does not attempt interactive connector/OAuth setup. Forwarded as ClaudeAgentOptions.strict_mcp_config. |
| `extra_args` | `Optional[Dict[str, Optional[str]]]` | `None` | Arbitrary CLI flags forwarded to the underlying claude CLI via ClaudeAgentOptions.extra_args. Values may be None for boolean flags (e.g. {'verbose': None}) or strings for valued flags (e.g. {'output-format': 'json'}). |
| `mcp_servers` | `dict[str, Any] \| None` | `None` | FEAT-434: Explicit MCP server configs forwarded as ClaudeAgentOptions.mcp_servers. The bridge merges its generated 'parrot' server into this mapping rather than replacing it, so a caller-supplied server survives. |
| `expose_parrot_tools` | `bool` | `True` | FEAT-434: Whether to bridge the agent's ToolManager tools to the sub-agent as an in-process SDK-MCP server. |
| `max_exposed_tools` | `int` | `15` | FEAT-434: Narrowing budget — at most this many ranked tools are handed over. Default matches ToolManager.search_tools()'s existing `limit` default. Not yet consumed (TASK-2289 adds the ranking/narrowing call); this task always exposes the full registered tool set. |
| `tool_timeout` | `float \| None` | `None` | FEAT-434: Per-bridged-call timeout in seconds, forwarded to ClaudeAgentToolBridge. On expiry a recoverable error result is returned; the turn is never aborted. None = no per-call cap. |

## Alias `ClaudeModel`

Re-exported from [`parrot.clients.anthropic.models.ClaudeModel`](API-Reference-parrot.clients.anthropic.models).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Alias `InvokeError`

Re-exported from [`parrot.exceptions.InvokeError`](API-Reference-parrot.exceptions).

## Alias `InvokeResult`

Re-exported from [`parrot.models.responses.InvokeResult`](API-Reference-parrot.models.responses).

## Attribute `PREFER_SESSION_ENV`

## Alias `current_session_id`

Re-exported from [`parrot.observability.context.current_session_id`](API-Reference-parrot.observability.context).

## Alias `current_user_id`

Re-exported from [`parrot.observability.context.current_user_id`](API-Reference-parrot.observability.context).

## Function `detect_claude_code_session`

Return ``True`` when running inside a Claude Code session with its own auth.

Two conditions must hold: a Claude Code session marker is present in the
environment (the CLI sets them for every child process, MCP servers
included), and that session has a non-API-key credential the spawned CLI
can reuse — an OAuth token / Vertex / Bedrock env switch, or the
``.credentials.json`` login file. On macOS the login lives in the Keychain,
so the session marker alone is trusted there.

`detect_claude_code_session() -> bool`

Returns: `bool` — Whether the session's own auth should be preferred over the API key.
