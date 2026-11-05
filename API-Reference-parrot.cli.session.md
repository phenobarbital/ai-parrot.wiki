# parrot.cli.session

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/cli/session.py)

Turn execution boundary for the ``parrot agent`` presenters (FEAT-573, spec §3 M5).

Only this module calls ``bot.ask`` / ``bot.ask_stream``. Both the inline REPL and
the Textual workspace consume the ``TurnEvent`` stream produced here.

## Alias `AfterToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.AfterToolCallEvent`](ref:parrot.core.events.lifecycle).

## Alias `BackendCapabilities`

Re-exported from [`parrot.cli.events.BackendCapabilities`](ref:parrot.cli.events).

## Alias `BeforeToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.BeforeToolCallEvent`](ref:parrot.core.events.lifecycle).

## Alias `ConversationTurn`

Re-exported from [`parrot.cli.commands.ConversationTurn`](ref:parrot.cli.commands).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](ref:parrot.models.outputs).

## Alias `TextDelta`

Re-exported from [`parrot.cli.events.TextDelta`](ref:parrot.cli.events).

## Alias `ToolCall`

Re-exported from [`parrot.models.basic.ToolCall`](ref:parrot.models.basic).

## Alias `ToolCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.ToolCallFailedEvent`](ref:parrot.core.events.lifecycle).

## Alias `ToolFailed`

Re-exported from [`parrot.cli.events.ToolFailed`](ref:parrot.cli.events).

## Alias `ToolFinished`

Re-exported from [`parrot.cli.events.ToolFinished`](ref:parrot.cli.events).

## Alias `ToolStarted`

Re-exported from [`parrot.cli.events.ToolStarted`](ref:parrot.cli.events).

## Alias `TurnCancelled`

Re-exported from [`parrot.cli.events.TurnCancelled`](ref:parrot.cli.events).

## Alias `TurnCompleted`

Re-exported from [`parrot.cli.events.TurnCompleted`](ref:parrot.cli.events).

## Alias `TurnEvent`

Re-exported from [`parrot.cli.events.TurnEvent`](ref:parrot.cli.events).

## Alias `TurnFailed`

Re-exported from [`parrot.cli.events.TurnFailed`](ref:parrot.cli.events).

## Class `TurnInProgressError`

Raised by :meth:`TurnRunner.run_turn` while another turn is active (one turn per session).

## Class `TurnRunner`

Run conversation turns against a bot-like backend and yield ``TurnEvent``s.

Identity kwargs are exactly those ``AgentREPL`` passes today (repl.py:212-218, :249-255):
``session_id``, ``user_id``, ``output_mode=OutputMode.TERMINAL``, ``permission_context``.
``user_id=None`` is omitted from the call.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot` | `Any` |  |  |
| `config` | `Any` |  |  |
| `capabilities` | `Optional[BackendCapabilities]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `history` | `List[ConversationTurn]` |  |
| `capabilities` | `BackendCapabilities` |  |
| `is_active` | `bool` |  |

### Method `TurnRunner.run_turn`

Yield TurnStarted, then TextDelta/Tool* events, then exactly one terminal event.

`run_turn(query: str) -> AsyncIterator[TurnEvent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |

Returns: `AsyncIterator[TurnEvent]`

### Method `TurnRunner.cancel`

Cancel the active turn's task; True if one was active.

Relies on ``self._active_task`` -- the caller's own task, captured by
``run_turn()`` via ``asyncio.current_task()`` -- so this only cancels
anything when the caller wraps turn-consumption in a dedicated task
(as the inline REPL's ``_turn_with_cancel`` and the TUI's
``action_cancel_turn`` both do). A caller that drives ``run_turn()``
directly on its own task (no wrapper) has nothing for this to cancel.

`cancel() -> bool`

Returns: `bool`

### Method `TurnRunner.load_history`

Resume: map ``bot.get_conversation_history(user_id, session_id)`` turns to CLI turns.

`load_history(session_id: str) -> List[ConversationTurn]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |

Returns: `List[ConversationTurn]`

### Method `TurnRunner.reset_session`

New session id (``/clear`` semantics, commands.py:228-230); clears history.

`reset_session() -> str`

Returns: `str`

### Method `TurnRunner.add_post_turn_hook`

Register a coroutine awaited after each COMPLETED turn.

The hook is awaited as ``hook(self, turn)`` — the ``TurnRunner`` itself
stands in for ``CommandContext`` here, since this module has no
presenter reference. A presenter implementing the richer
``CommandContext`` protocol (e.g. ``AgentREPL``, TASK-3407) should wrap
the hook to close over its own ``ctx`` before delegating registration
to :meth:`add_post_turn_hook`.

`add_post_turn_hook(hook: _RunnerPostTurnHook) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `hook` | `_RunnerPostTurnHook` |  |  |

## Alias `TurnStarted`

Re-exported from [`parrot.cli.events.TurnStarted`](ref:parrot.cli.events).

## Alias `get_global_registry`

Re-exported from [`parrot.core.events.lifecycle.get_global_registry`](ref:parrot.core.events.lifecycle).

## Alias `in_turn_scope`

Re-exported from [`parrot.core.events.lifecycle.turn_scope.in_turn_scope`](ref:parrot.core.events.lifecycle.turn_scope).

## Alias `save_session_pointer`

Re-exported from [`parrot.cli.modes.save_session_pointer`](ref:parrot.cli.modes).

## Alias `summarize_message_text`

Re-exported from [`parrot.cli.events.summarize_message_text`](ref:parrot.cli.events).

## Alias `turn_scope`

Re-exported from [`parrot.core.events.lifecycle.turn_scope.turn_scope`](ref:parrot.core.events.lifecycle.turn_scope).
