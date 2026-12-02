# parrot.knowledge.wiki.inbox.projection

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/wiki/inbox/projection.py)

Write-only deterministic OKF projection of inbox document pages.

## Alias `category_dir`

Re-exported from [`parrot.knowledge.wiki.export.category_dir`](API-Reference-parrot.knowledge.wiki.export).

## Function `doc_markdown_path`

Resolve the category directory and flattened concept filename.

`doc_markdown_path(markdown_dir: Path, page: dict[str, Any]) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `markdown_dir` | `Path` |  |  |
| `page` | `dict[str, Any]` |  |  |

Returns: `Path`

## Alias `flatten_concept_id_for_filename`

Re-exported from [`parrot.knowledge.okf.utils.flatten_concept_id_for_filename`](API-Reference-parrot.knowledge.okf.utils).

## Alias `generate_index`

Re-exported from [`parrot.knowledge.wiki.export.generate_index`](API-Reference-parrot.knowledge.wiki.export).

## Alias `page_frontmatter`

Re-exported from [`parrot.knowledge.wiki.export.page_frontmatter`](API-Reference-parrot.knowledge.wiki.export).

## Function `render_doc_markdown`

Render frontmatter, machine fields and body without modifying the input.

Mirrors the file-store page renderer: OKF frontmatter, machine fields appended
inside the same block, one newline, then the body.

`render_doc_markdown(page: dict[str, Any], relates_to: list[dict[str, str]], tags: list[str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `dict[str, Any]` |  | Page row (not mutated). |
| `relates_to` | `list[dict[str, str]]` |  | Outgoing relation entries. |
| `tags` | `list[str]` |  | Custom tags; the page category is always the first tag. |

Returns: `str` — The full markdown file content.

## Function `write_doc_markdown`

Atomically replace one markdown projection; synchronous by design.

Call via ``asyncio.to_thread`` from async code. Failures propagate.

`write_doc_markdown(markdown_dir: Path, page: dict[str, Any], relates_to: list[dict[str, str]], tags: list[str]) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `markdown_dir` | `Path` |  |  |
| `page` | `dict[str, Any]` |  |  |
| `relates_to` | `list[dict[str, str]]` |  |  |
| `tags` | `list[str]` |  |  |

Returns: `Path` — The destination path.

## Function `write_inbox_index`

Atomically regenerate index.md from the supplied inbox doc pages.

`write_inbox_index(markdown_dir: Path, store_pages: list[dict[str, Any]]) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `markdown_dir` | `Path` |  |  |
| `store_pages` | `list[dict[str, Any]]` |  |  |

Returns: `Path` — The index path.
