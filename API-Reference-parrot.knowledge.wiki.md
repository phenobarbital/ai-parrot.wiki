# parrot.knowledge.wiki

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/__init__.py)

parrot.knowledge.wiki — LLM Wiki: Persistent Knowledge Base (FEAT-260).

Implements Karpathy's 3-layer LLM Wiki architecture, optimised for
machine retrieval (tools and LLMs) rather than human-readable storage:

- **Raw Sources** — :class:`SourceCollectionManager` tracks ingested
  documents with SHA-1 hash + mtime staleness detection (persisted in
  the wiki's SQLite plane).
- **Wiki Pages** — structured by PageIndex at ingest time, then served
  from :class:`WikiStore` — a single-file SQLite retrieval plane
  (FTS5/BM25 + optional embedding cosine + typed edges) — with
  token-budgeted context packing (:func:`pack_results`) and
  progressive disclosure.
- **Schema** — open-string categories/relations in the machine plane;
  OKF ontology extensions retained at the export boundary.

Public API::

    from parrot.knowledge.wiki import (
        LLMWikiToolkit,
        WikiConfig,
        WikiPageCategory,
        SourceManifestEntry,
        WikiSearchResult,
        WikiLintReport,
        SourceCollectionManager,
        WikiBookkeeper,
        WikiCombinedSearch,
        WikiIngestOrchestrator,
        IngestReport,
        WikiStore,
        WikiPageRecord,
        PackedContext,
        pack_results,
    )

Exports are resolved lazily (PEP 562) so lightweight consumers — the
``wikitoolkit`` CLI and the Claude Code integration hook — can import
the retrieval plane (``store``/``search``/``context``/``export``)
without pulling in the agent framework behind
:class:`LLMWikiToolkit`.

## Submodules

- [`parrot.knowledge.wiki.actor`](API-Reference-parrot.knowledge.wiki.actor)
- [`parrot.knowledge.wiki.arango_sources`](API-Reference-parrot.knowledge.wiki.arango_sources)
- [`parrot.knowledge.wiki.arango_store`](API-Reference-parrot.knowledge.wiki.arango_store)
- [`parrot.knowledge.wiki.bookkeeper`](API-Reference-parrot.knowledge.wiki.bookkeeper)
- [`parrot.knowledge.wiki.charter`](API-Reference-parrot.knowledge.wiki.charter)
- [`parrot.knowledge.wiki.claude_code`](API-Reference-parrot.knowledge.wiki.claude_code)
- [`parrot.knowledge.wiki.cli`](API-Reference-parrot.knowledge.wiki.cli)
- [`parrot.knowledge.wiki.codex`](API-Reference-parrot.knowledge.wiki.codex)
- [`parrot.knowledge.wiki.coding_agents`](API-Reference-parrot.knowledge.wiki.coding_agents)
- [`parrot.knowledge.wiki.context`](API-Reference-parrot.knowledge.wiki.context)
- [`parrot.knowledge.wiki.decisions`](API-Reference-parrot.knowledge.wiki.decisions)
- [`parrot.knowledge.wiki.documents`](API-Reference-parrot.knowledge.wiki.documents)
- [`parrot.knowledge.wiki.entities`](API-Reference-parrot.knowledge.wiki.entities)
- [`parrot.knowledge.wiki.entity_cli`](API-Reference-parrot.knowledge.wiki.entity_cli)
- [`parrot.knowledge.wiki.entry`](API-Reference-parrot.knowledge.wiki.entry)
- [`parrot.knowledge.wiki.execution`](API-Reference-parrot.knowledge.wiki.execution)
- [`parrot.knowledge.wiki.experience`](API-Reference-parrot.knowledge.wiki.experience)
- [`parrot.knowledge.wiki.export`](API-Reference-parrot.knowledge.wiki.export)
- [`parrot.knowledge.wiki.federation`](API-Reference-parrot.knowledge.wiki.federation)
- [`parrot.knowledge.wiki.file_store`](API-Reference-parrot.knowledge.wiki.file_store)
- [`parrot.knowledge.wiki.file_suffixes`](API-Reference-parrot.knowledge.wiki.file_suffixes)
- [`parrot.knowledge.wiki.glossary`](API-Reference-parrot.knowledge.wiki.glossary)
- [`parrot.knowledge.wiki.google`](API-Reference-parrot.knowledge.wiki.google)
- [`parrot.knowledge.wiki.identity`](API-Reference-parrot.knowledge.wiki.identity)
- [`parrot.knowledge.wiki.inbox`](API-Reference-parrot.knowledge.wiki.inbox)
- [`parrot.knowledge.wiki.ingest`](API-Reference-parrot.knowledge.wiki.ingest)
- [`parrot.knowledge.wiki.jira_render`](API-Reference-parrot.knowledge.wiki.jira_render)
- [`parrot.knowledge.wiki.jira_sync`](API-Reference-parrot.knowledge.wiki.jira_sync)
- [`parrot.knowledge.wiki.languages`](API-Reference-parrot.knowledge.wiki.languages)
- [`parrot.knowledge.wiki.lazy_commands`](API-Reference-parrot.knowledge.wiki.lazy_commands)
- [`parrot.knowledge.wiki.ledger`](API-Reference-parrot.knowledge.wiki.ledger)
- [`parrot.knowledge.wiki.llm_resolve`](API-Reference-parrot.knowledge.wiki.llm_resolve)
- [`parrot.knowledge.wiki.mcp_server`](API-Reference-parrot.knowledge.wiki.mcp_server)
- [`parrot.knowledge.wiki.models`](API-Reference-parrot.knowledge.wiki.models)
- [`parrot.knowledge.wiki.obsidian_sync`](API-Reference-parrot.knowledge.wiki.obsidian_sync)
- [`parrot.knowledge.wiki.operations`](API-Reference-parrot.knowledge.wiki.operations)
- [`parrot.knowledge.wiki.postgres_store`](API-Reference-parrot.knowledge.wiki.postgres_store)
- [`parrot.knowledge.wiki.procedure`](API-Reference-parrot.knowledge.wiki.procedure)
- [`parrot.knowledge.wiki.project`](API-Reference-parrot.knowledge.wiki.project)
- [`parrot.knowledge.wiki.remote`](API-Reference-parrot.knowledge.wiki.remote)
- [`parrot.knowledge.wiki.remote_cli`](API-Reference-parrot.knowledge.wiki.remote_cli)
- [`parrot.knowledge.wiki.repo_build`](API-Reference-parrot.knowledge.wiki.repo_build)
- [`parrot.knowledge.wiki.repo_cache`](API-Reference-parrot.knowledge.wiki.repo_cache)
- [`parrot.knowledge.wiki.repo_scan`](API-Reference-parrot.knowledge.wiki.repo_scan)
- [`parrot.knowledge.wiki.review`](API-Reference-parrot.knowledge.wiki.review)
- [`parrot.knowledge.wiki.roblox`](API-Reference-parrot.knowledge.wiki.roblox)
- [`parrot.knowledge.wiki.runtime`](API-Reference-parrot.knowledge.wiki.runtime)
- [`parrot.knowledge.wiki.schema`](API-Reference-parrot.knowledge.wiki.schema)
- [`parrot.knowledge.wiki.search`](API-Reference-parrot.knowledge.wiki.search)
- [`parrot.knowledge.wiki.serve`](API-Reference-parrot.knowledge.wiki.serve)
- [`parrot.knowledge.wiki.sources`](API-Reference-parrot.knowledge.wiki.sources)
- [`parrot.knowledge.wiki.sources_backend`](API-Reference-parrot.knowledge.wiki.sources_backend)
- [`parrot.knowledge.wiki.standup`](API-Reference-parrot.knowledge.wiki.standup)
- [`parrot.knowledge.wiki.store`](API-Reference-parrot.knowledge.wiki.store)
- [`parrot.knowledge.wiki.structural`](API-Reference-parrot.knowledge.wiki.structural)
- [`parrot.knowledge.wiki.symbols`](API-Reference-parrot.knowledge.wiki.symbols)
- [`parrot.knowledge.wiki.sync`](API-Reference-parrot.knowledge.wiki.sync)
- [`parrot.knowledge.wiki.timing`](API-Reference-parrot.knowledge.wiki.timing)
- [`parrot.knowledge.wiki.transport`](API-Reference-parrot.knowledge.wiki.transport)
- [`parrot.knowledge.wiki.triage`](API-Reference-parrot.knowledge.wiki.triage)
- [`parrot.knowledge.wiki.usage_operations`](API-Reference-parrot.knowledge.wiki.usage_operations)
- [`parrot.knowledge.wiki.vault_scan`](API-Reference-parrot.knowledge.wiki.vault_scan)
