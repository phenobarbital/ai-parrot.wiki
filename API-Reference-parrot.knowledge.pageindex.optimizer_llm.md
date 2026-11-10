# parrot.knowledge.pageindex.optimizer_llm

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/pageindex/optimizer_llm.py)

LLM passes of the PageIndex tree optimizer (FEAT-846, Module 2).

## Alias `DATA_FRAMING_INSTRUCTION`

Re-exported from [`parrot.knowledge.pageindex.framing.DATA_FRAMING_INSTRUCTION`](API-Reference-parrot.knowledge.pageindex.framing).

## Alias `DocumentRevision`

Re-exported from [`parrot.knowledge.pageindex.segments.DocumentRevision`](API-Reference-parrot.knowledge.pageindex.segments).

## Class `HeadingProposals`

Structured output containing segment sequences for printed sub-headings.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `seqs` | `list[int]` |  |  |

## Alias `KeyItem`

Re-exported from [`parrot.knowledge.pageindex.optimizer.KeyItem`](API-Reference-parrot.knowledge.pageindex.optimizer).

## Class `KeyItemProposal`

A model-proposed key item anchored to a document segment.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  |  |
| `kind` | `Literal['literal', 'abstractive']` |  |  |
| `seq` | `int` |  |  |

## Class `KeyItemProposals`

Structured output containing proposed key items.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `list[KeyItemProposal]` |  |  |

## Attribute `LLM_INPUT_BUDGET_TOKENS`

## Alias `OptimizePlan`

Re-exported from [`parrot.knowledge.pageindex.optimizer.OptimizePlan`](API-Reference-parrot.knowledge.pageindex.optimizer).

## Alias `OptimizerSettings`

Re-exported from [`parrot.knowledge.pageindex.optimizer.OptimizerSettings`](API-Reference-parrot.knowledge.pageindex.optimizer).

## Attribute `PROMPT_VERSION`

## Alias `PassStamp`

Re-exported from [`parrot.knowledge.pageindex.optimizer.PassStamp`](API-Reference-parrot.knowledge.pageindex.optimizer).

## Alias `Revisions`

Re-exported from [`parrot.knowledge.pageindex.optimizer.Revisions`](API-Reference-parrot.knowledge.pageindex.optimizer).

## Alias `Segment`

Re-exported from [`parrot.knowledge.pageindex.segments.Segment`](API-Reference-parrot.knowledge.pageindex.segments).

## Alias `SegmentAddress`

Re-exported from [`parrot.knowledge.pageindex.segments.SegmentAddress`](API-Reference-parrot.knowledge.pageindex.segments).

## Alias `SegmentRead`

Re-exported from [`parrot.knowledge.pageindex.segments.SegmentRead`](API-Reference-parrot.knowledge.pageindex.segments).

## Class `SummaryOut`

Structured output reserved for the optimizer summary pass.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `summary` | `str` |  |  |

## Function `adapter_is_live`

Return whether an adapter has a configured client.

`adapter_is_live(adapter: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `adapter` | `Any` |  |  |

Returns: `bool`

## Function `compose_parent`

Compose a parent summary from child summaries, text, and key items.

With a model, the joined child summaries and the key items are each clipped to a quarter of
``LLM_INPUT_BUDGET_TOKENS``, and only the first window of the node's own text that fits the remaining budget
is framed.

`compose_parent(node: dict, revision: DocumentRevision, adapter: Optional[Any], settings: OptimizerSettings, *, report: Optional[Any] = None) -> tuple[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |
| `revision` | `DocumentRevision` |  |  |
| `adapter` | `Optional[Any]` |  |  |
| `settings` | `OptimizerSettings` |  |  |
| `report` | `Optional[Any]` | `None` |  |

Returns: `tuple[str, str]`

## Alias `create_clean_structure_for_description`

Re-exported from [`parrot.knowledge.pageindex.utils.create_clean_structure_for_description`](API-Reference-parrot.knowledge.pageindex.utils).

## Function `describe_document`

Return a framed description of a structure when a live adapter is available.

`describe_document(structure: Any, adapter: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `structure` | `Any` |  |  |
| `adapter` | `Any` |  |  |

Returns: `str`

## Function `execution_digest`

Return a stable, credential-free digest of the LLM execution context.

`execution_digest(adapter: Optional[Any], *, mode: str, prompt_version: str = PROMPT_VERSION) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `adapter` | `Optional[Any]` |  |  |
| `mode` | `str` |  |  |
| `prompt_version` | `str` | `PROMPT_VERSION` |  |

Returns: `str`

## Alias `frame_segments`

Re-exported from [`parrot.knowledge.pageindex.framing.frame_segments`](API-Reference-parrot.knowledge.pageindex.framing).

## Alias `frame_text`

Re-exported from [`parrot.knowledge.pageindex.framing.frame_text`](API-Reference-parrot.knowledge.pageindex.framing).

## Function `heading_like`

Return whether a segment can be accepted as a printed sub-heading.

A single line that is not a table, code block or caption, whose cleaned text passes ``is_heading_text``
(word cap, no trailing ``.``/``;``/``:``/``,``, no trailing conjunction, no list-marker prefix).

`heading_like(segment: Segment) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `segment` | `Segment` |  |  |

Returns: `bool`

## Alias `heading_title`

Re-exported from [`parrot.knowledge.pageindex.layout_structure.heading_title`](API-Reference-parrot.knowledge.pageindex.layout_structure).

## Alias `is_heading_text`

Re-exported from [`parrot.knowledge.pageindex.optimizer.is_heading_text`](API-Reference-parrot.knowledge.pageindex.optimizer).

## Alias `is_stamped`

Re-exported from [`parrot.knowledge.pageindex.optimizer.is_stamped`](API-Reference-parrot.knowledge.pageindex.optimizer).

## Function `literal_in_anchor`

Return whether a literal label occurs in its anchor after normalization.

`literal_in_anchor(label: str, text: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  |  |
| `text` | `str` |  |  |

Returns: `bool`

## Alias `owned_tokens`

Re-exported from [`parrot.knowledge.pageindex.optimizer.owned_tokens`](API-Reference-parrot.knowledge.pageindex.optimizer).

## Alias `pass_cache_key`

Re-exported from [`parrot.knowledge.pageindex.optimizer.pass_cache_key`](API-Reference-parrot.knowledge.pageindex.optimizer).

## Alias `pass_input`

Re-exported from [`parrot.knowledge.pageindex.optimizer.pass_input`](API-Reference-parrot.knowledge.pageindex.optimizer).

## Function `propose_headings`

Return valid printed-heading sequences proposed by live, framed LLM calls.

Only the node's ``heading_like`` segments are framed, windowed under ``LLM_INPUT_BUDGET_TOKENS`` (one call per
window); a node without candidates makes no call. Every proposal is validated against the node's owned segments.

`propose_headings(node: dict, revision: DocumentRevision, adapter: Any, settings: OptimizerSettings, *, report: Optional[Any] = None) -> list[int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |
| `revision` | `DocumentRevision` |  |  |
| `adapter` | `Any` |  |  |
| `settings` | `OptimizerSettings` |  |  |
| `report` | `Optional[Any]` | `None` |  |

Returns: `list[int]`

## Function `propose_key_items`

Return valid, capped key items proposed by live, framed LLM calls.

The node's segments are windowed under ``LLM_INPUT_BUDGET_TOKENS``; each window is asked for up to
``ceil(max_key_items / windows)`` items and at most ``max_key_items`` are accepted in total. Every proposal is
validated against the node's owned segments (literal labels must occur in their anchor).

`propose_key_items(node: dict, revision: DocumentRevision, adapter: Any, settings: OptimizerSettings, *, report: Optional[Any] = None) -> list[KeyItem]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |
| `revision` | `DocumentRevision` |  |  |
| `adapter` | `Any` |  |  |
| `settings` | `OptimizerSettings` |  |  |
| `report` | `Optional[Any]` | `None` |  |

Returns: `list[KeyItem]`

## Function `reads_for`

Return complete reads for the unique segments owned by ``node``.

`reads_for(node: dict, revision: DocumentRevision) -> list[SegmentRead]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |
| `revision` | `DocumentRevision` |  |  |

Returns: `list[SegmentRead]`

## Alias `reconcile_key_items`

Re-exported from [`parrot.knowledge.pageindex.optimizer.reconcile_key_items`](API-Reference-parrot.knowledge.pageindex.optimizer).

## Alias `refresh_after_counts`

Re-exported from [`parrot.knowledge.pageindex.optimizer.refresh_after_counts`](API-Reference-parrot.knowledge.pageindex.optimizer).

## Function `run_llm_passes`

Run optimizer LLM work and retain successful completion records for later finalization.

`run_llm_passes(plan: OptimizePlan, revisions: Revisions, adapter: Optional[Any], settings: OptimizerSettings, *, with_summaries: bool = True) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan` | `OptimizePlan` |  |  |
| `revisions` | `Revisions` |  |  |
| `adapter` | `Optional[Any]` |  |  |
| `settings` | `OptimizerSettings` |  |  |
| `with_summaries` | `bool` | `True` |  |

## Alias `split_at`

Re-exported from [`parrot.knowledge.pageindex.optimizer.split_at`](API-Reference-parrot.knowledge.pageindex.optimizer).

## Function `summarize_leaf`

Return an inline or framed, capped summary for a leaf node.

A live leaf that fits ``LLM_INPUT_BUDGET_TOKENS`` is summarized in one call; a larger one is summarized per
window, then one reduce call combines the framed partial summaries.

`summarize_leaf(node: dict, revision: DocumentRevision, adapter: Optional[Any], settings: OptimizerSettings, *, report: Optional[Any] = None) -> tuple[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |
| `revision` | `DocumentRevision` |  |  |
| `adapter` | `Optional[Any]` |  |  |
| `settings` | `OptimizerSettings` |  |  |
| `report` | `Optional[Any]` | `None` |  |

Returns: `tuple[str, str]`

## Function `window_reads`

Split reads, in order, into consecutive windows whose cost stays within ``budget``.

Cost of a read = its segment's stored ``tokens`` plus ``_FRAME_OVERHEAD_TOKENS``. A single read over the budget
forms its own window, its ``text`` clipped proportionally until ``count_tokens`` fits the budget
(``truncated=True``, ``end`` adjusted).

`window_reads(reads: list[SegmentRead], revision: DocumentRevision, *, budget: Optional[int] = None) -> list[list[SegmentRead]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reads` | `list[SegmentRead]` |  | Segment reads in document order. |
| `revision` | `DocumentRevision` |  | The revision the reads come from. |
| `budget` | `Optional[int]` | `None` | Token budget per window; defaults to ``LLM_INPUT_BUDGET_TOKENS`` read at call time. |

Returns: `list[list[SegmentRead]]` — The windows, or ``[]`` for no reads.
