# parrot.knowledge.pageindex.okf.migrate

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/pageindex/okf/migrate.py)

okf-migrate: Retrofit existing PageIndex trees with OKF fields.

This module provides ``okf_migrate()`` — the main migration command that
enriches a bare PageIndex tree with OKF fields:

1. Derives ``concept_id`` for every node via ``assign_concept_ids()``.
2. Classifies ``type`` via LLM with content-addressed caching; falls back
   to ``ConceptType.SECTION`` when LLM is unavailable or the adapter is
   ``None``.
3. Builds ``source`` provenance from ``doc_name`` + ``start_index``/``end_index``.
4. Parses sidecar body markdown links → ``relates_to`` candidates
   (``rel: references``).
5. Renames sidecars ``<node_id>.md`` → ``<flattened_concept_id>.md`` with
   projected frontmatter.
6. Generates root ``index.md``.
7. Saves the enriched tree JSON.
8. Emits a ``MigrationReport``.

The command is **idempotent**: re-running on an already-migrated tree
produces identical output.  Content-addressed type cache ensures LLM is
called at most once per (model_id, title, summary) tuple.

Design notes (spec §3 Module 6, D3, D8, D10):
- Only explicit markdown links become ``relates_to``; LLM-inferred edges
  are deferred to the HITL-gated pass.
- ``force_reclassify=True`` bypasses the content-addressed cache.
- Cache is persisted as a JSON sidecar alongside the tree.

## Alias `ConceptType`

Re-exported from [`parrot.knowledge.pageindex.okf.ontology.ConceptType`](API-Reference-parrot.knowledge.pageindex.okf.ontology).

## Alias `JSONTreeStore`

Re-exported from [`parrot.knowledge.pageindex.store.JSONTreeStore`](API-Reference-parrot.knowledge.pageindex.store).

## Class `MigrationReport`

Report produced by ``okf_migrate()``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  | Name of the migrated tree. |
| `nodes_processed` | `int` | `0` | Total nodes processed. |
| `types_histogram` | `dict[str, int]` |  | Count of each ConceptType assigned. |
| `links_resolved` | `int` | `0` | Number of markdown links successfully resolved. |
| `links_broken` | `int` | `0` | Number of markdown links with unknown targets. |
| `slug_collisions` | `int` | `0` | Number of concept_id collisions resolved with suffixes. |
| `files_renamed` | `int` | `0` | Number of sidecar files renamed to concept_id keys. |

## Alias `NodeContentStore`

Re-exported from [`parrot.knowledge.pageindex.content_store.NodeContentStore`](API-Reference-parrot.knowledge.pageindex.content_store).

## Alias `SourceProvenance`

Re-exported from [`parrot.knowledge.pageindex.okf.ontology.SourceProvenance`](API-Reference-parrot.knowledge.pageindex.okf.ontology).

## Alias `assign_concept_ids`

Re-exported from [`parrot.knowledge.pageindex.okf.concept_id.assign_concept_ids`](API-Reference-parrot.knowledge.pageindex.okf.concept_id).

## Alias `flatten_concept_id_for_filename`

Re-exported from [`parrot.knowledge.pageindex.okf.projection.flatten_concept_id_for_filename`](API-Reference-parrot.knowledge.pageindex.okf.projection).

## Alias `generate_index_md`

Re-exported from [`parrot.knowledge.pageindex.okf.projection.generate_index_md`](API-Reference-parrot.knowledge.pageindex.okf.projection).

## Attribute `logger`

## Function `okf_migrate`

Retrofit an existing PageIndex tree with OKF fields.

Steps:
1. Load authoritative JSON.
2. Assign concept_ids (idempotent, deterministic).
3. For each node: classify type (cached), build source, parse links.
4. Save enriched tree JSON.
5. Project sidecars (rename to concept_id keys).
6. Write root index.md.
7. Return MigrationReport.

`okf_migrate(tree_name: str, tree_store: JSONTreeStore, content_store: NodeContentStore, adapter: Any, *, force_reclassify: bool = False) -> MigrationReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  | Name of the PageIndex tree to migrate. |
| `tree_store` | `JSONTreeStore` |  | ``JSONTreeStore`` instance. |
| `content_store` | `NodeContentStore` |  | ``NodeContentStore`` instance. |
| `adapter` | `Any` |  | LLM adapter for type classification, or ``None`` for fallback. |
| `force_reclassify` | `bool` | `False` | If ``True``, ignore existing type cache entries. |

Returns: `MigrationReport` — ``MigrationReport`` with migration statistics.

## Alias `parse_markdown_links`

Re-exported from [`parrot.knowledge.pageindex.okf.graph.parse_markdown_links`](API-Reference-parrot.knowledge.pageindex.okf.graph).

## Alias `project_sidecars`

Re-exported from [`parrot.knowledge.pageindex.okf.projection.project_sidecars`](API-Reference-parrot.knowledge.pageindex.okf.projection).

## Alias `structure_to_list`

Re-exported from [`parrot.knowledge.pageindex.utils.structure_to_list`](API-Reference-parrot.knowledge.pageindex.utils).
