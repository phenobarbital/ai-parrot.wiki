# parrot.knowledge.wiki.glossary.markdown

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/glossary/markdown.py)

Markdown term files: one sense per file, YAML frontmatter (FEAT-917).

## Attribute `ALLOWED_KEYS`

## Attribute `FRONTMATTER_DELIMITER`

## Alias `GlossaryService`

Re-exported from [`parrot.knowledge.wiki.glossary.service.GlossaryService`](API-Reference-parrot.knowledge.wiki.glossary.service).

## Alias `GlossaryTerm`

Re-exported from [`parrot.knowledge.wiki.glossary.models.GlossaryTerm`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `TERM_ID_PREFIX`

Re-exported from [`parrot.knowledge.wiki.glossary.models.TERM_ID_PREFIX`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Function `export_terms`

Write every term of the plane to ``target_dir``.

`export_terms(service: GlossaryService, target_dir: Path) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `GlossaryService` |  | Glossary plane to export. |
| `target_dir` | `Path` |  | Directory receiving one Markdown file per term. |

Returns: `int` — The number of files written.

## Function `import_terms`

Import one file or every ``*.md`` under a directory as one batch (one bank rebuild).

`import_terms(service: GlossaryService, source: Path, *, asserted_by: str | None = None) -> tuple[int, list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `GlossaryService` |  | Writable glossary plane. |
| `source` | `Path` |  | One term file or a directory of term files. |
| `asserted_by` | `str \| None` | `None` | Optional authorship identifier passed to the service. |

Returns: `tuple[int, list[str]]` — A pair of imported-file count and per-file errors. Invalid files are skipped.

## Function `load_term_file`

Bring the tracked file(s) of ``term_id`` into the plane before it is changed and written back.

The plane may be unbuilt (fresh clone) or older than the file; updating from it alone would
overwrite the tracked content. Only this term is loaded and nothing is removed.

`load_term_file(service: GlossaryService, term_id: str, source_dir: Path) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `GlossaryService` |  | Writable glossary plane. |
| `term_id` | `str` |  | Term about to be updated. |
| `source_dir` | `Path` |  | Tracked glossary source directory. |

Returns: `str | None` — The name of the file the term was loaded from, which a write-back must reuse (the last one when several files define it), or ``None`` when no file defines it.

Raises:

- `ValueError` — When the term's own ``<slug>.md`` cannot be read: it must not be overwritten.

## Attribute `logger`

## Function `parse_term_file`

Parse one term file.

`parse_term_file(path: Path) -> GlossaryTerm`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  | Markdown term file to parse. |

Returns: `GlossaryTerm` — The validated glossary term.

Raises:

- `ValueError` — Naming the file and the offending key or missing part.

## Function `remove_source_file`

Delete every tracked file under ``source_dir`` that defines ``term_id``.

A term synced from a hand-named file (``foo.md``) lives there, not in ``<slug>.md``, and any file
left that still defines it would bring the term back on the next build. An unreadable
``<slug>.md`` goes too; a ``<slug>.md`` that defines another term stays.

`remove_source_file(term_id: str, source_dir: Path) -> list[Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `term_id` | `str` |  | Stable ``term:`` identifier. |
| `source_dir` | `Path` |  | Tracked glossary source directory. |

Returns: `list[Path]` — The removed paths, in name order; empty when no file defined the term.

Raises:

- `ValueError` — If ``term_id`` does not use the glossary term prefix.

## Function `render_term_file`

Render ``term`` as a term file, omitting default-valued keys.

`render_term_file(term: GlossaryTerm) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `term` | `GlossaryTerm` |  |  |

Returns: `str`

## Function `sync_from_source`

Mirror ``source_dir`` into the plane as one batch: one plane lock, one bank rebuild.

A missing ``source_dir`` is an empty source, and duplicate term ids are reported (see
:func:`_sync_from_source`).

`sync_from_source(service: GlossaryService, source_dir: Path) -> tuple[int, int, list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `GlossaryService` |  | Writable glossary plane. |
| `source_dir` | `Path` |  | Tracked directory containing term Markdown files. |

Returns: `tuple[int, int, list[str]]` — Counts of upserted and removed terms followed by per-file errors.

## Function `term_file_name`

Return ``<slug>[.<sense>].md`` for ``term``.

`term_file_name(term: GlossaryTerm) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `term` | `GlossaryTerm` |  |  |

Returns: `str`

## Alias `term_id_for`

Re-exported from [`parrot.knowledge.wiki.glossary.models.term_id_for`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `validation_message`

Re-exported from [`parrot.knowledge.wiki.glossary.models.validation_message`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Function `write_through`

Write or overwrite the term's file under ``source_dir``.

`write_through(term: GlossaryTerm, source_dir: Path, file_name: str | None = None) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `term` | `GlossaryTerm` |  | Term to render. |
| `source_dir` | `Path` |  | Tracked glossary source directory. |
| `file_name` | `str \| None` | `None` | The tracked file that already holds the term, such as a hand-named ``foo.md`` (see :func:`load_term_file`). Defaults to :func:`term_file_name`. |

Returns: `Path` — The written file path.

Raises:

- `ValueError` — If ``file_name`` is not a plain ``.md`` file name.
