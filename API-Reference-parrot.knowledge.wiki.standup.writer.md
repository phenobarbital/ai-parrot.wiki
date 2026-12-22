# parrot.knowledge.wiki.standup.writer

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/standup/writer.py)

Locked local-plane persistence and atomic Markdown output.

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `BriefDocument`

Re-exported from [`parrot.knowledge.wiki.standup.models.BriefDocument`](API-Reference-parrot.knowledge.wiki.standup.models).

## Alias `WikiBookkeeper`

Re-exported from [`parrot.knowledge.wiki.bookkeeper.WikiBookkeeper`](API-Reference-parrot.knowledge.wiki.bookkeeper).

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Class `WriteResult`

Independent page/file receipts plus nonfatal write diagnostics.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `written_page` | `bool` | `False` |  |
| `written_file` | `str \| None` | `None` |  |
| `diagnostics` | `list[str]` |  |  |

## Alias `wiki_write_lock`

Re-exported from [`parrot.knowledge.wiki.project.wiki_write_lock`](API-Reference-parrot.knowledge.wiki.project).

## Function `write`

Persist requested outputs independently without writing foreign namespaces.

`write(doc: BriefDocument, rendered: str, *, store: BaseWikiStore, storage_dir: Path, out_dir: Path, write_page: bool, write_file: bool, vault_dir: Path | None) -> WriteResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc` | `BriefDocument` |  | Fully assembled brief and its stable identity. |
| `rendered` | `str` |  | Markdown body produced by the renderer. |
| `store` | `BaseWikiStore` |  | Local writable wiki store. |
| `storage_dir` | `Path` |  | Local store directory used by the write lock and bookkeeper. |
| `out_dir` | `Path` |  | Directory for the optional Markdown projection. |
| `write_page` | `bool` |  | Whether to persist the local wiki page. |
| `write_file` | `bool` |  | Whether to persist the Markdown file. |
| `vault_dir` | `Path \| None` |  | Configured Obsidian vault root, if any. |

Returns: `WriteResult` — Explicit receipts for the independently requested outputs.
