# parrot.knowledge.wiki.inbox.processor

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/inbox/processor.py)

Crash-safe autonomous inbox processing with one asynchronous lock owner.

## Alias `AcquiredDocument`

Re-exported from [`parrot.knowledge.wiki.documents.AcquiredDocument`](API-Reference-parrot.knowledge.wiki.documents).

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `Charter`

Re-exported from [`parrot.knowledge.wiki.charter.Charter`](API-Reference-parrot.knowledge.wiki.charter).

## Alias `DocPageWriter`

Re-exported from [`parrot.knowledge.wiki.inbox.pages.DocPageWriter`](API-Reference-parrot.knowledge.wiki.inbox.pages).

## Alias `DocumentAcquirer`

Re-exported from [`parrot.knowledge.wiki.documents.DocumentAcquirer`](API-Reference-parrot.knowledge.wiki.documents).

## Alias `DocumentAcquisitionError`

Re-exported from [`parrot.knowledge.wiki.documents.DocumentAcquisitionError`](API-Reference-parrot.knowledge.wiki.documents).

## Alias `DocumentRef`

Re-exported from [`parrot.knowledge.wiki.documents.DocumentRef`](API-Reference-parrot.knowledge.wiki.documents).

## Alias `InboxClassifier`

Re-exported from [`parrot.knowledge.wiki.inbox.classify.InboxClassifier`](API-Reference-parrot.knowledge.wiki.inbox.classify).

## Alias `InboxDocResult`

Re-exported from [`parrot.knowledge.wiki.inbox.models.InboxDocResult`](API-Reference-parrot.knowledge.wiki.inbox.models).

## Class `InboxLockBusy`

The whole-run writer lock could not be acquired before its deadline.

## Class `InboxProcessor`

Compose the ordered per-document pipeline under one whole-run lock.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `runtime` | `InboxRuntime` |  |  |
| `today` | `date \| None` | `None` |  |

### Method `InboxProcessor.discover`

Discover safe originals recursively, record skips, sort and apply the limit.

`discover(*, limit: int | None) -> list[DocumentRef]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int \| None` |  |  |

Returns: `list[DocumentRef]`

### Method `InboxProcessor.run`

Hold the sole writer lock while processing isolated document outcomes.

`run(*, dry_run: bool = False, limit: int | None = None, force: bool = False, archive: bool = True) -> InboxRunReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dry_run` | `bool` | `False` |  |
| `limit` | `int \| None` | `None` |  |
| `force` | `bool` | `False` |  |
| `archive` | `bool` | `True` |  |

Returns: `InboxRunReport`

### Method `InboxProcessor.process_one`

Run acquire/triage/classify/link/persist/project/verify/archive in order.

`process_one(ref: DocumentRef, *, dry_run: bool, force: bool, archive: bool) -> InboxDocResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `DocumentRef` |  |  |
| `dry_run` | `bool` |  |  |
| `force` | `bool` |  |  |
| `archive` | `bool` |  |  |

Returns: `InboxDocResult`

### Method `InboxProcessor.verify_persisted`

Re-read manifest, children, document and markdown, returning every problem.

`verify_persisted(source_id: str, doc_id: str, markdown_path: Path, expected_decision: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |
| `doc_id` | `str` |  |  |
| `markdown_path` | `Path` |  |  |
| `expected_decision` | `str` |  |  |

Returns: `list[str]`

## Alias `InboxRunReport`

Re-exported from [`parrot.knowledge.wiki.inbox.models.InboxRunReport`](API-Reference-parrot.knowledge.wiki.inbox.models).

## Class `InboxRuntime`

Frozen service bindings for a single processing run.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `config` | `WikiProjectConfig` |  |  |
| `wiki_config` | `WikiConfig` |  |  |
| `charter` | `Charter` |  |  |
| `store` | `BaseWikiStore` |  |  |
| `sources` | `SourceCollectionManager` |  |  |
| `bookkeeper` | `WikiBookkeeper` |  |  |
| `acquirer` | `DocumentAcquirer` |  |  |
| `router` | `IngestTriageRouter` |  |  |
| `orchestrator` | `WikiIngestOrchestrator` |  |  |
| `light_adapter` | `SkipValidation[LLMCaller]` |  |  |
| `heavy_adapter` | `SkipValidation[LLMCaller]` |  |  |
| `search` | `WikiCombinedSearch` |  |  |
| `models` | `dict[str, str]` |  |  |

## Alias `IngestTriageRouter`

Re-exported from [`parrot.knowledge.wiki.triage.IngestTriageRouter`](API-Reference-parrot.knowledge.wiki.triage).

## Alias `LLMCaller`

Re-exported from [`parrot.knowledge.graphindex.protocols.LLMCaller`](API-Reference-parrot.knowledge.graphindex.protocols).

## Alias `LinkProposer`

Re-exported from [`parrot.knowledge.wiki.inbox.links.LinkProposer`](API-Reference-parrot.knowledge.wiki.inbox.links).

## Alias `SourceCollectionManager`

Re-exported from [`parrot.knowledge.wiki.sources.SourceCollectionManager`](API-Reference-parrot.knowledge.wiki.sources).

## Alias `WikiBookkeeper`

Re-exported from [`parrot.knowledge.wiki.bookkeeper.WikiBookkeeper`](API-Reference-parrot.knowledge.wiki.bookkeeper).

## Alias `WikiCombinedSearch`

Re-exported from [`parrot.knowledge.wiki.search.WikiCombinedSearch`](API-Reference-parrot.knowledge.wiki.search).

## Alias `WikiConfig`

Re-exported from [`parrot.knowledge.wiki.models.WikiConfig`](API-Reference-parrot.knowledge.wiki.models).

## Alias `WikiConfigError`

Re-exported from [`parrot.knowledge.wiki.project.WikiConfigError`](API-Reference-parrot.knowledge.wiki.project).

## Alias `WikiIngestOrchestrator`

Re-exported from [`parrot.knowledge.wiki.ingest.WikiIngestOrchestrator`](API-Reference-parrot.knowledge.wiki.ingest).

## Alias `WikiProjectConfig`

Re-exported from [`parrot.knowledge.wiki.project.WikiProjectConfig`](API-Reference-parrot.knowledge.wiki.project).

## Alias `archive_destination`

Re-exported from [`parrot.knowledge.wiki.inbox.archive.archive_destination`](API-Reference-parrot.knowledge.wiki.inbox.archive).

## Alias `archive_original`

Re-exported from [`parrot.knowledge.wiki.inbox.archive.archive_original`](API-Reference-parrot.knowledge.wiki.inbox.archive).

## Function `detect_fireflies_id`

Find a ``fireflies:<id>`` external identity in metadata or text.

`detect_fireflies_id(acquired: AcquiredDocument) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `acquired` | `AcquiredDocument` |  |  |

Returns: `str | None`

## Alias `repoint_source`

Re-exported from [`parrot.knowledge.wiki.inbox.archive.repoint_source`](API-Reference-parrot.knowledge.wiki.inbox.archive).

## Alias `resolve_sources`

Re-exported from [`parrot.knowledge.wiki.documents.resolve_sources`](API-Reference-parrot.knowledge.wiki.documents).

## Alias `slugify_doc_id`

Re-exported from [`parrot.knowledge.wiki.inbox.classify.slugify_doc_id`](API-Reference-parrot.knowledge.wiki.inbox.classify).

## Alias `validate_inbox_paths`

Re-exported from [`parrot.knowledge.wiki.project.validate_inbox_paths`](API-Reference-parrot.knowledge.wiki.project).

## Alias `wiki_write_lock`

Re-exported from [`parrot.knowledge.wiki.project.wiki_write_lock`](API-Reference-parrot.knowledge.wiki.project).

## Alias `write_doc_markdown`

Re-exported from [`parrot.knowledge.wiki.inbox.projection.write_doc_markdown`](API-Reference-parrot.knowledge.wiki.inbox.projection).

## Alias `write_inbox_index`

Re-exported from [`parrot.knowledge.wiki.inbox.projection.write_inbox_index`](API-Reference-parrot.knowledge.wiki.inbox.projection).
