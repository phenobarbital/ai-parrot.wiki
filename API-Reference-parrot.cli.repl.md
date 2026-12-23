# parrot.cli.repl

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/cli/repl.py)

REPL engine for the AI-Parrot agent CLI.

Provides ``AgentREPL`` — a ``prompt_toolkit``-based async read-eval-print loop
that consumes ``TurnRunner`` events (``parrot.cli.session``) and renders them
through ``ResponseRenderer``. The REPL never calls the bot's ask methods
directly — the ``TurnRunner`` is the sole turn-execution boundary (spec §3 M5).

Also exports ``REPLConfig`` — a Pydantic v2 model holding session configuration.

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Class `AgentREPL`

Interactive REPL for agent conversation, driven by a ``TurnRunner``.

Uses ``prompt_toolkit.PromptSession.prompt_async()`` for async input
with history, tab completion, and keybindings, bracketed by the shared
``LiveRegion.modal()`` so the composer never collides with in-progress
streaming output.  Uses ``ResponseRenderer`` for Rich-based output.
Dispatches slash commands via ``SlashCommandDispatcher`` and forwards
remaining input to the ``TurnRunner``. Implements the structural
``CommandContext`` protocol (``parrot.cli.commands.CommandContext``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot` | `Any` |  | The configured ``AbstractBot`` to converse with, or a duck-typed proxy (``_ServerBotProxy``, ``loaders.py``) exposing the same ``ask``/``ask_stream``/``get_conversation_history`` surface -- typed ``Any`` to match ``TurnRunner``'s own ``bot: Any`` (session.py), which this REPL always forwards ``bot`` to. |
| `config` | `REPLConfig` |  | REPL session configuration. |
| `renderer` | `ResponseRenderer` |  | Response renderer for terminal output. |
| `runner` | `Optional[TurnRunner]` | `None` | Turn execution boundary. Defaults to ``TurnRunner(bot, config)``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `bot` |  | The ``AbstractBot`` instance being conversed with. |
| `config` |  | Session configuration. |
| `renderer` |  | Rich-based response renderer. |
| `dispatcher` |  | Slash command dispatcher. |
| `runner` | `TurnRunner` | The ``TurnRunner`` that owns turn execution and history. |
| `console` |  | Shared, process-wide Rich Console for direct output. |
| `history` | `List[ConversationTurn]` | Display/export history — owned by the runner (read-only alias). |

### Method `AgentREPL.add_post_turn_hook`

Register a coroutine awaited after each completed turn (agentd uses this; AC15).

``TurnRunner.add_post_turn_hook`` awaits registered hooks as
``hook(runner, turn)`` (``session.py`` — the runner has no presenter
reference of its own). Wrap here so hooks registered through the REPL
observe the richer ``CommandContext`` surface (``self``) instead of
the bare ``TurnRunner``.

`add_post_turn_hook(hook: PostTurnHook) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `hook` | `PostTurnHook` |  | Coroutine function called as ``hook(ctx, turn)``. |

### Method `AgentREPL.suspend`

Release the terminal to a foreign prompt (HITL/device code) — ``LiveRegion.modal()``.

`suspend() -> ContextManager[None]`

Returns: `ContextManager[None]`

### Method `AgentREPL.run`

Run the REPL loop until the user exits.

Creates a ``PromptSession`` with history and slash-command tab
completion, then loops reading input and dispatching to either the
slash command handler or the agent. Every prompt is bracketed by
``self.renderer.region.modal()`` so streaming output pauses cleanly
while the user types.

``Ctrl+D`` (EOF) exits cleanly.  ``Ctrl+C`` at the prompt is caught
and a hint is printed.  ``Ctrl+C`` during an agent turn cancels the
in-progress turn via ``self.runner.cancel()`` and returns to the
prompt (spec AC18).

`run() -> None`

Raises:

- `SystemExit` — When the user types ``/quit`` or ``/exit``.

### Method `AgentREPL.send`

Send a query (batch) and return the full response; history is recorded by the runner.

`send(query: str) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The user's input string. |

Returns: `AIMessage` — The ``AIMessage`` response from the agent.

### Method `AgentREPL.send_stream`

Send a query and render the streamed response (start/chunk/end on the renderer).

`send_stream(query: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The user's input string. |

### Method `AgentREPL.run_batch`

Non-TTY mode: one turn per non-empty line, slash commands allowed, plain output.

`run_batch(lines: Iterable[str]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `lines` | `Iterable[str]` |  | Input lines (e.g. from stdin when piped). |

Returns: `int` — ``0`` on success, ``1`` if any turn ended in ``TurnFailed``.

### Method `AgentREPL.register_command`

Register a custom slash command with the dispatcher.

`register_command(cmd: SlashCommand) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cmd` | `SlashCommand` |  | A ``SlashCommand`` instance to register. |

## Alias `ConversationTurn`

Re-exported from [`parrot.cli.commands.ConversationTurn`](API-Reference-parrot.cli.commands).

## Alias `PostTurnHook`

Re-exported from [`parrot.cli.events.PostTurnHook`](API-Reference-parrot.cli.events).

## Class `REPLConfig`

Configuration for an agent REPL session.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | The name of the agent being conversed with. |
| `streaming` | `bool` | `True` | Whether to use streaming token delivery (default True). |
| `server_url` | `Optional[str]` | `None` | Optional server URL for server-mode proxy. |
| `session_id` | `str` |  | Unique session identifier (auto-generated if not provided). |
| `user_id` | `Optional[str]` | `'cli-user'` | User identifier sent with each request. ``None`` in server mode when the caller does not wish to thread an identity (spec Q8). |
| `permission_context` | `Optional[Any]` | `None` | Optional FEAT-264/266 permission context (a ``parrot.auth.permission.PermissionContext``) threaded into the bot's ask methods (via ``TurnRunner``) so the credential broker seam (``ToolManager`` → ``AbstractTool``) sees ``channel``/``user_id`` for per-user resolvers like the O365 device-code flow. Typed as ``Any`` (not the concrete dataclass) to avoid forcing pydantic to resolve ``PermissionContext``'s own TYPE_CHECKING-only forward refs at schema-build time. ``None`` by default — agents that don't declare broker-backed credentials are completely unaffected. |
| `ui_mode` | `UIMode` | `UIMode.AUTO` | Requested presentation mode (``AUTO``/``INLINE``/``TUI``). |
| `resume_session_id` | `Optional[str]` | `None` | Optional session id to resume history from at start. |
| `server_token` | `Optional[str]` | `None` | Optional bearer token for server-proxy mode. |
| `history_enabled` | `bool` | `True` | Whether composer input persists via ``FileHistory``. |
| `login_user_id` | `Optional[str]` | `None` | Navigator login identity, when a login is active. |

## Alias `ResponseRenderer`

Re-exported from [`parrot.cli.renderer.ResponseRenderer`](API-Reference-parrot.cli.renderer).

## Alias `SlashCommand`

Re-exported from [`parrot.cli.commands.SlashCommand`](API-Reference-parrot.cli.commands).

## Alias `SlashCommandDispatcher`

Re-exported from [`parrot.cli.commands.SlashCommandDispatcher`](API-Reference-parrot.cli.commands).

## Alias `TextDelta`

Re-exported from [`parrot.cli.events.TextDelta`](API-Reference-parrot.cli.events).

## Alias `ToolCall`

Re-exported from [`parrot.models.basic.ToolCall`](API-Reference-parrot.models.basic).

## Alias `TurnCompleted`

Re-exported from [`parrot.cli.events.TurnCompleted`](API-Reference-parrot.cli.events).

## Alias `TurnFailed`

Re-exported from [`parrot.cli.events.TurnFailed`](API-Reference-parrot.cli.events).

## Alias `TurnRunner`

Re-exported from [`parrot.cli.session.TurnRunner`](API-Reference-parrot.cli.session).

## Alias `TurnStarted`

Re-exported from [`parrot.cli.events.TurnStarted`](API-Reference-parrot.cli.events).

## Alias `UIMode`

Re-exported from [`parrot.cli.modes.UIMode`](API-Reference-parrot.cli.modes).

## Alias `get_console`

Re-exported from [`parrot.cli.console.get_console`](API-Reference-parrot.cli.console).

## Alias `history_path`

Re-exported from [`parrot.cli.modes.history_path`](API-Reference-parrot.cli.modes).
