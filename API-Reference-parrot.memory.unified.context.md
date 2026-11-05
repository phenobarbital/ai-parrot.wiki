# parrot.memory.unified.context

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/memory/unified/context.py)

Context assembler for unified memory — priority-based token budgeting.

Assembles context from multiple memory subsystems (episodic, skills,
conversation) while respecting a configurable token budget.

## Class `ContextAssembler`

Assembles context from multiple sources within a token budget.

Priority order (highest first):
1. Episodic failure warnings — critical for avoiding past mistakes
2. Relevant skills — applicable knowledge
3. Conversation history — recent turns (truncated from oldest)

Each section gets a weight-based allocation from the total budget.
Unused budget from empty sections rolls forward to the next priority.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MemoryConfig \| None` | `None` | Optional MemoryConfig; defaults to MemoryConfig() if omitted. |

### Method `ContextAssembler.assemble`

Assemble context respecting token budget.

Sections are filled in priority order.  Any budget left over from an
empty (or smaller-than-allocation) section is carried forward and
added to the remaining sections' budgets proportionally.

`assemble(episodic_warnings: str = '', relevant_skills: str = '', conversation: str = '', semantic_knowledge: str = '') -> MemoryContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episodic_warnings` | `str` | `''` | Past failure lessons from episodic memory. |
| `relevant_skills` | `str` | `''` | Applicable skills from the skill registry. |
| `conversation` | `str` | `''` | Recent conversation turns. |
| `semantic_knowledge` | `str` | `''` | Distilled long-term knowledge from the agent's brain wiki (FEAT-390); budgeted at ``config.brain_weight``. Empty by default, so 3-argument call sites behave exactly as before. |

Returns: `MemoryContext` — MemoryContext with filled sections and accurate token accounting.

## Alias `MemoryConfig`

Re-exported from [`parrot.memory.unified.models.MemoryConfig`](API-Reference-parrot.memory.unified.models).

## Alias `MemoryContext`

Re-exported from [`parrot.memory.unified.models.MemoryContext`](API-Reference-parrot.memory.unified.models).

## Attribute `logger`
