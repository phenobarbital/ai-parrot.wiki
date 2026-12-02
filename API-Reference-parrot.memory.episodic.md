# parrot.memory.episodic

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/memory/episodic/__init__.py)

Episodic Memory Store for AI-Parrot agents.

Provides long-term experiential memory: what agents did, what happened,
and what they learned — scoped per user, per room, per crew, and per agent.

Every export resolves lazily (PEP 562): ``parrot.memory.episodic.models`` is imported by pure model modules
(``parrot.memory.dynamics.models``), and an eager import here loaded the backends and the navconfig bootstrap
with it (issue:f82571ff889e).

## Alias `EpisodeCategory`

Re-exported from [`parrot.memory.episodic.models.EpisodeCategory`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodeEmbeddingProvider`

Re-exported from [`parrot.memory.episodic.embedding.EpisodeEmbeddingProvider`](API-Reference-parrot.memory.episodic.embedding).

## Alias `EpisodeOutcome`

Re-exported from [`parrot.memory.episodic.models.EpisodeOutcome`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodeRedisCache`

Re-exported from [`parrot.memory.episodic.cache.EpisodeRedisCache`](API-Reference-parrot.memory.episodic.cache).

## Alias `EpisodeSearchResult`

Re-exported from [`parrot.memory.episodic.models.EpisodeSearchResult`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodicMemory`

Re-exported from [`parrot.memory.episodic.models.EpisodicMemory`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodicMemoryStore`

Re-exported from [`parrot.memory.episodic.store.EpisodicMemoryStore`](API-Reference-parrot.memory.episodic.store).

## Alias `EpisodicMemoryToolkit`

Re-exported from [`parrot.memory.episodic.tools.EpisodicMemoryToolkit`](API-Reference-parrot.memory.episodic.tools).

## Alias `HeuristicScorer`

Re-exported from [`parrot.memory.episodic.scoring.HeuristicScorer`](API-Reference-parrot.memory.episodic.scoring).

## Alias `HybridBM25Strategy`

Re-exported from [`parrot.memory.episodic.recall.HybridBM25Strategy`](API-Reference-parrot.memory.episodic.recall).

## Alias `ImportanceScorer`

Re-exported from [`parrot.memory.episodic.scoring.ImportanceScorer`](API-Reference-parrot.memory.episodic.scoring).

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Alias `RecallStrategy`

Re-exported from [`parrot.memory.episodic.recall.RecallStrategy`](API-Reference-parrot.memory.episodic.recall).

## Alias `ReflectionEngine`

Re-exported from [`parrot.memory.episodic.reflection.ReflectionEngine`](API-Reference-parrot.memory.episodic.reflection).

## Alias `ReflectionResult`

Re-exported from [`parrot.memory.episodic.models.ReflectionResult`](API-Reference-parrot.memory.episodic.models).

## Alias `SemanticOnlyStrategy`

Re-exported from [`parrot.memory.episodic.recall.SemanticOnlyStrategy`](API-Reference-parrot.memory.episodic.recall).

## Alias `ValueScorer`

Re-exported from [`parrot.memory.episodic.scoring.ValueScorer`](API-Reference-parrot.memory.episodic.scoring).
