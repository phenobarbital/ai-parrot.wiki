# parrot.memory

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/memory/__init__.py)

Conversation memory package.

Every export resolves lazily (PEP 562). Importing any submodule (``parrot.memory.dynamics.models``, say) runs this
package first. An eager import here loaded the whole storage stack and the navconfig bootstrap into every consumer,
including the import-light ``parrot sdd`` helpers in a repository without ``env/`` (issue:f82571ff889e).

## Alias `AgentMemory`

Re-exported from [`parrot.memory.agent.AgentMemory`](API-Reference-parrot.memory.agent).

## Alias `AgentMemoryMixin`

Re-exported from [`parrot.memory.agent_memory.AgentMemoryMixin`](API-Reference-parrot.memory.agent_memory).

## Alias `AnswerMemory`

Re-exported from [`parrot.memory.agent.AnswerMemory`](API-Reference-parrot.memory.agent).

## Alias `BrainStore`

Re-exported from [`parrot.memory.dream.BrainStore`](API-Reference-parrot.memory.dream).

## Alias `BusTurnPublisher`

Re-exported from [`parrot.memory.persistence.BusTurnPublisher`](API-Reference-parrot.memory.persistence).

## Alias `CONVERSATION_DELETED_TOPIC`

Re-exported from [`parrot.memory.persistence.CONVERSATION_DELETED_TOPIC`](API-Reference-parrot.memory.persistence).

## Alias `CompactionCommit`

Re-exported from [`parrot.memory.compaction.CompactionCommit`](API-Reference-parrot.memory.compaction).

## Alias `CompactionResult`

Re-exported from [`parrot.memory.compaction.CompactionResult`](API-Reference-parrot.memory.compaction).

## Alias `ContextAssembler`

Re-exported from [`parrot.memory.unified.ContextAssembler`](API-Reference-parrot.memory.unified).

## Alias `ContextBudget`

Re-exported from [`parrot.memory.compaction.ContextBudget`](API-Reference-parrot.memory.compaction).

## Alias `ConversationHistory`

Re-exported from [`parrot.memory.abstract.ConversationHistory`](API-Reference-parrot.memory.abstract).

## Alias `ConversationMemory`

Re-exported from [`parrot.memory.abstract.ConversationMemory`](API-Reference-parrot.memory.abstract).

## Alias `ConversationTurn`

Re-exported from [`parrot.memory.abstract.ConversationTurn`](API-Reference-parrot.memory.abstract).

## Alias `DistilledKnowledge`

Re-exported from [`parrot.memory.dream.DistilledKnowledge`](API-Reference-parrot.memory.dream).

## Alias `DreamConfig`

Re-exported from [`parrot.memory.dream.DreamConfig`](API-Reference-parrot.memory.dream).

## Alias `DreamCycleReport`

Re-exported from [`parrot.memory.dream.DreamCycleReport`](API-Reference-parrot.memory.dream).

## Alias `DreamCycleRunner`

Re-exported from [`parrot.memory.dream.DreamCycleRunner`](API-Reference-parrot.memory.dream).

## Alias `DreamScheduler`

Re-exported from [`parrot.memory.dream.DreamScheduler`](API-Reference-parrot.memory.dream).

## Alias `DreamState`

Re-exported from [`parrot.memory.dream.DreamState`](API-Reference-parrot.memory.dream).

## Alias `EpisodicMemoryStore`

Re-exported from [`parrot.memory.episodic.EpisodicMemoryStore`](API-Reference-parrot.memory.episodic).

## Alias `EpisodicMemoryToolkit`

Re-exported from [`parrot.memory.episodic.EpisodicMemoryToolkit`](API-Reference-parrot.memory.episodic).

## Alias `FileConversationMemory`

Re-exported from [`parrot.memory.file.FileConversationMemory`](API-Reference-parrot.memory.file).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Alias `HydrationError`

Re-exported from [`parrot.memory.hydration.HydrationError`](API-Reference-parrot.memory.hydration).

## Alias `HydrationNotReadyError`

Re-exported from [`parrot.memory.hydration.HydrationNotReadyError`](API-Reference-parrot.memory.hydration).

## Alias `HydrationSource`

Re-exported from [`parrot.memory.hydration.HydrationSource`](API-Reference-parrot.memory.hydration).

## Alias `HydrationUnavailableError`

Re-exported from [`parrot.memory.hydration.HydrationUnavailableError`](API-Reference-parrot.memory.hydration).

## Alias `InMemoryConversation`

Re-exported from [`parrot.memory.mem.InMemoryConversation`](API-Reference-parrot.memory.mem).

## Alias `Limit`

Re-exported from [`parrot.memory.compaction.Limit`](API-Reference-parrot.memory.compaction).

## Alias `LocalSequenceAllocator`

Re-exported from [`parrot.memory.hydration.LocalSequenceAllocator`](API-Reference-parrot.memory.hydration).

## Alias `MemoryConfig`

Re-exported from [`parrot.memory.unified.MemoryConfig`](API-Reference-parrot.memory.unified).

## Alias `MemoryContext`

Re-exported from [`parrot.memory.unified.MemoryContext`](API-Reference-parrot.memory.unified).

## Alias `MessagePart`

Re-exported from [`parrot.memory.parts.MessagePart`](API-Reference-parrot.memory.parts).

## Alias `OmissionStore`

Re-exported from [`parrot.memory.compaction.OmissionStore`](API-Reference-parrot.memory.compaction).

## Alias `RedisConversation`

Re-exported from [`parrot.memory.redis.RedisConversation`](API-Reference-parrot.memory.redis).

## Alias `RedisSequenceAllocator`

Re-exported from [`parrot.memory.hydration.RedisSequenceAllocator`](API-Reference-parrot.memory.hydration).

## Alias `SequenceAllocator`

Re-exported from [`parrot.memory.hydration.SequenceAllocator`](API-Reference-parrot.memory.hydration).

## Alias `SessionDeletedError`

Re-exported from [`parrot.memory.hydration.SessionDeletedError`](API-Reference-parrot.memory.hydration).

## Alias `TURN_COMPLETED_TOPIC`

Re-exported from [`parrot.memory.persistence.TURN_COMPLETED_TOPIC`](API-Reference-parrot.memory.persistence).

## Alias `TokenCount`

Re-exported from [`parrot.memory.compaction.TokenCount`](API-Reference-parrot.memory.compaction).

## Alias `TokenCounter`

Re-exported from [`parrot.memory.compaction.TokenCounter`](API-Reference-parrot.memory.compaction).

## Alias `ToolInvocation`

Re-exported from [`parrot.memory.compaction.ToolInvocation`](API-Reference-parrot.memory.compaction).

## Alias `ToolStatus`

Re-exported from [`parrot.memory.compaction.ToolStatus`](API-Reference-parrot.memory.compaction).

## Alias `TurnPresentation`

Re-exported from [`parrot.memory.persistence.TurnPresentation`](API-Reference-parrot.memory.persistence).

## Alias `TurnPublisher`

Re-exported from [`parrot.memory.persistence.TurnPublisher`](API-Reference-parrot.memory.persistence).

## Alias `TurnState`

Re-exported from [`parrot.memory.compaction.TurnState`](API-Reference-parrot.memory.compaction).

## Alias `TurnView`

Re-exported from [`parrot.memory.compaction.TurnView`](API-Reference-parrot.memory.compaction).

## Alias `UnifiedMemoryManager`

Re-exported from [`parrot.memory.unified.UnifiedMemoryManager`](API-Reference-parrot.memory.unified).

## Alias `compact_history`

Re-exported from [`parrot.memory.compaction.compact_history`](API-Reference-parrot.memory.compaction).

## Alias `load_state`

Re-exported from [`parrot.memory.dream.load_state`](API-Reference-parrot.memory.dream).

## Alias `render_history`

Re-exported from [`parrot.memory.render.render_history`](API-Reference-parrot.memory.render).

## Alias `render_parts_text`

Re-exported from [`parrot.memory.parts.render_parts_text`](API-Reference-parrot.memory.parts).

## Alias `save_state`

Re-exported from [`parrot.memory.dream.save_state`](API-Reference-parrot.memory.dream).

## Alias `turn_event_id`

Re-exported from [`parrot.memory.persistence.turn_event_id`](API-Reference-parrot.memory.persistence).
