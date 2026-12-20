# parrot.knowledge.wiki.entity_cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/entity_cli.py)

Typed entity authoring, listing and deterministic local back-fill.

This module deliberately does NOT import ``parrot.knowledge.wiki.cli``: the
``entity`` group is registered lazily from ``cli.py``, so it resolves the
project, store and federation through the underlying primitives directly.

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `DOC_SUFFIXES`

Re-exported from [`parrot.knowledge.wiki.file_suffixes.DOC_SUFFIXES`](API-Reference-parrot.knowledge.wiki.file_suffixes).

## Alias `EntityValidationError`

Re-exported from [`parrot.knowledge.wiki.entities.EntityValidationError`](API-Reference-parrot.knowledge.wiki.entities).

## Alias `FederatedWikiStore`

Re-exported from [`parrot.knowledge.wiki.federation.FederatedWikiStore`](API-Reference-parrot.knowledge.wiki.federation).

## Attribute `REINDEX_BATCH_SIZE`

## Alias `WikiConfigError`

Re-exported from [`parrot.knowledge.wiki.project.WikiConfigError`](API-Reference-parrot.knowledge.wiki.project).

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Alias `WikiProjectConfig`

Re-exported from [`parrot.knowledge.wiki.project.WikiProjectConfig`](API-Reference-parrot.knowledge.wiki.project).

## Function `add_entity`

Create a strictly validated authored entity and optional asserted links.

`add_entity(type_: str, title: str, body: str | None, project: str | None, status: str | None, date_: str | None, due: str | None, owner: str | None, links: tuple[str, ...], rel: str, by: str | None, as_json: bool, path_: str | None, store_opt: str | None, backend_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `type_` | `str` |  |  |
| `title` | `str` |  |  |
| `body` | `str \| None` |  |  |
| `project` | `str \| None` |  |  |
| `status` | `str \| None` |  |  |
| `date_` | `str \| None` |  |  |
| `due` | `str \| None` |  |  |
| `owner` | `str \| None` |  |  |
| `links` | `tuple[str, ...]` |  |  |
| `rel` | `str` |  |  |
| `by` | `str \| None` |  |  |
| `as_json` | `bool` |  |  |
| `path_` | `str \| None` |  |  |
| `store_opt` | `str \| None` |  |  |
| `backend_opt` | `str \| None` |  |  |

## Alias `authoring_identity`

Re-exported from [`parrot.knowledge.wiki.identity.authoring_identity`](API-Reference-parrot.knowledge.wiki.identity).

## Alias `create_wiki_store`

Re-exported from [`parrot.knowledge.wiki.store.create_wiki_store`](API-Reference-parrot.knowledge.wiki.store).

## Function `entity`

Typed entities: add, list and reindex page attributes.

`entity() -> None`

## Alias `find_project_root`

Re-exported from [`parrot.knowledge.wiki.project.find_project_root`](API-Reference-parrot.knowledge.wiki.project).

## Function `list_entities`

List matching entity stubs from selected readable planes.

`list_entities(type_: str | None, status: str | None, project: str | None, since: str | None, until: str | None, ns_opt: str | None, limit: int, as_json: bool, path_: str | None, store_opt: str | None, backend_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `type_` | `str \| None` |  |  |
| `status` | `str \| None` |  |  |
| `project` | `str \| None` |  |  |
| `since` | `str \| None` |  |  |
| `until` | `str \| None` |  |  |
| `ns_opt` | `str \| None` |  |  |
| `limit` | `int` |  |  |
| `as_json` | `bool` |  |  |
| `path_` | `str \| None` |  |  |
| `store_opt` | `str \| None` |  |  |
| `backend_opt` | `str \| None` |  |  |

## Alias `load_effective_config`

Re-exported from [`parrot.knowledge.wiki.project.load_effective_config`](API-Reference-parrot.knowledge.wiki.project).

## Alias `load_global_registry`

Re-exported from [`parrot.knowledge.wiki.project.load_global_registry`](API-Reference-parrot.knowledge.wiki.project).

## Attribute `logger`

## Alias `merge_namespaces`

Re-exported from [`parrot.knowledge.wiki.project.merge_namespaces`](API-Reference-parrot.knowledge.wiki.project).

## Alias `normalize_frontmatter`

Re-exported from [`parrot.knowledge.wiki.entities.normalize_frontmatter`](API-Reference-parrot.knowledge.wiki.entities).

## Alias `parse_leading_yaml`

Re-exported from [`parrot.knowledge.wiki.entities.parse_leading_yaml`](API-Reference-parrot.knowledge.wiki.entities).

## Function `reindex_entities`

Back-fill preserved source frontmatter in one writable local plane.

`reindex_entities(category: str | None, dry_run: bool, ns_opt: str | None, path_: str | None, store_opt: str | None, backend_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `category` | `str \| None` |  |  |
| `dry_run` | `bool` |  |  |
| `ns_opt` | `str \| None` |  |  |
| `path_` | `str \| None` |  |  |
| `store_opt` | `str \| None` |  |  |
| `backend_opt` | `str \| None` |  |  |

## Alias `resolve_namespaces`

Re-exported from [`parrot.knowledge.wiki.federation.resolve_namespaces`](API-Reference-parrot.knowledge.wiki.federation).

## Alias `sqlite_policy_from_config`

Re-exported from [`parrot.knowledge.wiki.project.sqlite_policy_from_config`](API-Reference-parrot.knowledge.wiki.project).

## Alias `wiki_backend_names`

Re-exported from [`parrot.knowledge.wiki.store.wiki_backend_names`](API-Reference-parrot.knowledge.wiki.store).

## Alias `wiki_write_lock`

Re-exported from [`parrot.knowledge.wiki.project.wiki_write_lock`](API-Reference-parrot.knowledge.wiki.project).
