# parrot.knowledge.wiki.export

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/export.py)

OKF v0.1 bundle export for the LLM Wiki (export-only boundary).

The wiki's internal representation is the machine-first
:class:`WikiStore` SQLite plane; OKF markdown is generated **lazily and
only at export time** as an interchange projection, never read back on
the retrieval path.

Bundle layout (Google OKF v0.1 — markdown files with YAML frontmatter,
one concept per file, ``type`` as the only required field)::

    <output_dir>/
    ├── index.md                 # root catalog of exported pages
    ├── summaries/<id>.md
    ├── entities/<id>.md
    └── <category>s/<id>.md      # one directory per page category

Wiki categories map onto the ``ConceptType.WIKI_*`` vocabulary where a
member exists; other categories export their title-cased raw string —
OKF types are producer-defined, so this remains conformant.

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Attribute `CATEGORY_TO_OKF_TYPE`

Type: `dict[str, str]`

## Attribute `OKF_TYPE_TO_CATEGORY`

Type: `dict[str, str]`

## Class `WikiExportReport`

Result of an OKF bundle export.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `wiki_name` | `str` | `''` | Exported wiki. |
| `output_dir` | `str` | `''` | Bundle root directory. |
| `files_written` | `int` | `0` | Number of concept files written. |
| `index_generated` | `bool` | `False` | Whether the root ``index.md`` was written. |
| `categories` | `dict[str, int]` |  | Files written per category directory. |

## Function `category_dir`

Directory name for a category (naive English plural, lowercase).

`category_dir(category: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `category` | `str` |  |  |

Returns: `str`

## Function `export_okf_bundle`

Project a wiki store into an OKF v0.1 markdown bundle.

Works with any :class:`BaseWikiStore` backend via ``dump_pages`` /
``dump_edges`` (for the file backend this re-projects the live
bundle into ``output_dir``).

`export_okf_bundle(store: BaseWikiStore, output_dir: Path, wiki_name: str = '') -> WikiExportReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  | Source store (any backend). |
| `output_dir` | `Path` |  | Bundle root (created if missing). |
| `wiki_name` | `str` | `''` | Name used in the bundle index header. |

Returns: `WikiExportReport` — class:`WikiExportReport`.

## Alias `flatten_concept_id_for_filename`

Re-exported from [`parrot.knowledge.okf.utils.flatten_concept_id_for_filename`](API-Reference-parrot.knowledge.okf.utils).

## Function `generate_index`

Render the root ``index.md`` (title, relative path, summary).

`generate_index(wiki_name: str, entries: list[tuple[str, str, str]]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wiki_name` | `str` |  |  |
| `entries` | `list[tuple[str, str, str]]` |  |  |

Returns: `str`

## Attribute `logger`

## Function `okf_type`

Map a wiki category to an OKF ``type`` string.

`okf_type(category: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `category` | `str` |  |  |

Returns: `str`

## Function `page_frontmatter`

Render OKF frontmatter for one page (deterministic key order).

`page_frontmatter(page: dict[str, Any], relates_to: list[dict[str, str]], tags: Sequence[str] | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `dict[str, Any]` |  | Page row. |
| `relates_to` | `list[dict[str, str]]` |  | Outgoing relation entries. |
| `tags` | `Sequence[str] \| None` | `None` | Optional explicit tags (deduped, input order; empty stays empty). ``None`` keeps the category-derived default. |

Returns: `str`
