# parrot.knowledge.wiki.ledger.listing

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/listing.py)

Pure ledger listing metadata and text rendering.

## Function `enrich_issue_listing`

Copy issue rows and add canonical open-pool group and source feature IDs.

`enrich_issue_listing(rows: Sequence[Mapping[str, Any]], *, task_features: Mapping[str, str]) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rows` | `Sequence[Mapping[str, Any]]` |  | Complete issue snapshot before display filtering. |
| `task_features` | `Mapping[str, str]` |  | Unambiguous task-to-feature ownership mapping. |

Returns: `list[dict[str, Any]]` — Rows in original order with nullable fix_group_id and feature_id.

## Alias `plan_fix_batch`

Re-exported from [`parrot.knowledge.wiki.ledger.fix_planner.plan_fix_batch`](API-Reference-parrot.knowledge.wiki.ledger.fix_planner).

## Function `render_issue_listing`

Render issue rows and one optional group-fix hint without a trailing newline.

`render_issue_listing(rows: Sequence[Mapping[str, Any]]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rows` | `Sequence[Mapping[str, Any]]` |  | Display-selected rows; legacy rows may lack the additive keys. |

Returns: `str` — Spec §2 text, or 'No matching issues.' when empty. Line breaks inside a title or claimant are flattened so every issue stays on one line.
