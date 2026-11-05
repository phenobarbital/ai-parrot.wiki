# parrot.memory.unified.manager

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/memory/unified/manager.py)

Unified Memory Manager — coordinates all long-term memory subsystems.

Orchestrates parallel retrieval from episodic memory, skill registry, and
conversation memory, then passes results through ContextAssembler for
token-budgeted context assembly.

## Alias `BrainStore`

Re-exported from [`parrot.memory.dream.BrainStore`](API-Reference-parrot.memory.dream).

## Alias `ContextAssembler`

Re-exported from [`parrot.memory.unified.context.ContextAssembler`](API-Reference-parrot.memory.unified.context).

## Alias `ConversationMemory`

Re-exported from [`parrot.memory.abstract.ConversationMemory`](API-Reference-parrot.memory.abstract).

## Alias `CrossDomainRouter`

Re-exported from [`parrot.memory.unified.routing.CrossDomainRouter`](API-Reference-parrot.memory.unified.routing).

## Alias `EpisodeCategory`

Re-exported from [`parrot.memory.episodic.models.EpisodeCategory`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodeOutcome`

Re-exported from [`parrot.memory.episodic.models.EpisodeOutcome`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodicMemoryStore`

Re-exported from [`parrot.memory.episodic.store.EpisodicMemoryStore`](API-Reference-parrot.memory.episodic.store).

## Alias `MemoryConfig`

Re-exported from [`parrot.memory.unified.models.MemoryConfig`](API-Reference-parrot.memory.unified.models).

## Alias `MemoryContext`

Re-exported from [`parrot.memory.unified.models.MemoryContext`](API-Reference-parrot.memory.unified.models).

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Class `SkillRegistry`

Structural protocol for skill registries.

Any object that implements ``get_relevant_skills`` satisfies this
protocol without explicit inheritance.

### Method `SkillRegistry.get_relevant_skills`

Return relevant skill descriptions for *query* as formatted text.

`get_relevant_skills(query: str, max_skills: int = 3) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `max_skills` | `int` | `3` |  |

Returns: `str`

### Method `SkillRegistry.configure`

Optional lifecycle hook — initialise the registry.

`configure(**kwargs: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

### Method `SkillRegistry.cleanup`

Optional lifecycle hook — release resources.

`cleanup() -> None`

## Class `UnifiedMemoryManager`

Coordinates episodic memory, skill registry, and conversation memory.

All retrieval in ``get_context_for_query`` runs concurrently via
``asyncio.gather``.  Subsystems that are ``None`` are silently skipped.

When ``cross_domain_router`` is provided, ``get_context_for_query`` also
queries episodic memories from relevant agent namespaces identified by the
router. Cross-domain results are labeled and appended to the episodic
warnings text. Cross-domain failures never break the main retrieval flow.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | Scoping dimensions for episodic memory queries. |
| `conversation_memory` | `Optional[ConversationMemory]` | `None` | Optional conversation history store. |
| `episodic_store` | `Optional[EpisodicMemoryStore]` | `None` | Optional episodic memory store. |
| `skill_registry` | `Optional[Any]` | `None` | Optional skill registry (duck-typed via SkillRegistry protocol). |
| `config` | `Optional[MemoryConfig]` | `None` | Optional memory configuration; defaults to ``MemoryConfig()``. |
| `cross_domain_router` | `Optional[CrossDomainRouter]` | `None` | Optional router for multi-agent memory sharing. |
| `brain` | `Optional[BrainStore]` | `None` |  |
| `org_brain` | `Optional[BrainStore]` | `None` |  |

### Method `UnifiedMemoryManager.configure`

Initialise all non-None subsystems.

Calls ``configure(**kwargs)`` on each subsystem that exposes it.
Subsystems that lack a ``configure`` method are silently skipped.

`configure(**kwargs: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` | Forwarded verbatim to each subsystem's ``configure``. |

### Method `UnifiedMemoryManager.cleanup`

Release resources held by all non-None subsystems.

Calls ``cleanup()`` on each subsystem that exposes it.

`cleanup() -> None`

### Method `UnifiedMemoryManager.get_context_for_query`

Retrieve and assemble context from all memory subsystems.

All three retrieval calls run concurrently via ``asyncio.gather``.
If a subsystem is ``None`` or raises an exception its section is
returned as an empty string.

`get_context_for_query(query: str, user_id: str, session_id: str) -> MemoryContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Current user query — used for semantic similarity search. |
| `user_id` | `str` |  | User identifier for conversation history lookup. |
| `session_id` | `str` |  | Session identifier for conversation history lookup. |

Returns: `MemoryContext` — ``MemoryContext`` assembled within the configured token budget.

### Method `UnifiedMemoryManager.record_interaction`

Record a completed interaction to episodic and conversation memory.

This method is exception-safe: any error is logged at WARNING level
and execution continues.  It is designed to be called fire-and-forget
after returning a response to the user.

`record_interaction(query: str, response: Any, tool_calls: list[Any], user_id: str, session_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The user's original query. |
| `response` | `Any` |  | The agent's response object (content extracted as str). |
| `tool_calls` | `list[Any]` |  | List of tool call objects from the interaction. |
| `user_id` | `str` |  | User identifier. |
| `session_id` | `str` |  | Session identifier. |

## Attribute `logger`
