# parrot_tools.multistoresearch

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/multistoresearch/__init__.py)

``MultiStoreSearch`` package (FEAT-379).

A package of ``SearchOrigin`` adapters (vector stores, PageIndex,
GraphIndex, ParrotWiki) plus ``MultiStoreSearchToolkit`` — the
agent-facing toolkit orchestrating them (``store_search``,
``batch_search``, ``fts_search``, ``list_search_origins``).

Clean-break migration note (TASK-1937): the legacy single-module tool
and its input-schema model (formerly ``multistoresearch.py``, briefly
``_legacy_tool.py`` during the module→package transition) have been
REMOVED — no deprecation shim. Use ``MultiStoreSearchToolkit`` instead.

## Alias `MultiStoreSearchToolkit`

Re-exported from [`parrot_tools.multistoresearch.toolkit.MultiStoreSearchToolkit`](API-Reference-parrot_tools.multistoresearch.toolkit).
