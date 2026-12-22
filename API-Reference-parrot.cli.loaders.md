# parrot.cli.loaders

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/cli/loaders.py)

Agent loading strategies for the AI-Parrot CLI REPL.

Provides two loading strategies:

- ``StandaloneAgentLoader`` — loads agents from the in-process
  ``AgentRegistry`` without requiring a running server.
- ``ServerAgentProxy`` — proxies agent interactions to a running
  AI-Parrot server via HTTP.

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Class `AgentLoadError`

Raised when an agent cannot be loaded.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | The requested agent name. |
| `suggestions` | `Optional[List[str]]` | `None` | Optional list of close-match suggestions. |
| `message` | `Optional[str]` | `None` | Optional custom error message. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `agent_name` |  | The name that was requested. |
| `suggestions` |  | Fuzzy-matched agent names from the registry. |

## Alias `BackendCapabilities`

Re-exported from [`parrot.cli.events.BackendCapabilities`](API-Reference-parrot.cli.events).

## Alias `BotMetadata`

Re-exported from [`parrot.registry.registry.BotMetadata`](API-Reference-parrot.registry.registry).

## Alias `LoginExpired`

Re-exported from [`parrot.cli.login.LoginExpired`](API-Reference-parrot.cli.login).

## Alias `LoginStore`

Re-exported from [`parrot.cli.login.LoginStore`](API-Reference-parrot.cli.login).

## Class `ServerAgentProxy`

Proxy agent interactions to a running AI-Parrot server via HTTP.

Lists available agents from the server registry and proxies ``ask()``
calls through the server REST API.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `server_url` | `str` |  | Base URL of the running AI-Parrot server         (e.g. ``http://localhost:8080``). |
| `timeout` | `int` | `30` | Request timeout in seconds. |
| `token` | `Optional[str]` | `None` | Optional bearer token sent as ``Authorization: Bearer <token>`` on every request. |
| `login_store` | `Optional[LoginStore]` | `None` | Login store used to refresh an implicit login bearer once. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `server_url` |  | Base URL of the running server. |
| `timeout` |  | HTTP request timeout in seconds. |

### Method `ServerAgentProxy.load`

Create a proxy bot for the named agent on the server.

Verifies the agent exists by hitting the server's chatbot info endpoint.

`load(name: str) -> _ServerBotProxy`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Agent name as registered on the server. |

Returns: `_ServerBotProxy` — A ``_ServerBotProxy`` that proxies calls to the server.

Raises:

- `AgentLoadError` — If the server is unreachable or agent not found.

### Method `ServerAgentProxy.list_agents`

Fetch the list of agents from the server registry.

`list_agents() -> List[Dict[str, Any]]`

Returns: `List[Dict[str, Any]]` — List of agent metadata dicts from the server's ``{"agents": [...], "total": N}`` payload (Q11).

Raises:

- `AgentLoadError` — If the server is unreachable.

### Method `ServerAgentProxy.select_agent`

Present an interactive agent picker from the server's agent list.

`select_agent() -> str`

Returns: `str` — The selected agent name.

Raises:

- `AgentLoadError` — If the server is unreachable or no agents found.

### Method `ServerAgentProxy.close`

Close the underlying HTTP session.

Should be called when the proxy is no longer needed.

`close() -> None`

## Class `StandaloneAgentLoader`

Load agents from the in-process AgentRegistry.

Uses ``AgentRegistry.get_instance()`` with fuzzy name matching fallback
and an interactive ``questionary.select()`` picker when no name is given.

On first use, runs the full discovery pipeline (module imports, YAML
config, YAML definitions) so that decorator-registered and
config-registered agents are available even without a running server.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `logger` |  | Module-level logger. |

### Method `StandaloneAgentLoader.load`

Load a registered agent by name.

Calls ``AgentRegistry.get_instance()`` to retrieve the agent,
including implicit ``configure()`` via ``BotMetadata.get_instance()``.

`load(name: str) -> AbstractBot`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The registered agent name. |

Returns: `AbstractBot` — Configured ``AbstractBot`` instance.

Raises:

- `AgentLoadError` — If the agent is not found, with fuzzy suggestions.

### Method `StandaloneAgentLoader.list_agents`

Return all registered agent metadata.

`list_agents() -> List[BotMetadata]`

Returns: `List[BotMetadata]` — List of ``BotMetadata`` instances from the registry.

### Method `StandaloneAgentLoader.select_agent`

Present an interactive agent picker using questionary.

Displays a ``questionary.select()`` prompt listing all registered
agent names. Uses ``ask_async()`` for asyncio compatibility.

`select_agent() -> str`

Returns: `str` — The selected agent name.

Raises:

- `AgentLoadError` — If no agents are registered.

## Alias `ToolFailed`

Re-exported from [`parrot.cli.events.ToolFailed`](API-Reference-parrot.cli.events).

## Alias `ToolFinished`

Re-exported from [`parrot.cli.events.ToolFinished`](API-Reference-parrot.cli.events).

## Alias `ToolStarted`

Re-exported from [`parrot.cli.events.ToolStarted`](API-Reference-parrot.cli.events).

## Alias `agent_registry`

Re-exported from [`parrot.registry.agent_registry`](API-Reference-parrot.registry).

## Alias `refresh_login`

Re-exported from [`parrot.cli.login.refresh_login`](API-Reference-parrot.cli.login).

## Alias `restore_stdin_blocking`

Re-exported from [`parrot.utils.tty.restore_stdin_blocking`](API-Reference-parrot.utils.tty).
