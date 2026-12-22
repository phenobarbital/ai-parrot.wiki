# parrot.memory.agent_memory.mixin

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/memory/agent_memory/mixin.py)

Agent lifecycle adapter; stores retain ownership of persistence and dynamics.

## Alias `AgentMemoryConfig`

Re-exported from [`parrot.memory.agent_memory.models.AgentMemoryConfig`](API-Reference-parrot.memory.agent_memory.models).

## Class `AgentMemoryMixin`

Integrate independently enabled persistent-memory capabilities with a host agent.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `enable_episodic_memory` | `bool` |  |
| `enable_user_memory` | `bool` |  |
| `enable_brain` | `bool` |  |
| `agent_memory_config` | `AgentMemoryConfig \| dict[str, Any] \| None` |  |
| `brain_service` | `BrainService \| None` |  |
| `memory_extraction_client_factory` | `Callable[[], Any] \| None` |  |
| `memory_evidence_tenant_resolver` | `EvidenceTenantResolver \| None` |  |

### Method `AgentMemoryMixin.configure`

Await host setup, respect configure skips, and initialize owned resources once.

`configure(app: Any = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` | `None` | Optional host application passed through the cooperative MRO. |

### Method `AgentMemoryMixin.prepare_memory`

Return one scoped supplementary block without loading conversation history.

`prepare_memory(query: str, *, scope: MemoryRequestScope) -> MemoryContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Current user query. |
| `scope` | `MemoryRequestScope` |  | Trusted request-local memory scope. |

Returns: `MemoryContext` — The assembled supplementary memory context, or an empty context when the facade has no configured manager.

### Method `AgentMemoryMixin.complete_memory`

Route exactly one completed invocation event to its owning store.

`complete_memory(event: MemoryEvent) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `MemoryEvent` |  | Validated completed invocation event. |

### Method `AgentMemoryMixin.cleanup`

Stop the brain service and drain owned writes before host resource cleanup.

`cleanup() -> None`

## Alias `BrainService`

Re-exported from [`parrot.memory.dream.service.BrainService`](API-Reference-parrot.memory.dream.service).

## Alias `EvidenceTenantResolver`

Re-exported from [`parrot.memory.user.store.EvidenceTenantResolver`](API-Reference-parrot.memory.user.store).

## Alias `MemoryContext`

Re-exported from [`parrot.memory.unified.models.MemoryContext`](API-Reference-parrot.memory.unified.models).

## Alias `MemoryEvent`

Re-exported from [`parrot.memory.agent_memory.models.MemoryEvent`](API-Reference-parrot.memory.agent_memory.models).

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Alias `MemoryRequestScope`

Re-exported from [`parrot.memory.agent_memory.models.MemoryRequestScope`](API-Reference-parrot.memory.agent_memory.models).

## Alias `UnifiedMemoryManager`

Re-exported from [`parrot.memory.unified.manager.UnifiedMemoryManager`](API-Reference-parrot.memory.unified.manager).

## Alias `create_memory_manager`

Re-exported from [`parrot.memory.agent_memory.factory.create_memory_manager`](API-Reference-parrot.memory.agent_memory.factory).
