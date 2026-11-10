# parrot.memory.episodic.mixin

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/memory/episodic/mixin.py)

EpisodicMemoryMixin for AbstractBot integration.

Provides automatic episodic memory recording and context injection
as an opt-in mixin for bot classes. Hooks into the ask() flow to:
1. Inject episodic context (warnings, preferences) pre-LLM.
2. Record tool executions as episodes post-tool.
3. Record significant conversations post-ask.

## Alias `EpisodeCategory`

Re-exported from [`parrot.memory.episodic.models.EpisodeCategory`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodeOutcome`

Re-exported from [`parrot.memory.episodic.models.EpisodeOutcome`](API-Reference-parrot.memory.episodic.models).

## Class `EpisodicMemoryMixin`

Mixin that adds automatic episodic memory to bots.

Provides hooks that bot implementations call at appropriate points
in their ask() flow. The mixin is opt-in — bots that don't inherit
it are completely unaffected.

Configuration attributes (override in subclass or set via kwargs):
    enable_episodic_memory: Master toggle for the mixin.
    episodic_backend: Backend type ("pgvector" or "faiss").
    episodic_dsn: PostgreSQL DSN for PgVector backend.
    episodic_faiss_path: Persistence path for FAISS backend.
    episodic_schema: PostgreSQL schema name.
    episodic_reflection_enabled: Whether to generate reflections.
    episodic_inject_warnings: Whether to inject failure warnings pre-LLM.
    episodic_max_warnings: Maximum warnings to inject.
    episodic_trivial_tools: Tools to skip when recording.
    episodic_flush_on_start: Delete persisted episodes (FAISS files +
        Redis episode cache) when the agent configures, starting each
        process with a clean episodic slate. Useful while iterating on
        agent behavior so stale lessons don't reinforce old patterns.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `enable_episodic_memory` | `bool` |  |
| `episodic_backend` | `str` |  |
| `episodic_dsn` | `str \| None` |  |
| `episodic_faiss_path` | `str \| None` |  |
| `episodic_schema` | `str` |  |
| `episodic_reflection_enabled` | `bool` |  |
| `episodic_inject_warnings` | `bool` |  |
| `episodic_max_warnings` | `int` |  |
| `episodic_flush_on_start` | `bool` |  |
| `episodic_trivial_tools` | `set[str]` |  |

### Method `EpisodicMemoryMixin.flush_episodic_memory`

Delete persisted episodic memory for this agent.

Removes the FAISS persistence files (``episodes.faiss``,
``episodes.jsonl``, ``id_order.json``) and every ``episodic:*`` Redis
cache key scoped to this agent. Safe to call when nothing is
persisted. Only covers the FAISS backend — PgVector-backed agents
must truncate the episodes table instead.

`flush_episodic_memory() -> None`

## Alias `EpisodicMemoryStore`

Re-exported from [`parrot.memory.episodic.store.EpisodicMemoryStore`](API-Reference-parrot.memory.episodic.store).

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Attribute `logger`
