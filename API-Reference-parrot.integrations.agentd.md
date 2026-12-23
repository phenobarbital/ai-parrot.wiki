# parrot.integrations.agentd

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-integrations/src/parrot/integrations/agentd/__init__.py)

Agent CLI Daemon (agentd) — per-agent *Nix service subsystem.

Implements the JSON-RPC 2.0 / NDJSON daemon described in
``sdd/specs/agent-cli-daemon.spec.md``: a per-agent headless daemon
(``AgentDaemon``), its Unix-domain-socket server (``JsonRpcUnixServer``), a
thin async client (``AgentDaemonClient``), and the console/MCP proxies that
consume it.

This package is added incrementally, task by task, per FEAT-422. Only the
wire-protocol layer (``protocol.py``) exists so far.

## Alias `AGENT_BUSY`

Re-exported from [`parrot.integrations.agentd.protocol.AGENT_BUSY`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `INTERNAL_ERROR`

Re-exported from [`parrot.integrations.agentd.protocol.INTERNAL_ERROR`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `INVALID_PARAMS`

Re-exported from [`parrot.integrations.agentd.protocol.INVALID_PARAMS`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `INVALID_REQUEST`

Re-exported from [`parrot.integrations.agentd.protocol.INVALID_REQUEST`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `JSONRPC_VERSION`

Re-exported from [`parrot.integrations.agentd.protocol.JSONRPC_VERSION`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `METHOD_NOT_FOUND`

Re-exported from [`parrot.integrations.agentd.protocol.METHOD_NOT_FOUND`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `MalformedMessageError`

Re-exported from [`parrot.integrations.agentd.protocol.MalformedMessageError`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `OversizedLineError`

Re-exported from [`parrot.integrations.agentd.protocol.OversizedLineError`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `PARSE_ERROR`

Re-exported from [`parrot.integrations.agentd.protocol.PARSE_ERROR`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `ProtocolError`

Re-exported from [`parrot.integrations.agentd.protocol.ProtocolError`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `RpcError`

Re-exported from [`parrot.integrations.agentd.protocol.RpcError`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `RpcNotification`

Re-exported from [`parrot.integrations.agentd.protocol.RpcNotification`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `RpcRequest`

Re-exported from [`parrot.integrations.agentd.protocol.RpcRequest`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `RpcResponse`

Re-exported from [`parrot.integrations.agentd.protocol.RpcResponse`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `SCHEDULER_UNAVAILABLE`

Re-exported from [`parrot.integrations.agentd.protocol.SCHEDULER_UNAVAILABLE`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `SCHEDULE_NOT_FOUND`

Re-exported from [`parrot.integrations.agentd.protocol.SCHEDULE_NOT_FOUND`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `UNKNOWN_AGENT_METHOD`

Re-exported from [`parrot.integrations.agentd.protocol.UNKNOWN_AGENT_METHOD`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `read_message`

Re-exported from [`parrot.integrations.agentd.protocol.read_message`](API-Reference-parrot.integrations.agentd.protocol).

## Alias `write_message`

Re-exported from [`parrot.integrations.agentd.protocol.write_message`](API-Reference-parrot.integrations.agentd.protocol).
