# parrot.memory.unified.mixin

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/memory/unified/mixin.py)

LongTermMemoryMixin — opt-in unified long-term memory for any bot/agent.

Wires UnifiedMemoryManager into the agent lifecycle:
- ``_configure_long_term_memory()`` — call from the agent's ``configure()``
- ``get_memory_context()`` — call before LLM invocation to inject context
- ``_post_response_memory_hook()`` — call after response to record interaction

## Alias `BrainStore`

Re-exported from [`parrot.memory.dream.BrainStore`](API-Reference-parrot.memory.dream).

## Alias `DreamScheduler`

Re-exported from [`parrot.memory.dream.DreamScheduler`](API-Reference-parrot.memory.dream).

## Class `LongTermMemoryMixin`

Single opt-in mixin for long-term memory in any bot/agent.

Provides unified episodic + skill + conversation memory without
requiring the bot to manage individual subsystems.

MRO note: place before ``AbstractBot`` (or ``Agent``) in the class
definition so this mixin's methods take priority in the resolution order:

    class MyAgent(LongTermMemoryMixin, Agent):
        enable_long_term_memory = True

Configuration attributes (override in the subclass or via kwargs):
    enable_long_term_memory: Master toggle — all methods are no-ops when False.
    episodic_inject_warnings: Retrieve past failure warnings.
    episodic_auto_record: Record interactions to episodic memory.
    episodic_max_warnings: Maximum failure warnings per context.
    skill_inject_context: Retrieve relevant skills into context.
    skill_auto_extract: Auto-extract skills from successful interactions.
    skill_expose_tools: Register skill tools with the agent's tool manager.
    skill_max_context: Maximum skills per context.
    memory_max_context_tokens: Total token budget for assembled context.
    enable_brain: Master toggle for the dream cycle (FEAT-390) —
        episodic-to-wiki brain consolidation. All brain/dream objects
        are no-ops (never constructed) when False.
    dream_interval_hours: Hours between dream cycles.
    dream_importance_threshold: Minimum episode importance eligible
        for consolidation (episodes with a lesson are always eligible).
    brain_storage_dir: Directory for the agent's brain wiki; defaults
        to ``~/.parrot/brains/<agent_id>``.
    brain_promote_to_org: Also maintain an org-level brain wiki and
        promote reinforced pages into it.
    org_promotion_cycles: Distinct-cycle reinforcement threshold before
        a page is promoted to the org wiki.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `enable_long_term_memory` | `bool` |  |
| `episodic_inject_warnings` | `bool` |  |
| `episodic_auto_record` | `bool` |  |
| `episodic_max_warnings` | `int` |  |
| `skill_inject_context` | `bool` |  |
| `skill_auto_extract` | `bool` |  |
| `skill_expose_tools` | `bool` |  |
| `skill_max_context` | `int` |  |
| `memory_max_context_tokens` | `int` |  |
| `enable_brain` | `bool` |  |
| `dream_interval_hours` | `float` |  |
| `dream_importance_threshold` | `int` |  |
| `brain_storage_dir` | `str \| None` |  |
| `brain_promote_to_org` | `bool` |  |
| `org_promotion_cycles` | `int` |  |

### Method `LongTermMemoryMixin.get_memory_context`

Return assembled memory context as an injectable prompt string.

`get_memory_context(query: str, user_id: str, session_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Current user query for semantic retrieval. |
| `user_id` | `str` |  | User identifier for conversation history. |
| `session_id` | `str` |  | Session identifier for conversation history. |

Returns: `str` — Formatted multi-section string ready for system prompt injection, or empty string when memory is disabled or not configured.

## Alias `MemoryConfig`

Re-exported from [`parrot.memory.unified.models.MemoryConfig`](API-Reference-parrot.memory.unified.models).

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Alias `UnifiedMemoryManager`

Re-exported from [`parrot.memory.unified.manager.UnifiedMemoryManager`](API-Reference-parrot.memory.unified.manager).

## Attribute `logger`
