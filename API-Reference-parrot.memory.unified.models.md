# parrot.memory.unified.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/memory/unified/models.py)

Unified Memory data models for the long-term memory layer.

Provides:
- MemoryContext: assembled context from all memory subsystems
- MemoryConfig: configuration for UnifiedMemoryManager

## Class `MemoryConfig`

Configuration for UnifiedMemoryManager.

Controls which subsystems are enabled, token budget allocation,
and per-subsystem limits.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enable_episodic` | `bool` | `True` | Enable episodic memory retrieval and recording |
| `enable_skills` | `bool` | `True` | Enable skill registry retrieval |
| `enable_conversation` | `bool` | `True` | Enable conversation history retrieval |
| `enable_brain` | `bool` | `False` | Enable brain-wiki (dream cycle) retrieval — FEAT-390 |
| `max_context_tokens` | `int` | `2000` | Maximum total tokens for assembled context |
| `episodic_max_warnings` | `int` | `3` | Maximum number of episodic warnings to retrieve |
| `skill_max_context` | `int` | `3` | Maximum number of skills to include in context |
| `episodic_weight` | `float` | `0.3` | Fraction of token budget for episodic warnings |
| `skill_weight` | `float` | `0.3` | Fraction of token budget for relevant skills |
| `conversation_weight` | `float` | `0.4` | Fraction of token budget for conversation history |
| `brain_weight` | `float` | `0.2` | Fraction of token budget for brain-wiki knowledge (FEAT-390) |
| `skill_auto_extract` | `bool` | `False` | Automatically extract skills from successful interactions (expensive) |

## Class `MemoryContext`

Assembled context from all memory subsystems.

Holds the text sections retrieved from episodic memory,
skill registry, and conversation history, along with
token accounting for budget enforcement.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `episodic_warnings` | `str` | `''` | Past failure lessons from episodic memory |
| `relevant_skills` | `str` | `''` | Applicable skills from the skill registry |
| `conversation_summary` | `str` | `''` | Recent conversation turns |
| `semantic_knowledge` | `str` | `''` | Distilled long-term knowledge from the agent's brain wiki (FEAT-390) |
| `tokens_used` | `int` | `0` | Total tokens consumed by assembled context |
| `tokens_budget` | `int` | `2000` | Maximum token budget for context |

### Method `MemoryContext.to_prompt_string`

Format as injectable system prompt sections.

Only non-empty sections are included.  Each section is wrapped
in descriptive XML tags so the LLM can distinguish memory types.

`to_prompt_string() -> str`

Returns: `str` — Formatted string ready for injection into a system prompt.
