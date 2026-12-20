# parrot.knowledge.pageindex.llm_walk

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/pageindex/llm_walk.py)

Bounded LLM-guided descent over a PageIndex tree.

## Class `LLMWalkSettings`

Validated character, frontier and step budgets for one walk.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_steps` | `int` | `4` |  |
| `max_frontier_nodes` | `int` | `40` |  |
| `max_expand_per_step` | `int` | `4` |  |
| `max_selected` | `int` | `12` |  |
| `max_seed_nodes` | `int` | `8` |  |
| `summary_chars` | `int` | `160` |  |
| `full_outline_max_chars` | `int` | `6000` |  |

## Alias `PageIndexLLMAdapter`

Re-exported from [`parrot.knowledge.pageindex.llm_adapter.PageIndexLLMAdapter`](API-Reference-parrot.knowledge.pageindex.llm_adapter).

## Alias `TreeSearchResult`

Re-exported from [`parrot.knowledge.pageindex.schemas.TreeSearchResult`](API-Reference-parrot.knowledge.pageindex.schemas).

## Alias `WalkStep`

Re-exported from [`parrot.knowledge.pageindex.schemas.WalkStep`](API-Reference-parrot.knowledge.pageindex.schemas).

## Alias `find_node_by_id`

Re-exported from [`parrot.knowledge.pageindex.utils.find_node_by_id`](API-Reference-parrot.knowledge.pageindex.utils).

## Alias `frame_text`

Re-exported from [`parrot.knowledge.pageindex.framing.frame_text`](API-Reference-parrot.knowledge.pageindex.framing).

## Function `llm_tree_walk`

Select ordered unique IDs by a compact shortcut or bounded descent.

Only shown IDs may be selected or expanded. Never send node text.
Adapter/parsing errors return selections collected before the failure.

`llm_tree_walk(tree: dict | list, query: str, adapter: PageIndexLLMAdapter, *, seeds: Sequence[str] = (), settings: Optional[LLMWalkSettings] = None, expert_knowledge: Optional[str] = None) -> TreeSearchResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `dict \| list` |  |  |
| `query` | `str` |  |  |
| `adapter` | `PageIndexLLMAdapter` |  |  |
| `seeds` | `Sequence[str]` | `()` |  |
| `settings` | `Optional[LLMWalkSettings]` | `None` |  |
| `expert_knowledge` | `Optional[str]` | `None` |  |

Returns: `TreeSearchResult`

## Attribute `logger`

## Alias `structure_to_list`

Re-exported from [`parrot.knowledge.pageindex.utils.structure_to_list`](API-Reference-parrot.knowledge.pageindex.utils).
