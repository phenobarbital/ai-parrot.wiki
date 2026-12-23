# parrot.knowledge.wiki.roblox

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/roblox/__init__.py)

Roblox platform integration for wikitoolkit (FEAT-532).

This package hosts two independent tracks described by
``sdd/specs/wikitoolkit-luau-roblox.spec.md``:

- Local project mapping (``project.py``, module 2): resolves Roblox
  ``require`` calls through ``sourcemap.json``/``default.project.json``.
- API plane acquisition/publication (``acquire.py``, ``render.py``,
  ``ingest.py``, modules 3-4): builds an independently generated,
  federated Roblox API wiki plane from the official API dump and
  creator-docs, with no LLM calls.

Deliberately minimal: importing this package must never perform network
I/O, construct an HTTP client, load a tree-sitter grammar, or touch the
filesystem. ``models.py`` (this task, TASK-2897) defines the typed
contracts shared by both tracks so they can be implemented independently
without editing each other's files.

## Submodules

- [`parrot.knowledge.wiki.roblox.acquire`](API-Reference-parrot.knowledge.wiki.roblox.acquire)
- [`parrot.knowledge.wiki.roblox.enrichment`](API-Reference-parrot.knowledge.wiki.roblox.enrichment)
- [`parrot.knowledge.wiki.roblox.enrichment_state`](API-Reference-parrot.knowledge.wiki.roblox.enrichment_state)
- [`parrot.knowledge.wiki.roblox.generations`](API-Reference-parrot.knowledge.wiki.roblox.generations)
- [`parrot.knowledge.wiki.roblox.ingest`](API-Reference-parrot.knowledge.wiki.roblox.ingest)
- [`parrot.knowledge.wiki.roblox.models`](API-Reference-parrot.knowledge.wiki.roblox.models)
- [`parrot.knowledge.wiki.roblox.project`](API-Reference-parrot.knowledge.wiki.roblox.project)
- [`parrot.knowledge.wiki.roblox.references`](API-Reference-parrot.knowledge.wiki.roblox.references)
- [`parrot.knowledge.wiki.roblox.render`](API-Reference-parrot.knowledge.wiki.roblox.render)
