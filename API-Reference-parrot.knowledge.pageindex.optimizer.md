# parrot.knowledge.pageindex.optimizer

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/pageindex/optimizer.py)

Deterministic PageIndex tree optimizer (FEAT-846, Module 1).

## Alias `DocumentRevision`

Re-exported from [`parrot.knowledge.pageindex.segments.DocumentRevision`](API-Reference-parrot.knowledge.pageindex.segments).

## Class `ExpandAction`

A leaf expansion recorded for the optimization report.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `parent_title` | `str` |  |  |
| `parent_concept_id` | `Optional[str]` |  |  |
| `pieces` | `list[str]` |  |  |
| `source` | `Literal['layout', 'llm']` |  |  |

## Class `KeyItem`

An item anchored to a segment in a document revision.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  |  |
| `kind` | `Literal['literal', 'abstractive']` |  |  |
| `seq` | `int` |  |  |
| `page` | `Optional[int]` | `None` |  |
| `ordinal` | `int` | `0` |  |

## Alias `MAX_HEADING_WORDS`

Re-exported from [`parrot.knowledge.pageindex.layout_structure.MAX_HEADING_WORDS`](API-Reference-parrot.knowledge.pageindex.layout_structure).

## Class `MergeAction`

A normalization merge recorded for the optimization report.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `absorbed_concept_id` | `Optional[str]` |  |  |
| `absorbed_title` | `str` |  |  |
| `into_concept_id` | `Optional[str]` |  |  |
| `into_title` | `str` |  |  |
| `reason` | `Literal['duplicate_span', 'empty', 'under_minimum']` |  |  |

## Attribute `OPTIMIZER_VERSION`

## Class `OptimizePlan`

A candidate tree (deep copy of the input) plus the report and the per-node LLM cache.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate` | `dict[str, Any]` |  |  |
| `report` | `OptimizeReport` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `mutable` | `set[int]` |  |
| `touched` | `set[int]` |  |
| `pending_stamps` | `dict[int, dict[str, PassStamp]]` |  |
| `llm_cache` | `dict[str, Any]` |  |
| `optimizable_roots` | `list[dict]` |  |

## Class `OptimizeReport`

Results and diagnostics for one optimizer plan.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` | `''` |  |
| `node_id` | `Optional[str]` | `None` |  |
| `dry_run` | `bool` | `True` |  |
| `generation_before` | `Optional[int]` | `None` |  |
| `generation_after` | `Optional[int]` | `None` |  |
| `documents` | `list[str]` |  |  |
| `nodes_before` | `int` | `0` |  |
| `nodes_after` | `int` | `0` |  |
| `leaves_over_target_before` | `int` | `0` |  |
| `leaves_over_target_after` | `int` | `0` |  |
| `merged` | `list[MergeAction]` |  |  |
| `expanded` | `list[ExpandAction]` |  |  |
| `key_items_added` | `int` | `0` |  |
| `summaries_written` | `int` | `0` |  |
| `repaired_gaps` | `int` | `0` |  |
| `skipped_locked` | `int` | `0` |  |
| `skipped_stamped` | `int` | `0` |  |
| `rejected_proposals` | `int` | `0` |  |
| `key_items_rehomed` | `int` | `0` |  |
| `llm_passes` | `str` | `'skipped (disabled)'` |  |
| `llm_calls_estimated` | `int` | `0` |  |
| `llm_calls_made` | `int` | `0` |  |
| `errors` | `list[str]` |  |  |
| `settings` | `OptimizerSettings` |  |  |

## Class `OptimizerSettings`

Provisional defaults (tuned by optimizer_eval, TASK-5376).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `target_leaf_tokens` | `int` | `1500` |  |
| `min_leaf_tokens` | `int` | `200` |  |
| `inline_summary_tokens` | `int` | `120` |  |
| `summary_max_words` | `int` | `60` |  |
| `max_key_items` | `int` | `8` |  |
| `routing_tokens_per_child` | `int` | `48` |  |
| `max_depth` | `int` | `8` |  |
| `llm_passes` | `bool` | `True` |  |

### Method `OptimizerSettings.settings_hash`

Return a stable, abbreviated digest of these settings.

`settings_hash() -> str`

Returns: `str`

## Class `OptimizerStamp`

Optimizer pass records and the origin of the node summary.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `passes` | `dict[Literal['headings', 'key_items', 'summary'], PassStamp]` |  |  |
| `summary` | `Literal['inline', 'llm', 'composed', 'none']` | `'none'` |  |

## Attribute `PSEUDO_HEADING_MAX_REPEATS`

## Class `PassStamp`

Completion record for one optimizer pass.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` |  |  |
| `input` | `str` |  |  |
| `settings` | `str` |  |  |
| `execution` | `str` |  |  |
| `at` | `str` |  |  |

## Attribute `RUNNING_LINE_MIN_DENSITY`

Share of its page range a repeated paragraph title must cover to count as a running header or footer.

## Attribute `Revisions`

## Alias `Segment`

Re-exported from [`parrot.knowledge.pageindex.segments.Segment`](API-Reference-parrot.knowledge.pageindex.segments).

## Attribute `TABLE_SPLIT_MIN_SHARE`

Share of a leaf's owned tokens that must be ``table`` segments before it may be split at page boundaries.

## Function `assign_ownership`

Assign parent residual ranges after recursively widening child spans.

`assign_ownership(node: dict) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |

## Function `document_running_keys`

Return the ``running_key`` of every paragraph title that runs through the revision as a header or footer.

A key qualifies when its paged ``paragraph`` segments sit on more than ``PSEUDO_HEADING_MAX_REPEATS`` distinct
pages, never twice on one page, and those pages cover at least ``RUNNING_LINE_MIN_DENSITY`` of the page range they
span. Segments without a page are ignored, so an unpaged revision returns an empty set.

`document_running_keys(revision: DocumentRevision) -> frozenset[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `revision` | `DocumentRevision` |  | The document revision whose paragraphs are scanned. |

Returns: `frozenset[str]` — The running keys of the revision's running headers and footers.

## Function `expand_at_headings`

Recursively expand oversized leaves at their shallowest owned heading level.

When the leaf owns no usable heading segment, it falls back to ``pseudo_heading_segments`` (standalone bold or
upper-case lines) and drops split points that would leave a piece under ``min_leaf_tokens``
(``_coalesce_split_points``) before ``split_at``; the expand action's source stays ``"layout"``. The document's
running-line keys are computed once (``document_running_keys``) when ``running_keys`` is ``None`` and passed down
the recursion. A leaf with no heading and no pseudo-heading split point falls back to ``table_page_splits``:
page-range pieces of a long table, titled through ``split_at(..., titles=...)``.

`expand_at_headings(node: dict, revision: DocumentRevision, settings: OptimizerSettings, report: OptimizeReport, *, depth: int, running_keys: Optional[frozenset[str]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |
| `revision` | `DocumentRevision` |  |  |
| `settings` | `OptimizerSettings` |  |  |
| `report` | `OptimizeReport` |  |  |
| `depth` | `int` |  |  |
| `running_keys` | `Optional[frozenset[str]]` | `None` |  |

## Function `finalize_stamps`

Persist valid pending completion records for mutable candidate nodes only.

`finalize_stamps(plan: OptimizePlan) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan` | `OptimizePlan` |  |  |

## Function `heading_segments`

Return owned heading segments, excluding a matching first title heading.

`heading_segments(node: dict, revision: DocumentRevision) -> list[Segment]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |
| `revision` | `DocumentRevision` |  |  |

Returns: `list[Segment]`

## Alias `heading_title`

Re-exported from [`parrot.knowledge.pageindex.layout_structure.heading_title`](API-Reference-parrot.knowledge.pageindex.layout_structure).

## Function `is_heading_text`

Return whether a cleaned, single-line title reads as a printed heading.

False for empty or multi-line text, more than ``MAX_HEADING_WORDS`` words, a trailing ``.``, ``;``, ``:`` or
``,``, a lower-case last word that is a conjunction (and, or, nor, y, e, o, u, ni), or a list-marker prefix
(``(a) ``, ``a) ``, ``(iv) ``, ``- ``, ``• ``, ``* ``). Numbered headings such as ``1. Introduction`` and
appendix labels such as ``Appendix E`` stay valid.

`is_heading_text(title: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  | The title text, already cleaned with ``heading_title``. |

Returns: `bool` — True when the text can be accepted as a heading.

## Function `is_locked`

Return whether a node is explicitly locked.

`is_locked(node: dict) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |

Returns: `bool`

## Function `is_stamped`

Return whether a matching completion record exists for this pass.

`is_stamped(node: dict, settings: OptimizerSettings, *, pass_name: str, input_hash: str, execution: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |
| `settings` | `OptimizerSettings` |  |  |
| `pass_name` | `str` |  |  |
| `input_hash` | `str` |  |  |
| `execution` | `str` |  |  |

Returns: `bool`

## Function `leaves_over_target`

Count oversized leaf nodes in the supplied document roots.

`leaves_over_target(nodes: list[dict], revisions: Revisions, settings: OptimizerSettings) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `list[dict]` |  |  |
| `revisions` | `Revisions` |  |  |
| `settings` | `OptimizerSettings` |  |  |

Returns: `int`

## Function `normalize`

Collapse duplicate/empty leaves and contiguous undersized sibling leaves.

An empty leaf (no children, no owned ranges) is absorbed into ``parent`` with reason ``"empty"`` (its
``concept_id`` becomes a parent alias) and removed. A published empty leaf (``node_id`` set) without a
``concept_id`` is kept, because its removal could never pass ``validate_candidate``. Without ``parent`` an
empty leaf is removed unrecorded (legacy behaviour). The recursion passes each child as the ``parent`` of
its own children.

`normalize(parent_children: list[dict], revision: DocumentRevision, settings: OptimizerSettings, report: OptimizeReport, *, parent: Optional[dict] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `parent_children` | `list[dict]` |  | The sibling list to normalize in place. |
| `revision` | `DocumentRevision` |  | The document revision the nodes are anchored to. |
| `settings` | `OptimizerSettings` |  | Optimizer settings (``min_leaf_tokens``). |
| `report` | `OptimizeReport` |  | Report receiving merge actions and counters. |
| `parent` | `Optional[dict]` | `None` | The node owning ``parent_children``; it absorbs empty leaves. |

## Alias `normalize_title`

Re-exported from [`parrot.knowledge.pageindex.segments.normalize_title`](API-Reference-parrot.knowledge.pageindex.segments).

## Function `optimizable_roots`

Return top-most imported roots in scope, excluding effective locks.

`optimizable_roots(tree: dict, revisions: Revisions, *, node_id: Optional[str] = None) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `dict` |  |  |
| `revisions` | `Revisions` |  |  |
| `node_id` | `Optional[str]` | `None` |  |

Returns: `list[dict]`

## Function `owned_tokens`

Sum of ``segments[seq].tokens`` over the node's owned ranges.

`owned_tokens(node: dict, revision: DocumentRevision) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |
| `revision` | `DocumentRevision` |  |  |

Returns: `int`

## Function `pass_cache_key`

Return the retry-cache key for one pass invocation.

`pass_cache_key(pass_name: str, input_hash: str, execution: str, settings: OptimizerSettings) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pass_name` | `str` |  |  |
| `input_hash` | `str` |  |  |
| `execution` | `str` |  |  |
| `settings` | `OptimizerSettings` |  |  |

Returns: `str`

## Function `pass_input`

Return the digest of structural input and dependencies consumed by a pass.

`pass_input(node: dict, pass_name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |
| `pass_name` | `str` |  |  |

Returns: `str`

## Function `plan_deterministic`

Build a deterministic candidate without writing completion stamps.

`plan_deterministic(tree: dict, revisions: Revisions, settings: OptimizerSettings, *, tree_name: str, node_id: Optional[str] = None) -> OptimizePlan`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `dict` |  |  |
| `revisions` | `Revisions` |  |  |
| `settings` | `OptimizerSettings` |  |  |
| `tree_name` | `str` |  |  |
| `node_id` | `Optional[str]` | `None` |  |

Returns: `OptimizePlan`

## Function `pseudo_heading_segments`

Return owned single-line paragraph segments that read as headings.

A candidate is a ``paragraph`` segment whose stripped text is one line, either fully wrapped in emphasis
(starts and ends with ``**`` or ``__``; split runs such as ``**P****ROLOGO**`` included) or whose cased letters
(at least two) are all upper case, and whose ``heading_title`` passes ``is_heading_text``. Titles occurring more
than ``PSEUDO_HEADING_MAX_REPEATS`` times among the node's owned paragraphs are dropped (running headers and
footers), as are titles whose ``running_key`` is a running line of the whole document (``running_keys``), and a
first candidate whose title matches the node title (same rule as ``heading_segments``).

`pseudo_heading_segments(node: dict, revision: DocumentRevision, *, running_keys: Optional[frozenset[str]] = None) -> list[Segment]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  | The leaf whose owned segments are scanned. |
| `revision` | `DocumentRevision` |  | The document revision the node is anchored to. |
| `running_keys` | `Optional[frozenset[str]]` | `None` | The document's running-line keys; ``None`` computes ``document_running_keys(revision)``. |

Returns: `list[Segment]` — The candidate segments in document order.

## Function `reconcile_key_items`

Re-home or drop key items whose anchor is outside their node's owned ranges.

Scans the nodes of ``root``'s document revision. For each node whose ``id()`` is in ``mutable``, a key item
(dict or ``KeyItem``) whose ``seq`` is not inside the node's ``owned`` ranges moves to the node of the same
document revision whose ``owned`` ranges contain ``seq`` when that node is in ``mutable``, skipping a duplicate
``(label, seq)`` already there (``report.key_items_rehomed += 1``). Otherwise the item is dropped
(``report.rejected_proposals += 1``). Nodes outside ``mutable`` are never modified.

`reconcile_key_items(root: dict, revision: DocumentRevision, mutable: set[int], report: OptimizeReport) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `dict` |  | The imported document root to scan. |
| `revision` | `DocumentRevision` |  | The document revision the nodes are anchored to. |
| `mutable` | `set[int]` |  | ``id()`` of the nodes the optimizer may change. |
| `report` | `OptimizeReport` |  | Report receiving the move and drop counters. |

## Function `refresh_after_counts`

Recompute the report's ``*_after`` counters from the current candidate (call after any structural pass).

`refresh_after_counts(plan: OptimizePlan, revisions: Revisions, settings: OptimizerSettings) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan` | `OptimizePlan` |  |  |
| `revisions` | `Revisions` |  |  |
| `settings` | `OptimizerSettings` |  |  |

## Function `repair_ownership`

Repair uncovered document ranges unless the current ownership overlaps.

`repair_ownership(doc_nodes: list[dict], revision: DocumentRevision, report: OptimizeReport) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc_nodes` | `list[dict]` |  |  |
| `revision` | `DocumentRevision` |  |  |
| `report` | `OptimizeReport` |  |  |

Returns: `list[str]`

## Function `routing_cost`

Return estimated routing tokens for proposed child pieces.

`routing_cost(pieces: list[dict], revision: DocumentRevision, settings: OptimizerSettings) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pieces` | `list[dict]` |  |  |
| `revision` | `DocumentRevision` |  |  |
| `settings` | `OptimizerSettings` |  |  |

Returns: `int`

## Alias `running_key`

Re-exported from [`parrot.knowledge.pageindex.layout.running_key`](API-Reference-parrot.knowledge.pageindex.layout).

## Function `should_expand`

Return whether a split reduces scanning cost without undersized pieces.

`should_expand(node_tokens: int, piece_tokens: list[int], cost: int, settings: OptimizerSettings) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_tokens` | `int` |  |  |
| `piece_tokens` | `list[int]` |  |  |
| `cost` | `int` |  |  |
| `settings` | `OptimizerSettings` |  |  |

Returns: `bool`

## Function `split_at`

Create children at valid owned split sequences when the cost model permits it.

A piece takes its title from its first segment's text, unless its start sequence is in ``titles``.

`split_at(node: dict, revision: DocumentRevision, seqs: list[int], *, source: str, settings: OptimizerSettings, report: OptimizeReport, titles: Optional[dict[int, str]] = None) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |
| `revision` | `DocumentRevision` |  |  |
| `seqs` | `list[int]` |  |  |
| `source` | `str` |  |  |
| `settings` | `OptimizerSettings` |  |  |
| `report` | `OptimizeReport` |  |  |
| `titles` | `Optional[dict[int, str]]` | `None` |  |

Returns: `list[dict]`

## Function `stamp_input`

Return the digest of structural inputs consumed by optimizer passes.

`stamp_input(node: dict) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |

Returns: `str`

## Alias `structure_to_list`

Re-exported from [`parrot.knowledge.pageindex.utils.structure_to_list`](API-Reference-parrot.knowledge.pageindex.utils).

## Function `table_page_splits`

Return page-boundary split points for a long table leaf, mapped to their piece titles.

Applies only when ``table`` segments hold at least ``TABLE_SPLIT_MIN_SHARE`` of the leaf's owned tokens and sit on
at least two pages. The owned segments from the first ``table`` segment on are grouped into page blocks (a block
starts where the page changes; an unpaged segment joins the current block) and packed from the last block
backward: a boundary goes before a block when adding it would exceed ``settings.target_leaf_tokens``, so a short
trailing page joins the piece before it. The points (the first ``table`` segment plus those boundaries) then pass
through ``_coalesce_split_points``. Each piece is titled after the leaf plus ``(page N)`` / ``(pages N-M)``. The
text before the first ``table`` segment stays with the leaf (the parent once split).

`table_page_splits(node: dict, revision: DocumentRevision, settings: OptimizerSettings) -> dict[int, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  | The oversized leaf. |
| `revision` | `DocumentRevision` |  | The document revision the node is anchored to. |
| `settings` | `OptimizerSettings` |  | Optimizer settings (``target_leaf_tokens``, ``min_leaf_tokens``). |

Returns: `dict[int, str]` — The split sequences mapped to piece titles, in order; ``{}`` when the rule does not apply or fewer than two points remain.

## Function `validate_candidate`

Validate ownership, key-item anchors, and protected-node immutability.

`validate_candidate(plan: OptimizePlan, revisions: Revisions, *, base_tree: dict) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan` | `OptimizePlan` |  |  |
| `revisions` | `Revisions` |  |  |
| `base_tree` | `dict` |  |  |

Returns: `list[str]`

## Alias `validate_ownership`

Re-exported from [`parrot.knowledge.pageindex.segments.validate_ownership`](API-Reference-parrot.knowledge.pageindex.segments).
