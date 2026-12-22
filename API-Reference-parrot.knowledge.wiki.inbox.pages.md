# parrot.knowledge.wiki.inbox.pages

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/inbox/pages.py)

Stable document pages and their asserted graph neighbourhood.

## Alias `AcquiredDocument`

Re-exported from [`parrot.knowledge.wiki.documents.AcquiredDocument`](API-Reference-parrot.knowledge.wiki.documents).

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Class `DocPageWriter`

Persist authored document/tag pages without owning PageIndex's source slice.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  |  |
| `sources` | `SourceCollectionManager` |  |  |
| `bookkeeper` | `WikiBookkeeper` |  |  |
| `wiki_dir` | `Path` |  |  |

### Method `DocPageWriter.write_doc_page`

Write the doc page and asserted child/link edges, returning doc_id.

`write_doc_page(doc_id: str, source_id: str, classification: ResolvedClassification, acquired: AcquiredDocument, triage: ManifestDocEntry, charter_version: str, links: list[VerifiedLink], archive_decision: bool) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_id` | `str` |  |  |
| `source_id` | `str` |  |  |
| `classification` | `ResolvedClassification` |  |  |
| `acquired` | `AcquiredDocument` |  |  |
| `triage` | `ManifestDocEntry` |  |  |
| `charter_version` | `str` |  |  |
| `links` | `list[VerifiedLink]` |  |  |
| `archive_decision` | `bool` |  |  |

Returns: `str`

### Method `DocPageWriter.ensure_tags`

Create missing tag nodes and idempotent asserted tagged edges.

`ensure_tags(doc_id: str, tags: list[str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_id` | `str` |  |  |
| `tags` | `list[str]` |  |  |

Returns: `list[str]`

### Method `DocPageWriter.emit_adr_candidate`

Create or reuse an inferred ADR; return None on disabled/nondecision/error.

`emit_adr_candidate(doc_id: str, classification: ResolvedClassification, acquired: AcquiredDocument, doc_rel_path: str, config: WikiProjectConfig) -> tuple[str | None, bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_id` | `str` |  |  |
| `classification` | `ResolvedClassification` |  |  |
| `acquired` | `AcquiredDocument` |  |  |
| `doc_rel_path` | `str` |  |  |
| `config` | `WikiProjectConfig` |  |  |

Returns: `tuple[str | None, bool]`

## Attribute `INBOX_ASSERTED_BY`

## Alias `ManifestDocEntry`

Re-exported from [`parrot.knowledge.wiki.review.ManifestDocEntry`](API-Reference-parrot.knowledge.wiki.review).

## Attribute `REL_PART_OF`

## Attribute `REL_TAGGED`

## Alias `ResolvedClassification`

Re-exported from [`parrot.knowledge.wiki.inbox.models.ResolvedClassification`](API-Reference-parrot.knowledge.wiki.inbox.models).

## Alias `SourceCollectionManager`

Re-exported from [`parrot.knowledge.wiki.sources.SourceCollectionManager`](API-Reference-parrot.knowledge.wiki.sources).

## Attribute `TAG_CATEGORY`

## Alias `TriageProvenance`

Re-exported from [`parrot.knowledge.wiki.documents.TriageProvenance`](API-Reference-parrot.knowledge.wiki.documents).

## Alias `VerifiedLink`

Re-exported from [`parrot.knowledge.wiki.inbox.models.VerifiedLink`](API-Reference-parrot.knowledge.wiki.inbox.models).

## Alias `WikiBookkeeper`

Re-exported from [`parrot.knowledge.wiki.bookkeeper.WikiBookkeeper`](API-Reference-parrot.knowledge.wiki.bookkeeper).

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Alias `WikiProjectConfig`

Re-exported from [`parrot.knowledge.wiki.project.WikiProjectConfig`](API-Reference-parrot.knowledge.wiki.project).

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Function `render_doc_body`

Render source metadata, title/summary, related links and child sections.

`render_doc_body(classification: ResolvedClassification, acquired: AcquiredDocument, provenance: TriageProvenance, links: list[VerifiedLink], child_ids: list[str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `classification` | `ResolvedClassification` |  |  |
| `acquired` | `AcquiredDocument` |  |  |
| `provenance` | `TriageProvenance` |  |  |
| `links` | `list[VerifiedLink]` |  |  |
| `child_ids` | `list[str]` |  |  |

Returns: `str`

## Alias `render_frontmatter`

Re-exported from [`parrot.knowledge.wiki.documents.render_frontmatter`](API-Reference-parrot.knowledge.wiki.documents).

## Function `tag_page_id`

Return a tag node id for an already normalized tag.

`tag_page_id(tag: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tag` | `str` |  |  |

Returns: `str`
