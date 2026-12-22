# parrot.bots.mcp

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/mcp.py)

Simplified MCPAgent for backward compatibility.

Since BasicAgent now has integrated MCP support, MCPAgent is now just
an alias to BasicAgent. This file maintains backward compatibility for
existing code that uses MCPAgent.

## Alias `BasicAgent`

Re-exported from [`parrot.bots.agent.BasicAgent`](API-Reference-parrot.bots.agent).

## Class `MCPAgent`

An agent with MCP (Model Context Protocol) capabilities.

DEPRECATED: This class is now just an alias to BasicAgent.
All agents (BasicAgent and subclasses) now have MCP support built-in.

For new code, use BasicAgent directly:
    agent = BasicAgent(name="my_agent")
    await agent.add_http_mcp_server(...)

This class is maintained for backward compatibility only.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |
