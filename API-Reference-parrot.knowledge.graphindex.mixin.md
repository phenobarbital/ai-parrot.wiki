# parrot.knowledge.graphindex.mixin

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/graphindex/mixin.py)

GraphMemoryMixin — persistent knowledge-graph memory for bots.

Opt-in mixin (modeled on ``EpisodicMemoryMixin``) that gives any bot a
durable, per-agent knowledge graph: writes made through the graph tools
survive process restarts ("the agent forgets, the graph does not"), and
task-relevant subgraph context can be injected before each ask.

Usage::

    class MyAgent(GraphMemoryMixin, BasicAgent):
        enable_graph_memory = True

    # inside the bot's configure():
    await self._configure_graph_memory()

The graph plane lives at ``AGENTS_DIR/{agent_id}/graph_memory`` by
default (same convention as ``kb/``, ``skills/``, ``episodic_data``),
overridable via ``graph_memory_path``.

## Class `GraphMemoryMixin`

Mixin that adds persistent graph memory to bots.

Configuration attributes (override in subclass or set via kwargs):
    enable_graph_memory: Master toggle for the mixin.
    graph_memory_path: Directory of the SQLite graph plane; defaults
        to ``AGENTS_DIR/{agent_id}/graph_memory``.
    graph_memory_tenant: Tenant id inside the plane (one ``.db`` per
        tenant).
    graph_memory_inject_context: Whether ``_build_graph_context``
        should produce pre-ask context.
    graph_memory_context_tokens: Token budget for injected context.
    graph_memory_dimension: Embedding dimension for the default
        offline embedder.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `enable_graph_memory` | `bool` |  |
| `graph_memory_path` | `Optional[str]` |  |
| `graph_memory_tenant` | `str` |  |
| `graph_memory_inject_context` | `bool` |  |
| `graph_memory_context_tokens` | `int` |  |
| `graph_memory_dimension` | `int` |  |

### Method `GraphMemoryMixin.set_graph_memory_run`

Stamp subsequent graph writes with a run/session id.

`set_graph_memory_run(run_id: Optional[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `Optional[str]` |  |  |

### Method `GraphMemoryMixin.flush_graph_memory`

Delete the persisted graph plane for this agent's tenant.

Removes the tenant's ``.db`` file (and its WAL/SHM sidecars).
The in-memory toolkit is dropped so the next
``_configure_graph_memory`` starts from a clean slate.

`flush_graph_memory() -> None`

## Attribute `logger`
