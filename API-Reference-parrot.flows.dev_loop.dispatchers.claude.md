# parrot.flows.dev_loop.dispatchers.claude

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/claude.py)

ClaudeCodeDispatcher — orchestration glue between AgentsFlow and Claude Code.

The dispatcher is the heart of FEAT-129. It is intentionally a *thin*
class: it owns the global concurrency cap, the Redis stream plumbing,
and the profile → run-options resolver, but delegates all SDK work to
:class:`parrot.clients.anthropic.claude_agent.ClaudeAgentClient` (FEAT-124) via
:class:`parrot.clients.factory.LLMFactory`.

Responsibilities (per spec §3 Module 2):

1. Resolve a :class:`ClaudeCodeDispatchProfile` into a populated
   :class:`ClaudeAgentRunOptions`, including programmatic ``agents=`` and
   the ``extra_args={"output-format":"json","json-schema":<path>}``
   structured-output flags.
2. Acquire a global :class:`asyncio.Semaphore` sized by
   ``CLAUDE_CODE_MAX_CONCURRENT_DISPATCHES``.
3. Iterate ``client.ask_stream(...)``, wrap each event in a
   :class:`DispatchEvent`, and ``XADD`` to
   ``flow:{run_id}:dispatch:{node_id}`` with an ``MAXLEN`` derived from
   ``stream_ttl_seconds``.
4. On final ``ResultMessage``, parse the concatenated assistant text as
   JSON and validate against ``output_model``. Raises
   :class:`DispatchOutputValidationError` on failure (carrying the raw
   payload for the audit log).
5. Defense-in-depth: refuse dispatch when ``cwd`` is not under
   ``WORKTREE_BASE_PATH`` (spec §7 R4).

## Alias `AfterClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.AfterClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events.client).

## Alias `ClaudeAgentRunOptions`

Re-exported from [`parrot.clients.anthropic.claude_agent.ClaudeAgentRunOptions`](API-Reference-parrot.clients.anthropic.claude_agent).

## Alias `ClaudeCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.ClaudeCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Class `ClaudeCodeDispatcher`

Thin orchestration class over :class:`ClaudeAgentClient`.

A single dispatcher instance is meant to be shared by every node in a
flow: it owns the global concurrency cap and the Redis connection.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_concurrent` | `int` |  | Cap on simultaneous in-flight dispatches. Sourced from ``conf.CLAUDE_CODE_MAX_CONCURRENT_DISPATCHES`` by the caller. |
| `redis_url` | `str` |  | Redis URL used for stream publication (``redis.asyncio.from_url``). |
| `stream_ttl_seconds` | `int` |  | Stream retention. Approximated as ``MAXLEN ~ floor(ttl_seconds / 60)`` so a 7-day TTL caps each stream around 10 080 entries. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `event_registry_resolver` | `Optional[Callable[[str], Optional[EventRegistry]]]` | The wired ``run_id -> EventRegistry`` lookup, if any.  Public so an owner that was handed ONE wired dispatcher can pass the same lookup on to dispatchers it did not build itself — the dev-agent pool's workers, which ``agent_builder.build_dispatcher`` constructs with no knowledge of the run. |

### Method `ClaudeCodeDispatcher.set_event_registry_resolver`

Wire a ``run_id -> EventRegistry`` lookup (FEAT-479 M6).

Called once by the owning :class:`DevLoopRunner` so harvested usage
can be emitted on the run's per-run registry (§2 Exactness).

`set_event_registry_resolver(resolver: Callable[[str], Optional[EventRegistry]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resolver` | `Callable[[str], Optional[EventRegistry]]` |  | A callable returning the live :class:`EventRegistry` for a given ``run_id``, or ``None`` if that run has no tracked registry. |

### Method `ClaudeCodeDispatcher.dispatch`

Dispatch a single Claude Code session and return its parsed output.

`dispatch(*, brief: BaseModel, profile: ClaudeCodeDispatchProfile, output_model: Type[T], run_id: str, node_id: str, cwd: str, session_host: Optional[SessionHost] = None, labels: Optional[DispatchLabels] = None) -> T`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  | A Pydantic model instance carrying the per-node input (e.g. ``BugBrief``, ``ResearchOutput``, ``QABrief``). Serialized to JSON in the prompt body. |
| `profile` | `ClaudeCodeDispatchProfile` |  | Declarative dispatch profile (subagent, allowed tools, permission mode, etc.). |
| `output_model` | `Type[T]` |  | Pydantic model the final ResultMessage payload must validate against. Returned as a typed instance. |
| `run_id` | `str` |  | The flow run id, used for the Redis stream key. |
| `node_id` | `str` |  | The flow node id, used for the Redis stream key. |
| `cwd` | `str` |  | Working directory for the Claude Code session. MUST be under ``conf.WORKTREE_BASE_PATH`` (defense in depth). |
| `session_host` | `Optional[SessionHost]` | `None` | Optional per-dispatch session host to fold published events into. |
| `labels` | `Optional[DispatchLabels]` | `None` | Optional identity of the work this dispatch is doing (FEAT-496) — task, seat, agent, model. Stamped onto every published payload; never affects control flow. |

Returns: `T` — An instance of ``output_model`` validated from the assistant's final JSON payload.

Raises:

- `DispatchExecutionError` — SDK failure or cwd safety violation.
- `DispatchOutputValidationError` — Final payload did not validate.

## Alias `ClientCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.ClientCallFailedEvent`](API-Reference-parrot.core.events.lifecycle.events.client).

## Alias `DispatchEvent`

Re-exported from [`parrot.flows.dev_loop.models.DispatchEvent`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DispatchExecutionError`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DispatchExecutionError`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `DispatchLabels`

Re-exported from [`parrot.flows.dev_loop.models.DispatchLabels`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DispatchOutputValidationError`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DispatchOutputValidationError`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `EventRegistry`

Re-exported from [`parrot.core.events.lifecycle.EventRegistry`](API-Reference-parrot.core.events.lifecycle).

## Alias `LLMFactory`

Re-exported from [`parrot.clients.factory.LLMFactory`](API-Reference-parrot.clients.factory).

## Alias `SessionHost`

Re-exported from [`parrot.flows.dev_loop.session_state.SessionHost`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `T`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.T`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `TEXT_MAX_CHARS`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.TEXT_MAX_CHARS`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Attribute `THINKING_THROTTLE_SECONDS`

## Alias `TraceContext`

Re-exported from [`parrot.core.events.lifecycle.TraceContext`](API-Reference-parrot.core.events.lifecycle).

## Alias `bind_labels`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.bind_labels`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `conf`

Re-exported from [`parrot.conf`](API-Reference-parrot).

## Alias `load_subagent_definition`

Re-exported from [`parrot.flows.dev_loop._subagent_defs.load_subagent_definition`](API-Reference-parrot.flows.dev_loop._subagent_defs).

## Alias `native_claude_sandbox`

Re-exported from [`parrot.flows.dev_loop.native_claude_sandbox`](API-Reference-parrot.flows.dev_loop).

## Alias `normalize_payload`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.normalize_payload`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `summarize_tool_input`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.summarize_tool_input`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `usage_attribution`

Re-exported from [`parrot.observability.context.usage_attribution`](API-Reference-parrot.observability.context).

## Alias `worktree_environment`

Re-exported from [`parrot.flows.dev_loop.worktree_environment`](API-Reference-parrot.flows.dev_loop).
