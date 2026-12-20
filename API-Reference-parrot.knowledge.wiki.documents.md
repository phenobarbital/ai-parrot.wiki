# parrot.knowledge.wiki.documents

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/documents.py)

Document acquisition foundations for `wikitoolkit ingest` (FEAT-451).

This module widens ``wikitoolkit ingest`` from "a directory of plain-text
files" into "a directory, a single document, or a remote URL", acquiring
content through the loader layer (``parrot_loaders``) rather than a naive
``read_text()``. It carries no dependency on the optional
``ai-parrot-loaders`` satellite at import time — that dependency is only
reached lazily, from :class:`DocumentAcquirer` (added in a later task).

This module currently implements Module 1 of the FEAT-451 spec: the shared
Pydantic models plus :func:`resolve_sources`, which turns a CLI ``SOURCE``
argument into a list of :class:`DocumentRef`.

## Class `AcquiredDocument`

Text + metadata produced by the acquisition layer.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `DocumentRef` |  | The :class:`DocumentRef` this document was acquired from. |
| `text` | `str` |  | Extracted markdown/plain text. Any leading YAML frontmatter has already been STRIPPED — whatever it carried is already folded into ``metadata``. |
| `metadata` | `DocumentMetadata` |  | Normalized :class:`DocumentMetadata` for this document. |
| `ebook_sections` | `list[dict[str, Any]]` |  |  |

## Class `DocumentAcquirer`

Extracts markdown text + metadata from a :class:`DocumentRef`.

Plain-text extensions (:data:`PLAIN_TEXT_EXTENSIONS`) are read directly
off disk with no optional dependency. Everything else is dispatched
through ``parrot_loaders.factory.get_loader_class``, imported lazily
(inside :meth:`acquire`, never at module scope) so core ``ai-parrot``
never hard-depends on the optional ``ai-parrot-loaders`` satellite.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fetch_timeout` | `float` | `30.0` | Timeout, in seconds, for a URL fetch. |
| `max_bytes` | `int` | `100 * 1024 * 1024` | Maximum number of bytes to download for a URL source. |
| `cache_dir` | `Path \| None` | `None` | Optional directory for temporary URL downloads. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `fetch_timeout` |  | Timeout, in seconds, for a URL fetch. |
| `max_bytes` |  | Maximum number of bytes to download for a URL source. |
| `cache_dir` |  | Optional directory for temporary URL downloads. |

### Method `DocumentAcquirer.acquire`

Extract text and metadata for a single resolved document.

`acquire(ref: DocumentRef) -> AcquiredDocument`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `DocumentRef` |  | The document to acquire. |

Returns: `AcquiredDocument` — The extracted :class:`AcquiredDocument`.

Raises:

- `DocumentAcquisitionError` — When the document cannot be decoded
or fetched. Callers SKIP the document rather than triage
undecodable content.

## Class `DocumentAcquisitionError`

Raised when a document cannot be decoded or fetched.

Callers SKIP the document (warn + record) rather than triaging
undecodable content — never let mojibake reach the LLM.

## Class `DocumentMetadata`

Normalized, loader-agnostic metadata about a source document.

Every field is optional: a plain ``.txt`` yields almost none, a PDF
yields most. Unknown loader-specific keys land in ``extra`` and are
rendered under an ``extra:`` frontmatter block, never lost.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str \| None` | `None` | Document title, when known. |
| `author` | `str \| None` | `None` | Document author, when known. |
| `created_at` | `str \| None` | `None` | ISO-8601 creation timestamp, when parseable. |
| `modified_at` | `str \| None` | `None` | ISO-8601 modification timestamp, when parseable. |
| `page_count` | `int \| None` | `None` | Number of pages, when applicable (e.g. PDF). |
| `word_count` | `int \| None` | `None` | Word count, when computable. |
| `language` | `str \| None` | `None` | Detected or declared document language. |
| `content_type` | `str \| None` | `None` | MIME type, e.g. ``"application/pdf"``. |
| `source_url` | `str \| None` | `None` | Originating URL, set only for URL sources. |
| `loader` | `str \| None` | `None` | Name of the loader used to extract this document, e.g. ``"MarkdownLoader"``. |
| `extra` | `dict[str, Any]` |  | Any additional loader-specific metadata that does not map onto the fields above. |

## Class `DocumentRef`

One resolved ingestion source: a local file or a remote URL.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `str` |  | Absolute filesystem path, or an http(s) URL. |
| `is_url` | `bool` | `False` | True when ``uri`` is a remote URL. |
| `suffix` | `str` | `''` | Lowercased extension including the dot, or "" when unknown. |

## Class `TriageProvenance`

FEAT-402 decision trail, rendered into the page frontmatter.

Built from the ``ManifestDocEntry`` (review.py:135) already handed to
``WikiIngestOrchestrator.ingest()`` as ``triage=``, plus the
``charter_version`` argument that call already receives. Introduces no
new plumbing — it only surfaces what ``ingest()`` already holds.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `composite_score` | `float \| None` | `None` | Triage router's composite score for this source. |
| `decision` | `str \| None` | `None` | One of ``"admit"``, ``"archive"``, ``"discard"``. |
| `decision_source` | `str \| None` | `None` | One of ``"heuristic"``, ``"model"``, ``"human"``, ``"auto"``. |
| `charter_version` | `str \| None` | `None` | Version of the ingestion charter used for this run. |

## Attribute `logger`

## Function `render_frontmatter`

Render deterministic YAML frontmatter for a wiki page body.

Fixed key order, sorted collections, ``None`` fields omitted, and a
trailing ``---\n`` — same determinism contract as
``parrot.knowledge.okf.frontmatter.project_frontmatter``: same input
always produces byte-identical output. Returns ``""`` when every field
is ``None`` (never emits an empty ``---\n---\n`` block).

Descriptive document fields come first; ``provenance`` (when given and
non-empty) is rendered under a single nested ``triage:`` key so the
descriptive and audit halves can never collide on a key name.

`render_frontmatter(metadata: DocumentMetadata, provenance: TriageProvenance | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metadata` | `DocumentMetadata` |  | Descriptive document metadata to render. |
| `provenance` | `TriageProvenance \| None` | `None` | Optional FEAT-402 triage decision trail to render under a nested ``triage:`` key. |

Returns: `str` — A YAML frontmatter block (``---\n...\n---\n\n``), or ``""`` when ``metadata`` and ``provenance`` are both fully empty.

## Function `resolve_sources`

Resolve a CLI ``SOURCE`` argument into concrete document refs.

Accepts a directory (recursive walk — same rules as the existing
``_discover_documents``: dotfiles and dot-directories skipped), a
single file path, or an http(s) URL.

`resolve_sources(source: str, *, recursive: bool = True) -> list[DocumentRef]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  | A directory path, a file path, or an ``http(s)://`` URL. |
| `recursive` | `bool` | `True` | When ``source`` is a directory, whether to walk it recursively (``rglob``) or only its immediate children (``glob``). Ignored for files and URLs. |

Returns: `list[DocumentRef]` — A list of :class:`DocumentRef`. For a directory this is sorted by path, matching the legacy ``_discover_documents`` ordering. For a file or URL this is a single-element list.

Raises:

- `click.ClickException` — When ``source`` is neither an existing
local path nor an http(s) URL.

## Function `split_frontmatter`

Split leading YAML frontmatter off a text document.

Returns ``(parsed_mapping, body_without_frontmatter)``, or ``({},
text)`` unchanged when there is no leading ``---`` block, when the
block never terminates, or when it does not parse as a YAML mapping —
malformed frontmatter is never a hard error, it is simply left inline.

`split_frontmatter(text: str) -> tuple[dict[str, Any], str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Raw document text, possibly carrying leading YAML frontmatter. |

Returns: `tuple[dict[str, Any], str]` — A ``(mapping, body)`` tuple. ``mapping`` is ``{}`` and ``body`` is ``text`` unchanged whenever the leading block cannot be parsed as a YAML mapping.
