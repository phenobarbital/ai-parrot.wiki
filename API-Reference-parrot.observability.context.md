# parrot.observability.context

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/observability/context.py)

Agent-identity and user-context ContextVars for observability.

FEAT-228 TASK-1499. Provides task-local carriers that the bot sets around
each public invocation and the LLM client reads when building its lifecycle
events. Because ``ContextVar`` values are copied into tasks spawned via
``asyncio.create_task``, any LLM client call made within the invocation
observes the correct values. Nested invocations push/pop their own
tokens, so an inner agent's calls are attributed to the inner agent and the
outer values are restored on exit.

Stdlib only — no third-party dependency.

## Function `agent_identity`

Bind *name* as the active agent for the duration of the block.

Uses a token-based ``set()`` / ``reset()`` so nested invocations restore
the prior value rather than resetting to ``None``.

Example::

    with agent_identity("porygon"):
        # current_agent_name.get() == "porygon"
        with agent_identity("inner"):
            # current_agent_name.get() == "inner"
        # current_agent_name.get() == "porygon" (restored)
    # current_agent_name.get() is None (restored)

`agent_identity(name: Optional[str]) -> Iterator[None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `Optional[str]` |  | The ``AbstractBot.name`` of the invoking agent.  ``None`` is accepted for call-sites that do not have an agent in scope; the prior value is still restored correctly on exit. |

Returns: `Iterator[None]`

## Attribute `current_agent_name`

Type: `ContextVar[Optional[str]]`

## Attribute `current_memory_key_id`

Type: `ContextVar[Optional[str]]`

## Attribute `current_run_id`

Type: `ContextVar[Optional[str]]`

## Attribute `current_seat`

Type: `ContextVar[Optional[str]]`

## Attribute `current_session_id`

Type: `ContextVar[Optional[str]]`

## Attribute `current_tenant`

Type: `ContextVar[Optional[str]]`

## Attribute `current_user_id`

Type: `ContextVar[Optional[str]]`

## Function `invocation_context`

Bind agent name, user_id, session_id and memory_key_id for the block.

Uses token-based ``set()`` / ``reset()`` on all four ContextVars so
nested invocations restore the prior values correctly on exit.

Example::

    with invocation_context("porygon", user_id="u-42", session_id="s-7",
                            memory_key_id="porygon"):
        # current_agent_name.get() == "porygon"
        # current_user_id.get() == "u-42"
        # current_session_id.get() == "s-7"
        # current_memory_key_id.get() == "porygon"
    # all four restored to their prior values

`invocation_context(agent_name: Optional[str], user_id: Optional[str] = None, session_id: Optional[str] = None, memory_key_id: Optional[str] = None) -> Iterator[None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `Optional[str]` |  | The ``AbstractBot.name`` of the invoking agent. |
| `user_id` | `Optional[str]` | `None` | The user identifier from the invocation scope. |
| `session_id` | `Optional[str]` | `None` | The session identifier from the invocation scope. |
| `memory_key_id` | `Optional[str]` | `None` | The bot's ``memory_key_id`` (FEAT-525). Callers should pass this only after ``user_id``/``session_id`` have already been defaulted. |

Returns: `Iterator[None]`

## Function `usage_attribution`

Bind run/seat and optionally full SDD attribution for events emitted inside this block.

Uses token-based ``set()`` / ``reset()`` so nested blocks restore the
prior values rather than clearing them.

Example::

    with usage_attribution("run-abc123", "development.w1"):
        ...  # AfterClientCallEvents emitted here carry this attribution

`usage_attribution(run_id: Optional[str], seat: Optional[str] = None, attribution: Optional[UsageAttribution] = None) -> Iterator[None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `Optional[str]` |  | The dev-loop / dev-flow run identifier. |
| `seat` | `Optional[str]` | `None` | The accounting seat — a node id (``"qa"``) or a pool worker id (``"development.w1"``). Deliberately a free string, not a ``NodeId``. |
| `attribution` | `Optional[UsageAttribution]` | `None` | Immutable SDD identity to bind. When ``None``, preserves an attribution bound by an outer scope. |

Returns: `Iterator[None]`
