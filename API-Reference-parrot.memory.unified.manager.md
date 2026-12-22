# parrot.memory.unified.manager

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/memory/unified/manager.py)

Unified Memory Manager — coordinates all long-term memory subsystems.

Orchestrates parallel retrieval from episodic memory, skill registry, and
conversation memory, then passes results through ContextAssembler for
token-budgeted context assembly.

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

## Alias `ForgetPrincipal`

Re-exported from [`parrot.memory.user.store.ForgetPrincipal`](API-Reference-parrot.memory.user.store).

## Alias `IntentionStore`

Re-exported from [`parrot.memory.user.intentions.IntentionStore`](API-Reference-parrot.memory.user.intentions).

## Alias `MAX_QUERY_CHARS`

Re-exported from [`parrot.memory.user.store.MAX_QUERY_CHARS`](API-Reference-parrot.memory.user.store).

## Alias `MemoryCandidate`

Re-exported from [`parrot.memory.unified.models.MemoryCandidate`](API-Reference-parrot.memory.unified.models).

## Alias `MemoryConfig`

Re-exported from [`parrot.memory.unified.models.MemoryConfig`](API-Reference-parrot.memory.unified.models).

## Alias `MemoryContext`

Re-exported from [`parrot.memory.unified.models.MemoryContext`](API-Reference-parrot.memory.unified.models).

## Alias `MemoryEvent`

Re-exported from [`parrot.memory.agent_memory.models.MemoryEvent`](API-Reference-parrot.memory.agent_memory.models).

## Alias `MemoryExposure`

Re-exported from [`parrot.memory.dynamics.models.MemoryExposure`](API-Reference-parrot.memory.dynamics.models).

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Alias `MemoryRef`

Re-exported from [`parrot.memory.dynamics.models.MemoryRef`](API-Reference-parrot.memory.dynamics.models).

## Alias `MemoryRequestScope`

Re-exported from [`parrot.memory.agent_memory.models.MemoryRequestScope`](API-Reference-parrot.memory.agent_memory.models).

## Alias `MemoryWriteReceipt`

Re-exported from [`parrot.memory.agent_memory.models.MemoryWriteReceipt`](API-Reference-parrot.memory.agent_memory.models).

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

## Alias `ToolAttempt`

Re-exported from [`parrot.memory.agent_memory.attribution.ToolAttempt`](API-Reference-parrot.memory.agent_memory.attribution).

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).

## Class `UnifiedMemoryManager`

Coordinates episodic memory, skill registry, and conversation memory.

All retrieval in ``get_context_for_query`` runs concurrently via
``asyncio.gather``.  Subsystems that are ``None`` are silently skipped.

When ``cross_domain_router`` is provided, ``get_context_for_query`` also
queries episodic memories from relevant agent namespaces identified by the
router. Cross-domain results are labeled and appended to the episodic
warnings text. Warnings are limited to the requesting user's failures;
anonymous calls receive none because the cached lookup cannot require an
unset user, so agent-level failures are excluded on this legacy path.
Cross-domain failures never break the main retrieval flow.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | Scoping dimensions for episodic memory queries. |
| `conversation_memory` | `Optional[ConversationMemory]` | `None` | Optional conversation history store. |
| `episodic_store` | `Optional[EpisodicMemoryStore]` | `None` | Optional episodic memory store. |
| `skill_registry` | `Optional[Any]` | `None` | Optional skill registry (duck-typed via SkillRegistry protocol). |
| `config` | `Optional[MemoryConfig]` | `None` | Optional memory configuration; defaults to ``MemoryConfig()``. |
| `cross_domain_router` | `Optional[CrossDomainRouter]` | `None` | Optional router for multi-agent memory sharing. |
| `user_memory_store` | `UserMemoryStore \| None` | `None` | Optional independently-owned user knowledge store. |
| `extraction_client` | `Any \| None` | `None` | Optional client used for bounded user-knowledge extraction. |
| `brain_service` | `Any \| None` | `None` | Optional injected tenant-bound brain service. |
| `extraction_client_factory` | `Callable[[], Any] \| None` | `None` |  |
| `user_embedding_provider` | `Any \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `intentions` | `IntentionStore \| None` |  |
| `consolidator` | `UserConsolidator \| None` |  |

### Method `UnifiedMemoryManager.configure`

Initialise all non-None subsystems, then hand over the forgets still queued.

Calls ``configure(**kwargs)`` on each subsystem that exposes it.
Subsystems that lack a ``configure`` method are silently skipped.
Derived-page invalidations a committed forget left queued — its
hand-off failed, or the process stopped before it ran — are then
processed (:meth:`process_pending_forgets`); that step never fails
the configuration.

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
returned as an empty string. Episodic warnings include only this
requesting user's failures across sessions; an anonymous call gets no
warning text because the cached lookup cannot require an unset user,
so agent-level failures are excluded on this legacy path.

`get_context_for_query(query: str, user_id: str, session_id: str) -> MemoryContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Current user query — used for semantic similarity search. |
| `user_id` | `str` |  | User identifier for conversation history lookup. |
| `session_id` | `str` |  | Session identifier for conversation history lookup. |

Returns: `MemoryContext` — ``MemoryContext`` assembled within the configured token budget.

### Method `UnifiedMemoryManager.prepare_context`

Retrieve enabled supplementary capabilities under an immutable request scope.

Unlike :meth:`get_context_for_query`, this agent-owned path never retrieves
conversation history.  The host already owns hydrated history and adding it
here would create a second, unguarded history source.

`prepare_context(query: str, *, scope: MemoryRequestScope) -> MemoryContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Current user query used for scoped retrieval. |
| `scope` | `MemoryRequestScope` |  | Server-resolved immutable request identity. |

Returns: `MemoryContext` — One bounded supplementary context assembled from complete candidates.

### Method `UnifiedMemoryManager.commit_memory_exposure`

Mint and retain the complete final-delivery manifest for review admission.

Only versioned episodic references can be reviewed by this feature. User facts,
skills, and the phase-one text-only brain service remain contextual data without
dynamics attribution.

`commit_memory_exposure(context: MemoryContext, *, scope: MemoryRequestScope) -> MemoryContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `MemoryContext` |  |  |
| `scope` | `MemoryRequestScope` |  |  |

Returns: `MemoryContext`

### Method `UnifiedMemoryManager.activate_memory_exposure`

Make a manifest reviewable only after its provider response completed.

`activate_memory_exposure(exposure_id: str, scope: MemoryRequestScope) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exposure_id` | `str` |  |  |
| `scope` | `MemoryRequestScope` |  |  |

Returns: `bool`

### Method `UnifiedMemoryManager.deactivate_memory_exposure`

Reject later events for a manifest after its invocation has been admitted.

The manifest is released, not retained: an unknown ID is rejected by ``activate_memory_exposure`` and by tool
events, so the registry does not grow with every invocation.

`deactivate_memory_exposure(exposure_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exposure_id` | `str` |  |  |

### Method `UnifiedMemoryManager.discard_memory_exposure`

Invalidate a provider-failed or cancelled manifest without revealing its refs.

`discard_memory_exposure(exposure_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exposure_id` | `str` |  |  |

### Method `UnifiedMemoryManager.record_event`

Route an observed event to its owning stores without replaying tool attempts.

A response without verified outcome evidence becomes one PARTIAL episodic
record.  An executed tool attempt becomes one TOOL_EXECUTION episode (FEAT-889
R8) and, when it failed while citing delivered memory, a review of that memory.
User extraction is independent of episodic recording and preserves any durable
write failures in the returned receipt.

`record_event(event: MemoryEvent) -> MemoryWriteReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `MemoryEvent` |  | Validated, scoped observation from one request lifecycle. |

Returns: `MemoryWriteReceipt` — A receipt describing only durable effects and recorded failures.

### Method `UnifiedMemoryManager.forget_user_knowledge`

Forget one user fact and hand the brain knowledge derived from it to the brain (FEAT-889 R7).

The forget commits first, queuing its source episodes — the fact's ``episode:`` evidence and the
response episode of each ``event:`` evidence — under the requesting principal. Every entry that
principal has queued, this forget's and any an earlier hand-off left behind, is then handed over
(:meth:`_forget_source_episodes`): the principal's own episodes are marked ``forgotten``, so they
are never consolidated again, and the agent's own brain deletes the pages they were consolidated
into on its next drain (:meth:`BrainService.drain_forgotten`), under its scheduler lease. A failure
there leaves the entries queued for the principal's next forget or the next
:meth:`configure`, and never undoes or fails the committed forget. Entries are keyed by the
principal that queued them, so another user's forget never reaches them.

`forget_user_knowledge(command: UserKnowledgeCommand, *, scope: MemoryRequestScope) -> UserMemoryReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `UserKnowledgeCommand` |  | Revision-checked forget command. |
| `scope` | `MemoryRequestScope` |  | Trusted principal of the request. |

Returns: `UserMemoryReceipt` — The durable user-memory receipt.

Raises:

- `ValueError` — If user memory is not enabled or the command is not a forget.

### Method `UnifiedMemoryManager.process_pending_forgets`

Hand over every principal's queued derived-page invalidations (FEAT-889 R7). Never raises.

Recovers the hand-offs a committed forget could not finish — a transient failure, or a stop
before it ran — without waiting for the same user to forget again. Each principal is handled
on its own, so one whose episodes keep failing never holds up another.

`process_pending_forgets() -> int`

Returns: `int` — Number of episodes marked ``forgotten``.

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

## Alias `UserConsolidator`

Re-exported from [`parrot.memory.user.consolidation.UserConsolidator`](API-Reference-parrot.memory.user.consolidation).

## Alias `UserKnowledge`

Re-exported from [`parrot.memory.user.models.UserKnowledge`](API-Reference-parrot.memory.user.models).

## Alias `UserKnowledgeCommand`

Re-exported from [`parrot.memory.user.models.UserKnowledgeCommand`](API-Reference-parrot.memory.user.models).

## Alias `UserMemoryReceipt`

Re-exported from [`parrot.memory.user.models.UserMemoryReceipt`](API-Reference-parrot.memory.user.models).

## Alias `UserMemoryStore`

Re-exported from [`parrot.memory.user.store.UserMemoryStore`](API-Reference-parrot.memory.user.store).

## Alias `build_tool_signal`

Re-exported from [`parrot.memory.agent_memory.attribution.build_tool_signal`](API-Reference-parrot.memory.agent_memory.attribution).

## Alias `extract_user_knowledge`

Re-exported from [`parrot.memory.user.extraction.extract_user_knowledge`](API-Reference-parrot.memory.user.extraction).

## Attribute `logger`

## Alias `recall_scopes`

Re-exported from [`parrot.memory.episodic.visibility.recall_scopes`](API-Reference-parrot.memory.episodic.visibility).

## Alias `response_episode_id`

Re-exported from [`parrot.memory.agent_memory.models.response_episode_id`](API-Reference-parrot.memory.agent_memory.models).

## Alias `tool_error_signature`

Re-exported from [`parrot.memory.agent_memory.attribution.tool_error_signature`](API-Reference-parrot.memory.agent_memory.attribution).

## Alias `validate_citation`

Re-exported from [`parrot.memory.agent_memory.attribution.validate_citation`](API-Reference-parrot.memory.agent_memory.attribution).

## Alias `visible_to_scope`

Re-exported from [`parrot.memory.episodic.visibility.visible_to_scope`](API-Reference-parrot.memory.episodic.visibility).
