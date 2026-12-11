# parrot.mcp.agent_toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/mcp/agent_toolkit.py)

Serve a registered agent's own async methods as a local stdio MCP toolkit (FEAT-877).

Only the methods the author wrote on the agent's own class are exposed; every name a
framework class or mixin defines — and ``ask``/``ask_stream`` always — is reserved.

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Class `AgentExposureError`

An agent cannot be exposed as a local MCP toolkit; the message names the fix.

## Alias `AgentKind`

Re-exported from [`parrot.registry.AgentKind`](API-Reference-parrot.registry).

## Alias `AgentRegistry`

Re-exported from [`parrot.registry.AgentRegistry`](API-Reference-parrot.registry).

## Class `AgentToolkit`

Serve one registered agent's own async methods as MCP tools (FEAT-877).

Tools are built from the agent class; the agent is instantiated and configured on the
first tool call (``auto_open``) and released by ``_close()``. All calls share one instance.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `str` |  |  |
| `registry` | `AgentRegistry \| None` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `auto_open` | `bool` |  |

## Alias `BotMetadata`

Re-exported from [`parrot.registry.BotMetadata`](API-Reference-parrot.registry).

## Class `ExposableAgent`

One agent that may be installed with `parrot toolkits install --agent`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `section_name` | `str` |  |  |
| `class_path` | `str` |  |  |
| `tools` | `list[str]` |  |  |
| `source` | `str` |  |  |

## Alias `MCPLocalExposure`

Re-exported from [`parrot.registry.registry.MCPLocalExposure`](API-Reference-parrot.registry.registry).

## Alias `MCPToolDeclaration`

Re-exported from [`parrot.mcp.agent_tools.MCPToolDeclaration`](API-Reference-parrot.mcp.agent_tools).

## Alias `MCP_TOOL_ATTR`

Re-exported from [`parrot.mcp.agent_tools.MCP_TOOL_ATTR`](API-Reference-parrot.mcp.agent_tools).

## Attribute `NEVER_EXPOSED`

Type: `frozenset[str]`

## Class `ResolvedAgent`

An agent resolved for exposure, without instantiating it.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `metadata` | `Annotated[BotMetadata, SkipValidation]` |  |  |
| `agent_cls` | `type` |  |  |
| `methods` | `dict[str, Callable[..., Awaitable[Any]]]` |  |  |

## Alias `agent_registry`

Re-exported from [`parrot.registry.agent_registry`](API-Reference-parrot.registry).

## Alias `agent_section_name`

Re-exported from [`parrot.mcp.toolkit_config.agent_section_name`](API-Reference-parrot.mcp.toolkit_config).

## Function `discover_agents`

Run the sync discovery steps once per registry; experts are not loaded.

Mirrors ``StandaloneAgentLoader._ensure_discovered`` steps 1-3.

`discover_agents(registry: AgentRegistry | None = None) -> AgentRegistry`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `AgentRegistry \| None` | `None` |  |

Returns: `AgentRegistry`

## Function `exposed_methods`

Apply ``exposure.allow`` to the candidates (spec §2 step 5).

`exposed_methods(agent_cls: type, exposure: MCPLocalExposure, *, agent_name: str | None = None) -> dict[str, Callable[..., Awaitable[Any]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_cls` | `type` |  | The agent class. |
| `exposure` | `MCPLocalExposure` |  | The agent's ``mcp_local`` declaration. |
| `agent_name` | `str \| None` | `None` | Registry name used in error messages (defaults to the class name). |

Returns: `dict[str, Callable[..., Awaitable[Any]]]` — Exposed method name → class function; allow order when ``allow`` is set, else by name.

Raises:

- `AgentExposureError` — An allow entry is not a candidate, or the result is empty.

## Function `framework_agent_bases`

Return the generic agent bases, imported lazily.

`framework_agent_bases() -> tuple[type, ...]`

Returns: `tuple[type, ...]` — ``(AbstractBot, BaseBot, BasicBot, Chatbot, BasicAgent, Agent)``.

## Function `list_exposable_agents`

List every enabled local agent that can resolve for local MCP exposure.

`list_exposable_agents(registry: AgentRegistry | None = None) -> list[ExposableAgent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `AgentRegistry \| None` | `None` |  |

Returns: `list[ExposableAgent]`

## Attribute `logger`

## Function `own_coroutine_methods`

Return the exposable candidates of ``agent_cls`` (spec §2 steps 1-4), ordered by name.

`own_coroutine_methods(agent_cls: type) -> dict[str, Callable[..., Awaitable[Any]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_cls` | `type` |  | An ``AbstractBot`` subclass (never instantiated). |

Returns: `dict[str, Callable[..., Awaitable[Any]]]` — Method name → the class function (unbound).

## Function `resolve_exposable_agent`

Resolve an enabled local agent's own methods without instantiating it.

`resolve_exposable_agent(name: str, registry: AgentRegistry | None = None) -> ResolvedAgent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `registry` | `AgentRegistry \| None` | `None` |  |

Returns: `ResolvedAgent`

Raises:

- `AgentExposureError` — If the agent is unknown, not locally exposable, or invalid.
