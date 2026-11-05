# parrot.memory.dream

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/memory/dream/__init__.py)

Dream-cycle package: episodic -> wiki brain consolidation (FEAT-390).

Exposes the data models, persistence helpers, and pipeline classes for the
dream-cycle. See ``sdd/specs/dream-cycle-brain-consolidation.spec.md`` for
the full design.

Exports are resolved lazily (PEP 562), mirroring ``parrot.knowledge.wiki``'s
own lazy-export pattern: ``BrainStore`` depends on the wiki retrieval plane
(``aiosqlite``-backed ``SQLiteWikiStore``), and importing this package must
NOT pull that plane in for callers who only need the dream models — nor for
callers of ``parrot.memory`` who never touch the brain at all (post-review
fix, code-reviewer finding on FEAT-390: eager imports here were reachable
from ``import parrot.memory`` unconditionally).

## Submodules

- [`parrot.memory.dream.brain`](API-Reference-parrot.memory.dream.brain)
- [`parrot.memory.dream.models`](API-Reference-parrot.memory.dream.models)
- [`parrot.memory.dream.runner`](API-Reference-parrot.memory.dream.runner)
- [`parrot.memory.dream.scheduler`](API-Reference-parrot.memory.dream.scheduler)
