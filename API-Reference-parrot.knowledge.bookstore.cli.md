# parrot.knowledge.bookstore.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/bookstore/cli.py)

``bookstore`` CLI — manage the personal indexed library.

Subcommands: ``add`` / ``add-folder`` / ``list`` / ``show`` / ``search`` /
``toc`` / ``card`` / ``related`` / ``relate`` / ``communities`` /
``export-wiki`` / ``optimize`` / ``ask`` / ``doctor`` / ``remove`` / ``mcp`` /
``locations`` (FEAT-858 adds ``ask``/``doctor``; FEAT-533 adds
``related``/``relate``/``communities``/``export-wiki`` — see
``wiki/knowledge/bookstore-graph.md``). Heavy parrot imports are deferred into
command bodies (the ``wiki/cli.py`` discipline) so ``bookstore --help``
stays fast and the ``mcp`` path keeps stdout clean.

## Function `add`

Index FILE (pdf/md/txt/epub/mobi/docx) and catalog its ficha.

With ``--import``, FILE is an existing PageIndex tree (a ``.json`` path
or an uncatalogued tree name inside the library) adopted as a book or,
with ``--as notes``, as a notebook — nothing is re-ingested.

`add(file: str, global_scope: bool, title: Optional[str], authors: tuple[str, ...], topics: tuple[str, ...], force: bool, no_llm: bool, relate: bool, llm: Optional[str], import_tree: bool, as_kind: str, notes_for: Optional[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file` | `str` |  |  |
| `global_scope` | `bool` |  |  |
| `title` | `Optional[str]` |  |  |
| `authors` | `tuple[str, ...]` |  |  |
| `topics` | `tuple[str, ...]` |  |  |
| `force` | `bool` |  |  |
| `no_llm` | `bool` |  |  |
| `relate` | `bool` |  |  |
| `llm` | `Optional[str]` |  |  |
| `import_tree` | `bool` |  |  |
| `as_kind` | `str` |  |  |
| `notes_for` | `Optional[str]` |  |  |

## Function `add_folder`

Index every supported file (pdf/md/txt/epub/mobi/docx) in FOLDER.

Files are processed sequentially; a failing file is reported and the
loop continues with the next one.

`add_folder(folder: str, recursive: bool, global_scope: bool, force: bool, no_llm: bool, relate: bool, llm: Optional[str], dry_run: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `folder` | `str` |  |  |
| `recursive` | `bool` |  |  |
| `global_scope` | `bool` |  |  |
| `force` | `bool` |  |  |
| `no_llm` | `bool` |  |  |
| `relate` | `bool` |  |  |
| `llm` | `Optional[str]` |  |  |
| `dry_run` | `bool` |  |  |

## Function `ask_cmd`

Research one book with cited evidence.

`ask_cmd(book_id: str, query: str, llm: Optional[str], budget_chars: Optional[int], max_reads: Optional[int], timeout_s: Optional[float], as_json: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |
| `query` | `str` |  |  |
| `llm` | `Optional[str]` |  |  |
| `budget_chars` | `Optional[int]` |  |  |
| `max_reads` | `Optional[int]` |  |  |
| `timeout_s` | `Optional[float]` |  |  |
| `as_json` | `bool` |  |  |

## Function `bookstore`

Personal indexed library (biblioteca) over PageIndex trees.

`bookstore() -> None`

## Function `card_cmd`

Refresh a book's ficha (e.g. after configuring an LLM).

`card_cmd(book_id: str, refresh: bool, llm: Optional[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |
| `refresh` | `bool` |  |  |
| `llm` | `Optional[str]` |  |  |

## Function `communities_cmd`

List every detected community (run `bookstore relate` first).

`communities_cmd(as_json: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `as_json` | `bool` |  |  |

## Function `doctor_cmd`

Report recovery and drift, optionally repair cards and build missing judgements.

`doctor_cmd(global_scope: bool, repair: bool, relate: bool, no_llm: bool, llm: Optional[str], as_json: bool, check_notes: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `global_scope` | `bool` |  |  |
| `repair` | `bool` |  |  |
| `relate` | `bool` |  |  |
| `no_llm` | `bool` |  |  |
| `llm` | `Optional[str]` |  |  |
| `as_json` | `bool` |  |  |
| `check_notes` | `bool` |  |  |

## Function `export_wiki`

Project the book graph into a wikitoolkit plane (CLI-only).

`export_wiki(out_dir: Optional[str], global_scope: bool, no_register: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `out_dir` | `Optional[str]` |  |  |
| `global_scope` | `bool` |  |  |
| `no_register` | `bool` |  |  |

## Function `list_cmd`

List every book in the library (or, with ``--notes``, every notebook).

`list_cmd(as_json: bool, by_community: bool, show_notes: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `as_json` | `bool` |  |  |
| `by_community` | `bool` |  |  |
| `show_notes` | `bool` |  |  |

## Function `locations_cmd`

Show the resolved library locations and their state.

`locations_cmd() -> None`

## Function `main`

Console-script entry point for ``bookstore``.

`main() -> None`

## Function `mcp`

Start the bookstore as a local MCP stdio server.

Exposes the ten read-only bookstore_* tools (catalog search, ToC,
in-book hybrid search, section read, cross-book search, related
books, communities) over JSON-RPC on stdin/stdout for Claude Code
and other MCP clients.

`mcp() -> None`

## Function `notebook`

Notebooks: per-book notes and the library's sector index.

`notebook() -> None`

## Function `notebook_draft`

Propose notebook structure (drafts never overwrite your own notes).

`notebook_draft(library: bool, book_id: Optional[str], global_scope: bool, no_llm: bool, as_json: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `library` | `bool` |  |  |
| `book_id` | `Optional[str]` |  |  |
| `global_scope` | `bool` |  |  |
| `no_llm` | `bool` |  |  |
| `as_json` | `bool` |  |  |

## Function `optimize_cmd`

Optimize a book's PageIndex tree; dry-run unless ``--apply`` is passed.

`optimize_cmd(book_id: str, global_scope: bool, apply: bool, no_llm: bool, llm: Optional[str], as_json: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |
| `global_scope` | `bool` |  |  |
| `apply` | `bool` |  |  |
| `no_llm` | `bool` |  |  |
| `llm` | `Optional[str]` |  |  |
| `as_json` | `bool` |  |  |

## Function `relate`

Compute deterministic + LLM relations for BOOK_IDS (or --all).

``--from-notes`` first turns notebook relation sheets into ``manual``
edges; it can run alone or before the normal stages.

`relate(book_ids: tuple[str, ...], relate_all: bool, no_llm: bool, communities_only: bool, force: bool, resolution: float, llm: Optional[str], from_notes: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_ids` | `tuple[str, ...]` |  |  |
| `relate_all` | `bool` |  |  |
| `no_llm` | `bool` |  |  |
| `communities_only` | `bool` |  |  |
| `force` | `bool` |  |  |
| `resolution` | `float` |  |  |
| `llm` | `Optional[str]` |  |  |
| `from_notes` | `bool` |  |  |

## Function `related`

List books related to BOOK_ID (deterministic/LLM/community edges).

`related(book_id: str, rel: Optional[str], depth: int, as_json: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |
| `rel` | `Optional[str]` |  |  |
| `depth` | `int` |  |  |
| `as_json` | `bool` |  |  |

## Function `remove`

Remove a book (catalog card + indexed tree; ``--with-notes`` also its notebook).

`remove(book_id: str, yes: bool, with_notes: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |
| `yes` | `bool` |  |  |
| `with_notes` | `bool` |  |  |

## Alias `resolve_locations`

Re-exported from [`parrot.knowledge.bookstore.config.resolve_locations`](API-Reference-parrot.knowledge.bookstore.config).

## Function `search`

Search the library — catalog cards, one book, or cross-book.

`search(query: str, book_id: Optional[str], catalog_only: bool, llm: Optional[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `book_id` | `Optional[str]` |  |  |
| `catalog_only` | `bool` |  |  |
| `llm` | `Optional[str]` |  |  |

## Function `show`

Show the full catalog card (ficha) of one book.

`show(book_id: str, as_json: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |
| `as_json` | `bool` |  |  |

## Function `toc`

Print a book's table of contents with node ids.

`toc(book_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |

## Function `update_cmd`

Edit a book's ficha fields without re-indexing (marks the card as manual).

``--clear-authors`` / ``--clear-topics`` remove the whole list.

`update_cmd(book_id: str, title: Optional[str], authors: tuple[str, ...], topics: tuple[str, ...], summary: Optional[str], clear_authors: bool, clear_topics: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `book_id` | `str` |  |  |
| `title` | `Optional[str]` |  |  |
| `authors` | `tuple[str, ...]` |  |  |
| `topics` | `tuple[str, ...]` |  |  |
| `summary` | `Optional[str]` |  |  |
| `clear_authors` | `bool` |  |  |
| `clear_topics` | `bool` |  |  |
