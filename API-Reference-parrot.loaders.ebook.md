# parrot.loaders.ebook

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/loaders/ebook.py)

Shared structural contract for ebook loaders and knowledge indexes.

## Alias `Document`

Re-exported from [`parrot.stores.models.Document`](API-Reference-parrot.stores.models).

## Class `EbookSection`

A source section whose identity and parent do not depend on headings.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `section_id` | `str` |  |  |
| `title` | `str` |  |  |
| `href` | `str` | `''` |  |
| `parent_id` | `str \| None` | `None` |  |
| `depth` | `int` | `1` |  |
| `toc_order` | `int` | `0` |  |
| `reading_order` | `int` | `0` |  |
| `content` | `str` | `''` |  |
| `source_uri` | `str` | `''` |  |
| `target_found` | `bool` | `False` |  |
| `origin` | `str` | `'toc'` |  |

## Function `ebook_markdown`

Render readable Markdown while keeping the exact hierarchy in records.

`ebook_markdown(sections: list[EbookSection]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sections` | `list[EbookSection]` |  |  |

Returns: `str`

## Function `ebook_sections`

Recover structural records from either section or full-book documents.

`ebook_sections(documents: list[Document]) -> list[EbookSection]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `documents` | `list[Document]` |  |  |

Returns: `list[EbookSection]`
