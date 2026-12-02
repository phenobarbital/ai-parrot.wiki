# parrot.cli.agent_repl

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/cli/agent_repl.py)

Click command entry point for the AI-Parrot agent REPL.

Provides the ``parrot agent`` subcommand. Resolves the agent (standalone or
server mode), resolves the presentation mode (``--ui``/TTY state/``TERM``),
builds ``REPLConfig`` and a ``TurnRunner``, and launches either the inline
REPL (interactive or batch) or the full-screen Textual workspace.

The function name must be ``agent`` to match the LazyGroup key:
``cli._lazy_commands = {..., "agent": "parrot.cli.agent_repl"}``.
``LazyGroup.get_command()`` uses ``getattr(mod, cmd_name)`` — i.e.
``getattr(module, "agent")``.

## Alias `AgentLoadError`

Re-exported from [`parrot.cli.loaders.AgentLoadError`](API-Reference-parrot.cli.loaders).

## Alias `AgentREPL`

Re-exported from [`parrot.cli.repl.AgentREPL`](API-Reference-parrot.cli.repl).

## Alias `CliPrincipalResolver`

Re-exported from [`parrot.cli.principal.CliPrincipalResolver`](API-Reference-parrot.cli.principal).

## Alias `LoginFileError`

Re-exported from [`parrot.cli.login.LoginFileError`](API-Reference-parrot.cli.login).

## Alias `LoginStore`

Re-exported from [`parrot.cli.login.LoginStore`](API-Reference-parrot.cli.login).

## Alias `REPLConfig`

Re-exported from [`parrot.cli.repl.REPLConfig`](API-Reference-parrot.cli.repl).

## Alias `ResponseRenderer`

Re-exported from [`parrot.cli.renderer.ResponseRenderer`](API-Reference-parrot.cli.renderer).

## Alias `ServerAgentProxy`

Re-exported from [`parrot.cli.loaders.ServerAgentProxy`](API-Reference-parrot.cli.loaders).

## Alias `ServerConnectionsClient`

Re-exported from [`parrot.auth.oauth2.remote_client.ServerConnectionsClient`](API-Reference-parrot.auth.oauth2.remote_client).

## Alias `StandaloneAgentLoader`

Re-exported from [`parrot.cli.loaders.StandaloneAgentLoader`](API-Reference-parrot.cli.loaders).

## Alias `TurnRunner`

Re-exported from [`parrot.cli.session.TurnRunner`](API-Reference-parrot.cli.session).

## Alias `UIMode`

Re-exported from [`parrot.cli.modes.UIMode`](API-Reference-parrot.cli.modes).

## Alias `UIModeError`

Re-exported from [`parrot.cli.modes.UIModeError`](API-Reference-parrot.cli.modes).

## Function `agent`

Interactive workspace / console for AI-Parrot agents.

Loads the named agent (or prompts for selection) and drops into either
the full-screen Textual workspace or the classic inline console.
Supports both standalone mode (default) and server-proxy mode
(``--server URL``).

`agent(name: Optional[str], list_agents: bool, server: Optional[str], no_stream: bool, ui: str, session: Optional[str], user_id: Optional[str], token: Optional[str], no_history: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `Optional[str]` |  | Optional agent name.  If omitted, an interactive picker is shown. |
| `list_agents` | `bool` |  | If True, list registered agents and exit. |
| `server` | `Optional[str]` |  | Optional server URL for server-proxy mode. |
| `no_stream` | `bool` |  | If True, disable streaming and use batch rendering. |
| `ui` | `str` |  | Requested presentation mode (``auto``/``inline``/``tui``). |
| `session` | `Optional[str]` |  | Optional session id to resume, or ``last`` for the most recent one. |
| `user_id` | `Optional[str]` |  | Optional identity sent with each request (standalone only). |
| `token` | `Optional[str]` |  | Optional bearer token for ``--server`` mode (``PARROT_SERVER_TOKEN``). |
| `no_history` | `bool` |  | If True, do not persist composer history to disk. |

## Alias `build_cli_broker`

Re-exported from [`parrot.auth.oauth2.local_cache.build_cli_broker`](API-Reference-parrot.auth.oauth2.local_cache).

## Alias `build_cli_permission_context`

Re-exported from [`parrot.cli.principal.build_cli_permission_context`](API-Reference-parrot.cli.principal).

## Attribute `console`

## Alias `get_console`

Re-exported from [`parrot.cli.console.get_console`](API-Reference-parrot.cli.console).

## Alias `history_path`

Re-exported from [`parrot.cli.modes.history_path`](API-Reference-parrot.cli.modes).

## Alias `is_insecure_remote_http`

Re-exported from [`parrot.cli.login.is_insecure_remote_http`](API-Reference-parrot.cli.login).

## Alias `is_interactive`

Re-exported from [`parrot.cli.modes.is_interactive`](API-Reference-parrot.cli.modes).

## Alias `load_session_pointer`

Re-exported from [`parrot.cli.modes.load_session_pointer`](API-Reference-parrot.cli.modes).

## Attribute `logger`

## Alias `resolve_ui_mode`

Re-exported from [`parrot.cli.modes.resolve_ui_mode`](API-Reference-parrot.cli.modes).
