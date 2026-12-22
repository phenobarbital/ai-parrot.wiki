# parrot.memory.dream.runner

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/memory/dream/runner.py)

DreamCycleRunner — episodic -> wiki brain distillation pipeline (FEAT-390).

Implements the per-cycle pipeline described in
``sdd/specs/dream-cycle-brain-consolidation.spec.md`` §2 Overview:
collect -> cluster -> distill -> archive -> mark -> promote.

## Alias `BrainStore`

Re-exported from [`parrot.memory.dream.brain.BrainStore`](API-Reference-parrot.memory.dream.brain).

## Attribute `DISTILL_PROMPT`

## Alias `DistilledKnowledge`

Re-exported from [`parrot.memory.dream.models.DistilledKnowledge`](API-Reference-parrot.memory.dream.models).

## Alias `DreamConfig`

Re-exported from [`parrot.memory.dream.models.DreamConfig`](API-Reference-parrot.memory.dream.models).

## Alias `DreamCycleReport`

Re-exported from [`parrot.memory.dream.models.DreamCycleReport`](API-Reference-parrot.memory.dream.models).

## Class `DreamCycleRunner`

Runs one dream-cycle: collect, cluster, distill, archive, mark, promote.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episodic_store` | `EpisodicMemoryStore` |  | Source of episodes to consolidate. |
| `brain` | `BrainStore` |  | Agent's per-agent brain wiki (``BrainStore``). |
| `namespace` | `MemoryNamespace` |  | Scoping dimensions for episode collection. |
| `llm_client` | `Any` | `None` | Optional ``AbstractClient`` for the distill LLM call; when ``None``, distillation falls back to a deterministic heuristic (concatenated lessons), or the cycle consolidates nothing when ``config.heuristic_distill`` is False. |
| `org_brain` | `BrainStore \| None` | `None` | Optional org-level brain wiki for page promotion. |
| `config` | `DreamConfig \| None` | `None` | Tunables; defaults to ``DreamConfig()``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `logger` |  | Standard module logger. |

### Method `DreamCycleRunner.run_cycle`

Run one dream cycle, mutating ``state`` in place.

Never raises: any unexpected failure results in an aborted report
(``aborted=True``) with the watermark left unchanged.

`run_cycle(state: DreamState) -> DreamCycleReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `DreamState` |  | Persisted scheduler/runner state (mutated in place). |

Returns: `DreamCycleReport` — A structured report of what happened this cycle.

## Alias `DreamState`

Re-exported from [`parrot.memory.dream.models.DreamState`](API-Reference-parrot.memory.dream.models).

## Alias `EpisodicMemory`

Re-exported from [`parrot.memory.episodic.models.EpisodicMemory`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodicMemoryStore`

Re-exported from [`parrot.memory.episodic.store.EpisodicMemoryStore`](API-Reference-parrot.memory.episodic.store).

## Alias `GateReceipt`

Re-exported from [`parrot.memory.gate.GateReceipt`](API-Reference-parrot.memory.gate).

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Alias `connected_components`

Re-exported from [`parrot.memory.gate.connected_components`](API-Reference-parrot.memory.gate).

## Alias `is_eligible`

Re-exported from [`parrot.memory.dream.eligibility.is_eligible`](API-Reference-parrot.memory.dream.eligibility).

## Attribute `logger`

## Alias `redact_text`

Re-exported from [`parrot.security.redaction.redact_text`](API-Reference-parrot.security.redaction).
