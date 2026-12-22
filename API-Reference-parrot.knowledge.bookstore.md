# parrot.knowledge.bookstore

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/bookstore/__init__.py)

Bookstore — a personal indexed library of books over PageIndex.

Books (PDF / EPUB / Markdown / plain text) are indexed as PageIndex
hierarchical trees (chapters / sections / page ranges) and catalogued
with a per-book "ficha" (:class:`BookCard`) stored in a SQLite + FTS5
catalog, so an agent can first ask *which book covers topic X* cheaply
and only then drill into the right book's tree.

Data lives per scope under ``<scope>/.parrot/library/``:

- ``library.db`` — the catalog (``books`` table + ``books_fts``).
- ``trees/`` — the :class:`~parrot.knowledge.pageindex.toolkit.PageIndexToolkit`
  storage dir (``<slug>.json`` lean trees + ``<slug>/*.md`` sidecars).

Agent surface: :class:`BookstoreToolkit` (read-only, ten ``bookstore_*``
tools — FEAT-533 adds ``related_books``/``communities``/
``get_community``). Management surface: the ``bookstore`` CLI
(``add`` / ``add-folder`` / ``list`` / ``show`` / ``search`` / ``toc`` /
``related`` / ``relate`` / ``communities`` / ``export-wiki`` /
``remove`` / ``mcp``).

Imports here are deliberately light — no ``parrot.mcp`` / navconfig
chains at module import time (stdout purity for the MCP server).

## Alias `BookCard`

Re-exported from [`parrot.knowledge.bookstore.models.BookCard`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `BookCommunity`

Re-exported from [`parrot.knowledge.bookstore.models.BookCommunity`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `BookRelation`

Re-exported from [`parrot.knowledge.bookstore.models.BookRelation`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `CardDraft`

Re-exported from [`parrot.knowledge.bookstore.models.CardDraft`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `CommunityLabelDraft`

Re-exported from [`parrot.knowledge.bookstore.models.CommunityLabelDraft`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `Genre`

Re-exported from [`parrot.knowledge.bookstore.models.Genre`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `LibraryLocation`

Re-exported from [`parrot.knowledge.bookstore.config.LibraryLocation`](API-Reference-parrot.knowledge.bookstore.config).

## Alias `REL_WEIGHTS`

Re-exported from [`parrot.knowledge.bookstore.models.REL_WEIGHTS`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `RelateSummary`

Re-exported from [`parrot.knowledge.bookstore.models.RelateSummary`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `RelationDraft`

Re-exported from [`parrot.knowledge.bookstore.models.RelationDraft`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `RelationJudgement`

Re-exported from [`parrot.knowledge.bookstore.models.RelationJudgement`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `RelationKind`

Re-exported from [`parrot.knowledge.bookstore.models.RelationKind`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `SYMMETRIC_RELS`

Re-exported from [`parrot.knowledge.bookstore.models.SYMMETRIC_RELS`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `TocEntry`

Re-exported from [`parrot.knowledge.bookstore.models.TocEntry`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `resolve_locations`

Re-exported from [`parrot.knowledge.bookstore.config.resolve_locations`](API-Reference-parrot.knowledge.bookstore.config).
