# parrot.knowledge.pageindex.segments

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/pageindex/segments.py)

Segments: the addressable substrate of imported PageIndex documents (FEAT-840).

## Class `DocumentRevision`

Immutable, content-hashed list of segments of one imported document.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_id` | `str` |  |  |
| `revision` | `str` |  |  |
| `source` | `SourceInfo` |  |  |
| `segmenter` | `str` | `'v1'` |  |
| `scored_by` | `Optional[str]` | `None` |  |
| `created_at` | `str` |  |  |
| `segments` | `list[Segment]` |  |  |

## Class `InjectionMark`

Why a segment was flagged as a possible prompt injection.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `engine` | `str` |  |  |
| `score` | `Optional[float]` | `None` |  |
| `threats` | `list[str]` |  |  |

## Attribute `Range`

## Class `ReadResult`

Result of a read tool, pinned to one generation and one revision.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `doc_id` | `str` |  |  |
| `revision` | `str` |  |  |
| `generation` | `Optional[int]` | `None` |  |
| `segments` | `list[SegmentRead]` |  |  |
| `truncated` | `bool` | `False` |  |
| `next_cursor` | `Optional[str]` | `None` |  |
| `framed` | `str` |  |  |

## Class `RevisionMismatchError`

A cursor or address names a different revision than the document being read.

## Class `RevisionUnavailableError`

The named revision file no longer exists (swept after the grace period).

## Class `Segment`

One block of an imported document; ``text`` is verbatim and every offset indexes it.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `seq` | `int` |  |  |
| `kind` | `SegmentKind` |  |  |
| `page` | `Optional[int]` | `None` |  |
| `ordinal` | `int` |  |  |
| `section` | `Optional[list[str]]` | `None` |  |
| `level` | `Optional[int]` | `None` |  |
| `text` | `str` |  |  |
| `tokens` | `int` |  |  |
| `sha16` | `str` |  |  |
| `flags` | `list[str]` |  |  |
| `injection` | `Optional[InjectionMark]` | `None` |  |

## Class `SegmentAddress`

Stable address of one segment inside a document revision.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_id` | `str` |  |  |
| `revision` | `str` |  |  |
| `seq` | `int` |  |  |
| `page` | `Optional[int]` | `None` |  |
| `ordinal` | `int` |  |  |
| `section` | `Optional[list[str]]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `label` | `str` | Human label: ``p. 12 ¶3`` (paged) or ``Setup > Install ¶2`` (unpaged). |
| `key` | `str` | Unique key ``<doc_id>@<revision>#<seq>``. |

## Attribute `SegmentKind`

## Class `SegmentRead`

A (possibly partial) read of one segment; ``start``/``end`` are half-open offsets in its text.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `address` | `SegmentAddress` |  |  |
| `seq` | `int` |  |  |
| `kind` | `SegmentKind` |  |  |
| `text` | `str` |  |  |
| `start` | `int` |  |  |
| `end` | `int` |  |  |
| `truncated` | `bool` | `False` |  |
| `flags` | `list[str]` |  |  |

## Class `SourceInfo`

Where a document revision came from.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `kind` | `Literal['pdf', 'markdown', 'ebook', 'legacy']` |  |  |
| `path` | `Optional[str]` | `None` |  |
| `sha256` | `Optional[str]` | `None` |  |
| `pages` | `Optional[int]` | `None` |  |

## Function `attach_pdf_document`

Set ``doc_id``, ``revision``, ``span`` and ``owned`` on every node of ``structure`` (PDF source).

Span start is the first segment of ``start_index`` or the heading segment on that page matching the node
title; span end is ``min(first segment after end_index, next sibling's start)`` widened to the children's
ends. Top-level siblings additionally absorb the gap before the next one, the first starts at 0 and the last
ends at ``len(segments)``, so the owned ranges partition the revision. A node whose pages hold no segment
owns nothing. A node carrying ``anchor = {"page": p, "ordinal": o}`` starts at the segment with that page and
ordinal when one exists (before the title match); ``anchor`` is removed from every node visited, attached or not.

`attach_pdf_document(structure: list[dict], revision: DocumentRevision) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `structure` | `list[dict]` |  |  |
| `revision` | `DocumentRevision` |  |  |

## Function `attach_section_document`

Same fields for an unpaged source; ``by_node`` maps ``id(node)`` to its own ``[start, end)``.

`attach_section_document(structure: list[dict], revision: DocumentRevision, by_node: dict[int, tuple[int, int]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `structure` | `list[dict]` |  |  |
| `revision` | `DocumentRevision` |  |  |
| `by_node` | `dict[int, tuple[int, int]]` |  |  |

## Function `derive_doc_id`

Slug of ``name``; suffixed with 6 hex only when ``taken[slug]`` holds a different source hash.

`derive_doc_id(name: str, *, taken: Mapping[str, Optional[str]], source_sha256: Optional[str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `taken` | `Mapping[str, Optional[str]]` |  |  |
| `source_sha256` | `Optional[str]` |  |  |

Returns: `str`

## Function `format_cursor`

Inverse of :func:`parse_cursor`.

`format_cursor(doc_id: str, revision: str, seq: int, offset: int) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_id` | `str` |  |  |
| `revision` | `str` |  |  |
| `seq` | `int` |  |  |
| `offset` | `int` |  |  |

Returns: `str`

## Function `normalize_title`

Casefold, collapse whitespace, strip leading numbering and trailing punctuation.

`normalize_title(title: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  |  |

Returns: `str`

## Function `parse_cursor`

``(doc_id, revision, seq, offset)``; ValueError on a malformed cursor.

`parse_cursor(cursor: str) -> tuple[str, str, int, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cursor` | `str` |  |  |

Returns: `tuple[str, str, int, int]`

## Function `parse_page_spec`

``"5-7,12"`` → ``[5, 6, 7, 12]`` (sorted, unique); ValueError on empty/malformed/out of range.

`parse_page_spec(spec: str, *, max_page: int) -> list[int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `str` |  |  |
| `max_page` | `int` |  |  |

Returns: `list[int]`

## Function `render_body`

Owned segments in document order with one gap marker per interrupting child.

`render_body(revision: DocumentRevision, node: dict, children: Sequence[dict]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `revision` | `DocumentRevision` |  |  |
| `node` | `dict` |  |  |
| `children` | `Sequence[dict]` |  |  |

Returns: `str`

## Function `revision_id`

sha256 over the segment texts joined by U+001E, first 16 hex chars.

`revision_id(segments: Sequence[Segment]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `segments` | `Sequence[Segment]` |  |  |

Returns: `str`

## Function `segment_pages`

Segments of a paged source in page order; ``seq`` is global, ``ordinal`` restarts per page.

`segment_pages(pages: list[tuple[int, str]]) -> list[Segment]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pages` | `list[tuple[int, str]]` |  |  |

Returns: `list[Segment]`

## Function `segment_text`

Segments of one section of an unpaged source; ``ordinal`` restarts per section.

`segment_text(text: str, section: list[str], *, seq_start: int = 0) -> list[Segment]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `section` | `list[str]` |  |  |
| `seq_start` | `int` | `0` |  |

Returns: `list[Segment]`

## Function `split_blocks`

Split markdown into ``(kind, text, heading_level)`` blocks following spec §7 v1 rules.

This is a projection of :func:`split_blocks_with_spans` onto the unchanged
v1 block contract; both share the same offset-tracking traversal.

`split_blocks(markdown: str) -> list[tuple[SegmentKind, str, Optional[int]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `markdown` | `str` |  |  |

Returns: `list[tuple[SegmentKind, str, Optional[int]]]`

## Function `split_blocks_with_spans`

Split markdown into blocks and exact original/block coordinate pieces.

Returns one ``(kind, text, heading_level, pieces)`` tuple per block, where
``text`` and ``heading_level`` are exactly the legacy v1 values and each
piece is ``(original_start, original_end, block_start, block_end)`` with
``markdown[original_start:original_end] == text[block_start:block_end]``.
Pieces come from one offset-tracking traversal of the original text —
never from ``str.find`` — so repeated text and Unicode keep verifiable
provenance. A CRLF normalization (each ``\r`` dropped by the legacy
output) is represented by ending the line's piece before the ``\r``; the
pieces of a block always cover its whole text contiguously.

`split_blocks_with_spans(markdown: str) -> list[tuple[SegmentKind, str, Optional[int], list[tuple[int, int, int, int]]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `markdown` | `str` |  |  |

Returns: `list[tuple[SegmentKind, str, Optional[int], list[tuple[int, int, int, int]]]]`

## Function `validate_ownership`

Problems with the owned ranges of ``nodes``; empty when they partition ``[0, n)`` exactly once.

`validate_ownership(nodes: Sequence[dict], revision: DocumentRevision) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `Sequence[dict]` |  |  |
| `revision` | `DocumentRevision` |  |  |

Returns: `list[str]`
