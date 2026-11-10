# parrot.clients.anthropic.claude_agent_bridge

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-client-anthropic/src/parrot/clients/anthropic/claude_agent_bridge.py)

Bridges a live `ToolManager` into an in-process Claude Agent SDK MCP server
(FEAT-434 — Claude Agent Tool Bridge, spec §3 Module 1).

`ClaudeAgentToolBridge` converts an agent's registered tools into
`claude_agent_sdk.SdkMcpTool` objects grouped into a single
`McpSdkServerConfig`, so a delegated Claude Code sub-agent (via
`ClaudeAgentClient`) can call the agent's OWN tools — not just Claude
Code's native Read/Write/Bash/Edit/Glob/Grep — while those tools keep
their open connections, auth context, `working_memory` and toolkit
lifecycle (they run **inside the daemon's own event loop**, never in a
separate process).

The single rule that makes the security model work: every bridged call
dispatches through `ToolManager.execute_tool()`, never `tool.execute()`
directly. That inherits the TOOL_CALL guardrail pipeline (FEAT-406) ->
`GrantGuard` (FEAT-211) -> `ConfirmationGuard` (FEAT-235) ->
`tool.execute()` -> the tool-result compression pipeline (FEAT-380) for
free — this module adds no guardrail logic of its own.

`claude_agent_sdk` is an optional extra (`ai-parrot[claude-agent]`) and is
imported strictly lazily (inside `build_server()`, never at module scope)
so `import parrot.clients.anthropic.claude_agent_bridge` always succeeds.

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Class `ClaudeAgentToolBridge`

Builds an in-process SDK-MCP server from a live `ToolManager`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_manager` | `ToolManager` |  |  |
| `namespace` | `str` | `'parrot'` |  |
| `tool_timeout` | `float \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tool_manager` |  | The live `ToolManager` whose registered tools are bridged. Every dispatched call goes through `tool_manager.execute_tool()`. |
| `namespace` |  | MCP server name; also the prefix of every exposed tool name (`mcp__<namespace>__<tool>`). |
| `tool_timeout` |  | Optional per-call timeout in seconds. On expiry, a recoverable MCP error result is returned — the turn is never aborted. `None` means no per-call cap. |

### Method `ClaudeAgentToolBridge.select`

Rank and bound the tools to expose for this turn.

Claude Code loads every exposed MCP tool eagerly (spec §6 —
measured: 25 exposed -> 25 listed at `init`), so bounding what the
bridge hands over is parrot's job. Delegates ranking entirely to
`ToolManager.rank_tools()` (TASK-2285) — this method never
reimplements scoring.

Nothing is silently truncated: whenever the registry exceeds
`limit`, the dropped count AND the dropped tool names are logged
at WARNING.

`select(query: str, limit: int) -> list[AbstractTool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Relevance query — normally the turn's prompt. An empty or whitespace-only query falls back to a stable order (registration order) instead of an empty selection. |
| `limit` | `int` |  | Maximum number of tools to return. `0` (or negative) returns none. |

Returns: `list[AbstractTool]` — At most `limit` tools, best-ranked first (or in registration order when `query` is blank).

### Method `ClaudeAgentToolBridge.build_server`

Build an `McpSdkServerConfig` exposing `tools`.

A tool whose schema cannot be converted is skipped (with a
warning) rather than failing the whole assembly — the rest of
`tools` is still exposed.

`build_server(tools: list[AbstractTool], permission_context: PermissionContext | None = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tools` | `list[AbstractTool]` |  | The tools to expose this turn (already ranked/bounded by the caller — narrowing is not this method's job). |
| `permission_context` | `PermissionContext \| None` | `None` | The caller's identity (FEAT-434 — resolved by agentd from `SO_PEERCRED` or the service- identity fallback), forwarded to every `tool_manager.execute_tool()` call made through this server. `None` preserves today's unguarded default. |

Returns: `Any` — An `McpSdkServerConfig`, ready for `ClaudeAgentOptions.mcp_servers`.

### Method `ClaudeAgentToolBridge.exposed_names`

Names of the tools exposed by the most recent `build_server()` call.

`exposed_names() -> list[str]`

Returns: `list[str]` — `mcp__<namespace>__<tool>` strings, for `allowed_tools` reconciliation. Empty until `build_server()` has run at least once.

## Alias `MCPToolAdapter`

Re-exported from [`parrot.mcp.adapter.MCPToolAdapter`](API-Reference-parrot.mcp.adapter).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `ToolManager`

Re-exported from [`parrot.tools.manager.ToolManager`](API-Reference-parrot.tools.manager).

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).
