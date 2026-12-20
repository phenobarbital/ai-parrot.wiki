# parrot.knowledge.pageindex.partial

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/pageindex/partial.py)

Canonical PageIndex coordinates and partial retrieval contracts (FEAT-1028, M1).

## Attribute `BLOCK_KINDS`

## Attribute `CANONICAL_VERSION`

## Class `CanonicalUnit`

Exact extracted page or original unpaged section.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `unit_id` | `str` |  |  |
| `page` | `Optional[StrictInt]` | `None` |  |
| `section` | `Optional[list[str]]` | `None` |  |
| `text` | `str` |  |  |
| `spans` | `list[SourceSpan]` |  |  |
| `blocks` | `list[StructuralBlock]` |  |  |

## Alias `Citation`

Re-exported from [`parrot.knowledge.pageindex.citations.Citation`](API-Reference-parrot.knowledge.pageindex.citations).

## Alias `DocumentRevision`

Re-exported from [`parrot.knowledge.pageindex.segments.DocumentRevision`](API-Reference-parrot.knowledge.pageindex.segments).

## Attribute `ERROR_CODES`

## Class `Excerpt`

Verbatim source range and only the delivered reads/citations.

``text`` is exactly the canonical source slice ``[start:end]``; presentation
(``…`` joins, repeated headers) and framing never appear here. ``citation_urls``
is aligned with ``citations``: same length, same order, ``None`` when the
document root has no valid HTTP(S) source URL. ``Citation`` has no ``url``
field; the URL projection lives only in this parallel list.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `unit_id` | `str` |  |  |
| `start` | `StrictInt` |  |  |
| `end` | `StrictInt` |  |  |
| `page` | `Optional[StrictInt]` | `None` |  |
| `paragraph` | `Optional[StrictInt]` | `None` |  |
| `role` | `Literal['evidence', 'table_header']` |  |  |
| `reads` | `list[SegmentRead]` |  |  |
| `citations` | `list[Citation]` |  |  |
| `citation_urls` | `list[Optional[str]]` |  |  |

## Class `ExtractSelection`

Exactly one page/segment selector and an optional strict half-open slice.

``page`` and ``seq`` are mutually exclusive; ``paragraph`` requires ``page``;
``start``/``end`` are supplied together or not at all. Bounds against the
resolved unit length (``0 <= start <= end <= length``) are validated during
extraction, not here.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `Optional[StrictInt]` | `None` |  |
| `paragraph` | `Optional[StrictInt]` | `None` |  |
| `seq` | `Optional[StrictInt]` | `None` |  |
| `start` | `Optional[StrictInt]` | `None` |  |
| `end` | `Optional[StrictInt]` | `None` |  |

## Attribute `FRAGMENT_SIGNALS`

## Class `FragmentHit`

Finite ranking signal bound to a manifest window.

``score`` must be finite (NaN/inf are not evidence) and ``signals`` only
contains the known ranking signals ``lexical`` and ``semantic``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_id` | `str` |  |  |
| `manifest_id` | `str` |  |  |
| `window_id` | `str` |  |  |
| `score` | `float` |  |  |
| `signals` | `list[str]` |  |  |

## Class `FragmentWindow`

Nonempty canonical window with versioned content/range identity.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `window_id` | `str` |  |  |
| `unit_id` | `str` |  |  |
| `start` | `StrictInt` |  |  |
| `end` | `StrictInt` |  |  |

## Class `OffsetManifest`

Validated immutable coordinate and fragment-index artifact.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_version` | `Literal[1]` | `1` |  |
| `canonical_version` | `Literal['pageindex-text-v2']` | `'pageindex-text-v2'` |  |
| `doc_id` | `str` |  |  |
| `revision` | `str` |  |  |
| `manifest_id` | `str` |  |  |
| `units` | `list[CanonicalUnit]` |  |  |
| `windows` | `list[FragmentWindow]` |  |  |
| `matrix_id` | `Optional[str]` | `None` |  |
| `embedding_model` | `Optional[str]` | `None` |  |
| `embedding_dimension` | `Optional[StrictInt]` | `None` |  |

## Class `PartialOptions`

Positive rendered-character and fragment budgets, with API server ceilings.

Defaults are the spec §2 initial API values; the ceiling check against the
server ``read_max_chars`` happens at the API boundary, not in this model.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_chars` | `StrictInt` | `12000` |  |
| `max_passage_chars` | `StrictInt` | `4000` |  |
| `max_fragments` | `StrictInt` | `3` |  |

## Class `PartialResult`

Snapshot-bound extraction with observable presentation costs and progress.

``text`` joins the verbatim excerpts with ``…`` (presentation only, never a
source span); ``rendered_text`` adds citations and labels; ``framed`` is the
safe representation. Counters: ``source_chars`` counts delivered evidence
characters (with repetitions), ``rendered_chars`` measures presentation
(``len(rendered_text)``), ``payload_chars`` measures the compact JSON
serialization (``ensure_ascii=False``) excluding the counter field itself.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `doc_id` | `str` |  |  |
| `revision` | `str` |  |  |
| `manifest_id` | `str` |  |  |
| `generation` | `StrictInt` |  |  |
| `canonical_version` | `str` |  |  |
| `unit_length` | `Optional[StrictInt]` | `None` |  |
| `paragraph_count` | `Optional[StrictInt]` | `None` |  |
| `excerpts` | `list[Excerpt]` |  |  |
| `text` | `str` |  |  |
| `rendered_text` | `str` |  |  |
| `framed` | `str` |  |  |
| `truncated` | `bool` |  |  |
| `next_cursor` | `Optional[str]` | `None` |  |
| `source_chars` | `StrictInt` |  |  |
| `rendered_chars` | `StrictInt` |  |  |
| `payload_chars` | `StrictInt` |  |  |
| `diagnostics` | `list[str]` |  |  |

## Class `PartialSearchError`

Closed public error code and serializable, non-sensitive details.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  |  |
| `details` | `dict[str, Any]` |  |  |

## Alias `ReadLedger`

Re-exported from [`parrot.knowledge.pageindex.read_ledger.ReadLedger`](API-Reference-parrot.knowledge.pageindex.read_ledger).

## Alias `ReadResult`

Re-exported from [`parrot.knowledge.pageindex.segments.ReadResult`](API-Reference-parrot.knowledge.pageindex.segments).

## Alias `Segment`

Re-exported from [`parrot.knowledge.pageindex.segments.Segment`](API-Reference-parrot.knowledge.pageindex.segments).

## Alias `SegmentAddress`

Re-exported from [`parrot.knowledge.pageindex.segments.SegmentAddress`](API-Reference-parrot.knowledge.pageindex.segments).

## Alias `SegmentRead`

Re-exported from [`parrot.knowledge.pageindex.segments.SegmentRead`](API-Reference-parrot.knowledge.pageindex.segments).

## Class `SourceSpan`

Equal-length canonical/segment ranges in Python code points.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `seq` | `StrictInt` |  |  |
| `unit_start` | `StrictInt` |  |  |
| `unit_end` | `StrictInt` |  |  |
| `segment_start` | `StrictInt` |  |  |
| `segment_end` | `StrictInt` |  |  |

## Class `StructuralBlock`

Structural boundaries and page-local prose ordinal.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  |  |
| `start` | `StrictInt` |  |  |
| `end` | `StrictInt` |  |  |
| `paragraph` | `Optional[StrictInt]` | `None` |  |
| `header_ranges` | `list[tuple[StrictInt, StrictInt]]` |  |  |

## Attribute `WINDOW_MAX_CHARS`

## Attribute `WINDOW_OVERLAP_CHARS`

## Function `build_offset_manifest`

Validate complete provenance and build deterministic windows/manifest.

`build_offset_manifest(revision: DocumentRevision, units: list[CanonicalUnit]) -> OffsetManifest`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `revision` | `DocumentRevision` |  |  |
| `units` | `list[CanonicalUnit]` |  |  |

Returns: `OffsetManifest`

## Function `canonical_revision_id`

Hash versioned content and layout, excluding timestamps and scan flags.

`canonical_revision_id(segments: Sequence[Segment], units: Sequence[CanonicalUnit]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `segments` | `Sequence[Segment]` |  |  |
| `units` | `Sequence[CanonicalUnit]` |  |  |

Returns: `str`

## Function `extract_range`

Return an exact canonical slice or whole-unit continuation with strict provenance.

Validates snapshot/revision/manifest identity, selector bounds, and
rendered-character budget strictly. Explicit ``[start:end]`` slices, single
paragraphs, and single segments are atomic (returned verbatim or rejected
with ``budget_too_small``); whole-page selections continue across complete
structural blocks via bounded ``ps1:`` cursors.

`extract_range(manifest: OffsetManifest, revision: DocumentRevision, selection: ExtractSelection, *, tree_name: str, generation: int, options: PartialOptions, cursor: Optional[str] = None) -> PartialResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manifest` | `OffsetManifest` |  |  |
| `revision` | `DocumentRevision` |  |  |
| `selection` | `ExtractSelection` |  |  |
| `tree_name` | `str` |  |  |
| `generation` | `int` |  |  |
| `options` | `PartialOptions` |  |  |
| `cursor` | `Optional[str]` | `None` |  |

Returns: `PartialResult`

## Alias `frame_segments`

Re-exported from [`parrot.knowledge.pageindex.framing.frame_segments`](API-Reference-parrot.knowledge.pageindex.framing).

## Alias `frame_text`

Re-exported from [`parrot.knowledge.pageindex.framing.frame_text`](API-Reference-parrot.knowledge.pageindex.framing).

## Attribute `logger`

## Alias `segment_pages`

Re-exported from [`parrot.knowledge.pageindex.segments.segment_pages`](API-Reference-parrot.knowledge.pageindex.segments).

## Function `select_excerpts`

Expand eligible evidence without breaking rows, provenance or continuation progress.

Consumes verified ``FragmentHit`` candidates (never invokes search itself),
expands each hit to its topic only when every segment the topic touches is
in ``eligible_seqs``, falls back from topic to complete paragraphs and from
a giant paragraph to safe sentences (never splitting decimals), keeps
complete table rows with their real header rows as separate
``role="table_header"`` excerpts, merges overlapping/adjacent evidence of
one unit, and presents multiple mentions in document order joined by ``…``
(presentation only). Budgets count rendered characters per passage
(``max_passage_chars``), per response (``max_chars``) and per fragment
count (``max_fragments``); continuation uses deterministic ``ps1:`` cursors
bound to selection/configuration that always advance before a unit that
does not fit.

`select_excerpts(manifest: OffsetManifest, revision: DocumentRevision, hits: Sequence[FragmentHit], *, tree_name: str, generation: int, eligible_seqs: set[int], options: PartialOptions, cursor: Optional[str] = None) -> PartialResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manifest` | `OffsetManifest` |  |  |
| `revision` | `DocumentRevision` |  |  |
| `hits` | `Sequence[FragmentHit]` |  |  |
| `tree_name` | `str` |  |  |
| `generation` | `int` |  |  |
| `eligible_seqs` | `set[int]` |  |  |
| `options` | `PartialOptions` |  |  |
| `cursor` | `Optional[str]` | `None` |  |

Returns: `PartialResult`

## Alias `split_blocks_with_spans`

Re-exported from [`parrot.knowledge.pageindex.segments.split_blocks_with_spans`](API-Reference-parrot.knowledge.pageindex.segments).
