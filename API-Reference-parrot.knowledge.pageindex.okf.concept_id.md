# parrot.knowledge.pageindex.okf.concept_id

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/pageindex/okf/concept_id.py)

Deterministic slug generation for OKF concept identifiers.

Implements stable ``concept_id`` derivation from node titles and parent paths.
``concept_id`` is the stable identity anchor for the entire OKF layer — it
survives ``reindex_node_ids``, ``splice_subtree``, and ``delete_node`` operations.

Design notes (from spec §2, D3, D8):
- ``concept_id`` is a deterministic slug — same title + parent path → same slug.
- Collisions (duplicate titles at the same level) are resolved with numeric
  suffixes (``-2``, ``-3``, ...) that are stable across runs.
- The first occurrence in depth-first order keeps the bare slug.
- Slash-separated hierarchy levels encode parent/child relationships.
  The projection layer flattens slashes to ``--`` for filesystem storage.

## Function `assign_concept_ids`

Walk the tree depth-first and write deterministic ``concept_id`` values.

This is the public entry point for enriching a bare PageIndex tree with
``concept_id`` fields.  Running twice on the same tree produces identical
values (idempotent and deterministic).

The function:
1. Walks the tree depth-first via ``structure``.
2. Derives a slug for each node via ``derive_concept_id``.
3. Resolves per-level collisions via sibling-scoped dedup in
   ``_assign_recursive`` — children always inherit the post-dedup
   parent path.

`assign_concept_ids(tree: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `dict[str, Any]` |  | PageIndex tree dict with a ``structure`` list of node dicts. Modified in place. |

## Function `dedup_concept_ids`

Resolve slug collisions with stable numeric suffixes.

The first occurrence (in list order, which must be depth-first) keeps the
bare slug.  Subsequent duplicates receive ``-2``, ``-3``, etc.  The
assignment is stable across runs because the input list ordering is
deterministic (depth-first tree walk).

Modifies ``nodes`` in place.

`dedup_concept_ids(nodes: list[dict]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `list[dict]` |  | Flat list of node dicts, each with a ``concept_id`` key. Must be in depth-first order (same as produced by ``assign_concept_ids``). |

## Function `derive_concept_id`

Derive a deterministic concept_id slug from a title.

The slug is scoped under ``parent_path`` using a ``/`` separator, encoding
the hierarchy level (e.g. ``controls/nist-800-53/ir-4``).

Note: forward slashes in ``parent_path`` are preserved and encode hierarchy;
they are NOT filesystem path separators here.  The projection layer handles
flattening for storage.

`derive_concept_id(title: str, parent_path: str = '') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  | Node title string (human-readable). |
| `parent_path` | `str` | `''` | Optional parent scope prefix (e.g. ``"controls/nist-800-53"``). |

Returns: `str` — Deterministic slug, e.g.  ``"aws-incident-response"`` or ``"controls/nist-800-53/ir-4"``.
