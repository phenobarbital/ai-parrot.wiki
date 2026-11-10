# parrot.knowledge.wiki.ledger.sdd_ingest

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/sdd_ingest.py)

SDD Graph Ingestion — parse SDD specs and task indexes into the ledger graph.

Scans `sdd/specs/*.spec.md` and `sdd/tasks/index/*.json` in the main checkout
and projects them into the wiki/ledger graph as `spec:` and `task:` nodes with
`implements`, `blocks`, and `touches` edges.

Implements spec §3 Module 7.

## Alias `DocTaxonomy`

Re-exported from [`parrot.knowledge.wiki.ledger.sdd_meta.DocTaxonomy`](API-Reference-parrot.knowledge.wiki.ledger.sdd_meta).

## Alias `LedgerStore`

Re-exported from [`parrot.knowledge.wiki.ledger.store.LedgerStore`](API-Reference-parrot.knowledge.wiki.ledger.store).

## Class `SDDGraphIngest`

Parses SDD specs and task indexes into graph pages and edges.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `'LedgerStore'` |  | LedgerStore instance for writing pages and edges. |
| `shared_root` | `Path` |  | Shared repository root directory. |

### Method `SDDGraphIngest.ingest_all`

Ingest all specs, tasks, and dependency/file edges.

Makes repeated ingestion idempotent through LedgerStore connection-scoped writers.

`ingest_all() -> dict[str, int]`

Returns: `dict[str, int]` — Stats dict: {'specs': N, 'tasks': M, 'edges': E}.

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Attribute `logger`

## Alias `parse_spec_meta`

Re-exported from [`parrot.knowledge.wiki.ledger.sdd_meta.parse`](API-Reference-parrot.knowledge.wiki.ledger.sdd_meta).

## Alias `parse_taxonomy`

Re-exported from [`parrot.knowledge.wiki.ledger.sdd_meta.parse_taxonomy`](API-Reference-parrot.knowledge.wiki.ledger.sdd_meta).
