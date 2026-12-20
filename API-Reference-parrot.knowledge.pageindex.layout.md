# parrot.knowledge.pageindex.layout

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/pageindex/layout.py)

PDF layout analysis for PageIndex structure (FEAT-845): body/heading sizes, running lines, bookmarks.

## Attribute `BOLD_REPEAT_MIN_PAGES`

A bold row whose running_key text occurs on this many distinct pages is a label or table header.

Type: `int`

## Attribute `BOOKMARK_MAX_DROPPED_SHARE`

Out-of-order entries an outline may lose (share of its valid entries, rounded down) and still be used.

Type: `float`

## Class `BoldLine`

A standalone bold row (body size or a larger body-text size) and its page geometry.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `bbox` | `tuple[float, float, float, float]` |  |  |
| `size` | `Optional[int]` | `None` |  |

## Class `Bookmark`

A usable, level-normalized PDF bookmark.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `level` | `int` |  |  |
| `title` | `str` |  |  |
| `page` | `int` |  |  |

## Attribute `ENUMERATED_SEPARATOR`

An enumerated title row names its control and enhancement around this separator.

Type: `str`

## Class `EnumeratedLine`

A standalone enumerated caps title row (with its continuation rows) and its page geometry.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `bbox` | `tuple[float, float, float, float]` |  |  |

## Class `LayoutHeaders`

pymupdf4llm ``hdr_info`` object driven by a LayoutProfile (rules 1-6 of spec §2).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `profile` | `LayoutProfile` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `TOLERANCE` | `float` |  |

### Method `LayoutHeaders.get_header_id`

Return a heading prefix or an empty string for the supplied ``span``.

`get_header_id(span: dict, page: Any = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `span` | `dict` |  |  |
| `page` | `Any` | `None` |  |

Returns: `str`

## Class `LayoutProfile`

Deterministic layout signals extracted from a PDF.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `page_count` | `int` |  |  |
| `body_size` | `Optional[int]` | `None` |  |
| `heading_sizes` | `list[int]` |  |  |
| `running` | `list[RunningLine]` |  |  |
| `bold_lines` | `dict[int, list[BoldLine]]` |  |  |
| `bookmarks` | `list[Bookmark]` |  |  |
| `bookmark_rejection` | `Optional[str]` | `None` |  |
| `bookmarks_dropped` | `int` | `0` |  |
| `bold_sizes` | `list[int]` |  |  |
| `enumerated_lines` | `dict[int, list[EnumeratedLine]]` |  |  |

## Attribute `MAX_BOLD_LEVELS`

Bold-row heading levels: the body size plus at most one larger body-text size.

Type: `int`

## Attribute `MAX_CONTINUATION_ROWS`

Caps-only rows that may continue a wrapped enumerated title.

Type: `int`

## Attribute `MAX_SIZE_LEVELS`

Type: `int`

## Class `NoTextLayerError`

No page carries any text (scanned PDF); OCR is not supported.

## Class `PDFStructureError`

A PDF cannot be indexed (base class; tool callers see the message).

## Attribute `ROW_OVERLAP`

Lines of one block share a visual row when their vertical extents overlap by this share of the shorter one.

Type: `float`

## Attribute `RUNNING_BAND`

Type: `float`

## Attribute `RUNNING_MIN_SHARE`

Type: `float`

## Class `RunningLine`

A repeated header or footer line.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `band` | `Literal['top', 'bottom']` |  |  |
| `pages` | `int` |  |  |

## Attribute `StructureMode`

## Attribute `StructureSource`

## Class `UnreadablePDFError`

PyMuPDF could not open the file.

## Function `analyze_layout`

Analyze PDF span geometry, sizes, bold lines, running text, and bookmarks.

`analyze_layout(pdf_path: str) -> LayoutProfile`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pdf_path` | `str` |  |  |

Returns: `LayoutProfile`

## Attribute `logger`

## Alias `normalize_title`

Re-exported from [`parrot.knowledge.pageindex.segments.normalize_title`](API-Reference-parrot.knowledge.pageindex.segments).

## Alias `pymupdf`

Re-exported from [`parrot.knowledge.pageindex._pymupdf.pymupdf`](API-Reference-parrot.knowledge.pageindex._pymupdf).

## Function `running_key`

Casefold, collapse whitespace, replace digit runs with '#'.

`running_key(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `str`
