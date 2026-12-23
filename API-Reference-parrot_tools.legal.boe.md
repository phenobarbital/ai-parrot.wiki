# parrot_tools.legal.boe

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/legal/boe/__init__.py)

BOE (Boletin Oficial del Estado) integration for the Legal Norms Graph.

Houses the consolidated-legislation XML parser (``parser.py``) and its
Pydantic record models (``models.py``), the ``BOEDataSource``
``ExtractDataSource`` implementation (``datasource.py``), and the
``sync_boe`` entrypoint (``sync.py``) for FEAT-449 Sprint 1.

Importing this package registers ``"boe"`` with ``DataSourceFactory`` at
import time, so ``OntologyRefreshPipeline`` can resolve it without any
factory modification.

## Alias `ArticleHit`

Re-exported from [`parrot_tools.legal.boe.models.ArticleHit`](API-Reference-parrot_tools.legal.boe.models).

## Alias `BOEDataSource`

Re-exported from [`parrot_tools.legal.boe.datasource.BOEDataSource`](API-Reference-parrot_tools.legal.boe.datasource).

## Alias `HASH_NORM_VERSION`

Re-exported from [`parrot_tools.legal.boe.hashing.HASH_NORM_VERSION`](API-Reference-parrot_tools.legal.boe.hashing).

## Alias `normalize_for_hash`

Re-exported from [`parrot_tools.legal.boe.hashing.normalize_for_hash`](API-Reference-parrot_tools.legal.boe.hashing).

## Alias `seal_hash`

Re-exported from [`parrot_tools.legal.boe.hashing.seal_hash`](API-Reference-parrot_tools.legal.boe.hashing).

## Alias `search_articles`

Re-exported from [`parrot_tools.legal.boe.queries.search_articles`](API-Reference-parrot_tools.legal.boe.queries).

## Alias `sync_boe`

Re-exported from [`parrot_tools.legal.boe.sync.sync_boe`](API-Reference-parrot_tools.legal.boe.sync).
