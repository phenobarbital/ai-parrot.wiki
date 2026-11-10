# parrot_tools.legal

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-tools/src/parrot_tools/legal/__init__.py)

Legal domain toolkit package.

Houses the BOE (Boletín Oficial del Estado) integration for the Legal Norms
Graph feature (FEAT-449): identifier utilities, the consolidated-XML parser,
and the ``ExtractDataSource`` implementation used to feed
``OntologyRefreshPipeline``.

Also registers the ``"ontology_legal"`` wiki backend (FEAT-449 M7, R16) at
import time — the read-only FEAT-450 namespace adapter over the legal
ontology tenant. Guarded so this package still imports if the core wiki
plane is unavailable (satellites must degrade gracefully, never hard-fail
on an optional core surface).

## Alias `OntologyLegalWikiStore`

Re-exported from [`parrot_tools.legal.wiki_store.OntologyLegalWikiStore`](API-Reference-parrot_tools.legal.wiki_store).
