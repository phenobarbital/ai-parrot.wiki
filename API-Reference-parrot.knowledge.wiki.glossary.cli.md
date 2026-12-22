# parrot.knowledge.wiki.glossary.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/glossary/cli.py)

``wikitoolkit glossary`` — curate glossary planes (FEAT-917).

## Alias `DB_NAME`

Re-exported from [`parrot.knowledge.wiki.glossary.locations.DB_NAME`](API-Reference-parrot.knowledge.wiki.glossary.locations).

## Alias `GlossaryBudget`

Re-exported from [`parrot.knowledge.wiki.glossary.models.GlossaryBudget`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `GlossaryService`

Re-exported from [`parrot.knowledge.wiki.glossary.service.GlossaryService`](API-Reference-parrot.knowledge.wiki.glossary.service).

## Alias `GlossaryTerm`

Re-exported from [`parrot.knowledge.wiki.glossary.models.GlossaryTerm`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `GlossaryView`

Re-exported from [`parrot.knowledge.wiki.glossary.view.GlossaryView`](API-Reference-parrot.knowledge.wiki.glossary.view).

## Alias `TermStatus`

Re-exported from [`parrot.knowledge.wiki.glossary.models.TermStatus`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Function `add`

Add or update a term.

`add(name: str, definition: str, aliases: tuple[str, ...], sense: str | None, body_file: str | None, language: str | None, case_sensitive: bool, dir_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `definition` | `str` |  |  |
| `aliases` | `tuple[str, ...]` |  |  |
| `sense` | `str \| None` |  |  |
| `body_file` | `str \| None` |  |  |
| `language` | `str \| None` |  |  |
| `case_sensitive` | `bool` |  |  |
| `dir_opt` | `str \| None` |  |  |

## Function `deprecate`

Deprecate a term, optionally pointing to its replacement.

`deprecate(ref: str, replaced_by: str | None, dir_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `str` |  |  |
| `replaced_by` | `str \| None` |  |  |
| `dir_opt` | `str \| None` |  |  |

## Function `edit`

Edit a term's definition, aliases, or long body.

`edit(ref: str, definition: str | None, add_aliases: tuple[str, ...], remove_aliases: tuple[str, ...], body_file: str | None, dir_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `str` |  |  |
| `definition` | `str \| None` |  |  |
| `add_aliases` | `tuple[str, ...]` |  |  |
| `remove_aliases` | `tuple[str, ...]` |  |  |
| `body_file` | `str \| None` |  |  |
| `dir_opt` | `str \| None` |  |  |

## Function `export_cmd`

Export every term of the plane as term files.

`export_cmd(target: str, dir_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  |  |
| `dir_opt` | `str \| None` |  |  |

## Alias `export_terms`

Re-exported from [`parrot.knowledge.wiki.glossary.markdown.export_terms`](API-Reference-parrot.knowledge.wiki.glossary.markdown).

## Alias `find_shared_root`

Re-exported from [`parrot.knowledge.wiki.project.find_shared_root`](API-Reference-parrot.knowledge.wiki.project).

## Function `gaps`

Jargon-looking tokens seen in questions that match no term.

`gaps() -> None`

## Function `gaps_dismiss`

Hide a gap token from future listings.

`gaps_dismiss(token: str, dir_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |
| `dir_opt` | `str \| None` |  |  |

## Function `gaps_list`

List open gap candidates by frequency.

`gaps_list(limit: int, as_json: bool, dir_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` |  |  |
| `as_json` | `bool` |  |  |
| `dir_opt` | `str \| None` |  |  |

## Function `gaps_promote`

Create a term from a gap token; the token becomes an alias.

`gaps_promote(token: str, name: str, definition: str, dir_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |
| `name` | `str` |  |  |
| `definition` | `str` |  |  |
| `dir_opt` | `str \| None` |  |  |

## Function `gaps_purge`

Delete open gap candidates past the retention window.

`gaps_purge(dir_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dir_opt` | `str \| None` |  |  |

## Function `glossary`

Manage the glossary of internal terms.

`glossary() -> None`

## Function `import_cmd`

Import term files (one file, or every *.md in a directory).

`import_cmd(path: str, dir_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `dir_opt` | `str \| None` |  |  |

## Alias `import_terms`

Re-exported from [`parrot.knowledge.wiki.glossary.markdown.import_terms`](API-Reference-parrot.knowledge.wiki.glossary.markdown).

## Alias `in_linked_worktree`

Re-exported from [`parrot.knowledge.wiki.glossary.service.in_linked_worktree`](API-Reference-parrot.knowledge.wiki.glossary.service).

## Function `list_terms`

List terms in the selected plane.

`list_terms(status: TermStatus | None, as_json: bool, dir_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `TermStatus \| None` |  |  |
| `as_json` | `bool` |  |  |
| `dir_opt` | `str \| None` |  |  |

## Alias `load_term_file`

Re-exported from [`parrot.knowledge.wiki.glossary.markdown.load_term_file`](API-Reference-parrot.knowledge.wiki.glossary.markdown).

## Function `rebuild_bank`

Recompile the selected plane's alias bank.

`rebuild_bank(dir_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dir_opt` | `str \| None` |  |  |

## Function `remove`

Remove a term from the selected plane.

`remove(ref: str, dir_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `str` |  |  |
| `dir_opt` | `str \| None` |  |  |

## Alias `remove_source_file`

Re-exported from [`parrot.knowledge.wiki.glossary.markdown.remove_source_file`](API-Reference-parrot.knowledge.wiki.glossary.markdown).

## Function `resolve`

Print the glossary block that would be injected for text.

`resolve(text: str, dir_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `dir_opt` | `str \| None` |  |  |

## Function `show`

Show a term's full definition and metadata.

`show(ref: str, dir_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `str` |  |  |
| `dir_opt` | `str \| None` |  |  |

## Alias `term_file_name`

Re-exported from [`parrot.knowledge.wiki.glossary.markdown.term_file_name`](API-Reference-parrot.knowledge.wiki.glossary.markdown).

## Alias `write_through`

Re-exported from [`parrot.knowledge.wiki.glossary.markdown.write_through`](API-Reference-parrot.knowledge.wiki.glossary.markdown).
