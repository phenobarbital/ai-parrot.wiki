# parrot.autonomous.transport.filesystem.registry

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/autonomous/transport/filesystem/registry.py)

AgentRegistry — presence management via filesystem JSON files.

## Class `AgentRegistry`

Agent presence registry using JSON files on the filesystem.

Each agent is represented by a ``<agent_id>.json`` file in the registry
directory. Liveness is determined by PID checking (``os.kill(pid, 0)``),
providing instant detection of crashed agents without waiting for
heartbeat timeouts.

All writes use the write-then-rename pattern for POSIX atomicity.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry_dir` | `Path` |  | Path to the registry directory. |
| `config` | `FilesystemTransportConfig` |  | Transport configuration. |

### Method `AgentRegistry.join`

Register an agent in the registry.

`join(agent_id: str, name: str, pid: int, hostname: str, cwd: str, role: str, *, status: str = 'idle', message: str = '') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  | Unique agent identifier. |
| `name` | `str` |  | Human-readable agent name. |
| `pid` | `int` |  | Process ID of the agent. |
| `hostname` | `str` |  | Host where the agent runs. |
| `cwd` | `str` |  | Working directory of the agent. |
| `role` | `str` |  | Agent role (e.g. "agent", "coordinator"). |
| `status` | `str` | `'idle'` | Initial status string. |
| `message` | `str` | `''` | Optional status message. |

### Method `AgentRegistry.leave`

Deregister an agent from the registry.

`leave(agent_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  | The agent to remove. |

### Method `AgentRegistry.heartbeat`

Update an agent's heartbeat timestamp and optional fields.

`heartbeat(agent_id: str, *, status: Optional[str] = None, message: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  | The agent to update. |
| `status` | `Optional[str]` | `None` | Optional new status. |
| `message` | `Optional[str]` | `None` | Optional new status message. |

### Method `AgentRegistry.list_active`

List all agents with live PIDs.

`list_active() -> List[Dict[str, Any]]`

Returns: `List[Dict[str, Any]]` — List of agent data dicts for agents whose PIDs are alive.

### Method `AgentRegistry.resolve`

Resolve an agent by agent_id (exact) or name (case-insensitive).

`resolve(name_or_id: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name_or_id` | `str` |  | Agent ID or name to search for. |

Returns: `Optional[Dict[str, Any]]` — Agent data dict if found, None otherwise.

### Method `AgentRegistry.gc_stale`

Remove registry entries for agents with dead PIDs.

`gc_stale() -> List[str]`

Returns: `List[str]` — List of agent_ids that were removed.

## Alias `FilesystemTransportConfig`

Re-exported from [`parrot.autonomous.transport.filesystem.config.FilesystemTransportConfig`](API-Reference-parrot.autonomous.transport.filesystem.config).

## Attribute `logger`
