# parrot.memory.agent_memory.factory

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/memory/agent_memory/factory.py)

Construct explicitly enabled memory resources with deterministic ownership.

## Alias `AgentMemoryConfig`

Re-exported from [`parrot.memory.agent_memory.models.AgentMemoryConfig`](API-Reference-parrot.memory.agent_memory.models).

## Alias `EpisodicMemoryStore`

Re-exported from [`parrot.memory.episodic.store.EpisodicMemoryStore`](API-Reference-parrot.memory.episodic.store).

## Alias `EvidenceTenantResolver`

Re-exported from [`parrot.memory.user.store.EvidenceTenantResolver`](API-Reference-parrot.memory.user.store).

## Alias `MemoryConfig`

Re-exported from [`parrot.memory.unified.models.MemoryConfig`](API-Reference-parrot.memory.unified.models).

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Alias `SQLiteEpisodeBackend`

Re-exported from [`parrot.memory.episodic.backends.sqlite.SQLiteEpisodeBackend`](API-Reference-parrot.memory.episodic.backends.sqlite).

## Alias `SharedEpisodeEmbeddingProvider`

Re-exported from [`parrot.memory.episodic.local_embedding.SharedEpisodeEmbeddingProvider`](API-Reference-parrot.memory.episodic.local_embedding).

## Alias `SkillRegistry`

Re-exported from [`parrot.memory.unified.manager.SkillRegistry`](API-Reference-parrot.memory.unified.manager).

## Alias `UnifiedMemoryManager`

Re-exported from [`parrot.memory.unified.manager.UnifiedMemoryManager`](API-Reference-parrot.memory.unified.manager).

## Alias `UserMemoryStore`

Re-exported from [`parrot.memory.user.store.UserMemoryStore`](API-Reference-parrot.memory.user.store).

## Function `create_memory_manager`

Build enabled resources and unwind any partial acquisition before propagating failure.

`create_memory_manager(config: AgentMemoryConfig, *, namespace: MemoryNamespace, evidence_tenant_resolver: EvidenceTenantResolver | None = None, skill_registry: SkillRegistry | None = None) -> UnifiedMemoryManager`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `AgentMemoryConfig` |  | Explicit memory capability and persistent-storage configuration. |
| `namespace` | `MemoryNamespace` |  | Stable agent namespace used by episodic storage. |
| `evidence_tenant_resolver` | `EvidenceTenantResolver \| None` | `None` | Trusted metadata lookup for live ChatStorage evidence; missing lookup fails closed. |
| `skill_registry` | `SkillRegistry \| None` | `None` | Optional registry used when relevant skills are enabled. Its configure/cleanup hooks follow the returned manager's lifecycle. |

Returns: `UnifiedMemoryManager` — A manager containing only the configured memory capabilities.

Raises:

- `ValueError` — If enabled persistent memory lacks a configured storage path.
- `BaseException` — Any error raised while opening an enabled resource, after owned
resources acquired earlier in this call are closed.

## Attribute `logger`
