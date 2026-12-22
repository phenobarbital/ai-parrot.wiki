# parrot.memory.user.consolidation

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/memory/user/consolidation.py)

Deterministic consolidation of one user's atoms through the gate (FEAT-942 M8). No LLM here.

## Alias `ChatStorageEvidenceRef`

Re-exported from [`parrot.memory.agent_memory.models.ChatStorageEvidenceRef`](API-Reference-parrot.memory.agent_memory.models).

## Alias `GateConfig`

Re-exported from [`parrot.memory.gate.GateConfig`](API-Reference-parrot.memory.gate).

## Alias `GateItem`

Re-exported from [`parrot.memory.gate.GateItem`](API-Reference-parrot.memory.gate).

## Alias `GateResult`

Re-exported from [`parrot.memory.gate.GateResult`](API-Reference-parrot.memory.gate).

## Alias `MemoryRequestScope`

Re-exported from [`parrot.memory.agent_memory.models.MemoryRequestScope`](API-Reference-parrot.memory.agent_memory.models).

## Alias `SharedEpisodeEmbeddingProvider`

Re-exported from [`parrot.memory.episodic.local_embedding.SharedEpisodeEmbeddingProvider`](API-Reference-parrot.memory.episodic.local_embedding).

## Class `UserConsolidator`

Deterministic consolidation of one user's active atoms. No LLM in this module's Phase 2 surface.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `UserMemoryStore` |  |  |
| `config` | `GateConfig` |  |  |
| `embedding_provider` | `SharedEpisodeEmbeddingProvider \| None` | `None` |  |

### Method `UserConsolidator.run`

Gate the user's active, currently valid atoms that no schema cites; persist one receipt row per stage.

``run_id`` is a hash of the sorted input ids and revisions and of the config; when receipts
for that ``run_id`` already exist the run is skipped and ``None`` is returned.
With a provider, atoms lacking an embedding for the provider's model identity are
embedded from ``searchable_text`` in one batch and stored; an embedding failure
degrades to the vector-less path. Item mapping: ``partition`` = context_key,
``group_key`` = kind + normalized_key (an unkeyed atom without a vector gets a group key
unique to its knowledge_id), ``dedup_key`` = hash of kind + normalized_key + value,
``session_key`` = session of the first ChatStorage evidence ref, else the creation date.
Atoms of another identity can never be read: every query binds the identity triple.

`run(*, scope: MemoryRequestScope, now: datetime) -> GateResult | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `MemoryRequestScope` |  |  |
| `now` | `datetime` |  |  |

Returns: `GateResult | None`

## Alias `UserKnowledge`

Re-exported from [`parrot.memory.user.models.UserKnowledge`](API-Reference-parrot.memory.user.models).

## Alias `UserMemoryStore`

Re-exported from [`parrot.memory.user.store.UserMemoryStore`](API-Reference-parrot.memory.user.store).

## Alias `run_gate`

Re-exported from [`parrot.memory.gate.run_gate`](API-Reference-parrot.memory.gate).
