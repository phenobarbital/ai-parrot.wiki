# parrot.knowledge.pageindex.retriever

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/pageindex/retriever.py)

PageIndex tree-search retriever for RAG.

## Alias `LLMWalkSettings`

Re-exported from [`parrot.knowledge.pageindex.llm_walk.LLMWalkSettings`](API-Reference-parrot.knowledge.pageindex.llm_walk).

## Alias `PageIndexLLMAdapter`

Re-exported from [`parrot.knowledge.pageindex.llm_adapter.PageIndexLLMAdapter`](API-Reference-parrot.knowledge.pageindex.llm_adapter).

## Class `PageIndexRetriever`

Tree-search retriever using an LLM to navigate a PageIndex tree.

Given a query, the retriever asks an LLM to reason over the tree
structure and identify which nodes are most likely to contain
relevant information.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `dict \| list` |  |  |
| `adapter` | `PageIndexLLMAdapter` |  |  |
| `expert_knowledge` | `Optional[str]` | `None` |  |
| `model` | `Optional[str]` | `None` |  |
| `walk_settings` | `Optional[LLMWalkSettings]` | `None` |  |

### Method `PageIndexRetriever.search`

Run the bounded walk with this retriever's adapter, knowledge and settings.

`search(query: str, seeds: Optional[Sequence[str]] = None) -> TreeSearchResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `seeds` | `Optional[Sequence[str]]` | `None` |  |

Returns: `TreeSearchResult`

### Method `PageIndexRetriever.retrieve`

Search tree and return concatenated text of matching nodes.

If nodes have 'text' fields, those are used directly.
If pdf_pages is provided, text is extracted from page ranges.
Otherwise returns node titles and summaries.

`retrieve(query: str, pdf_pages: Optional[list[tuple[str, int]]] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `pdf_pages` | `Optional[list[tuple[str, int]]]` | `None` |  |

Returns: `str`

### Method `PageIndexRetriever.get_tree_context`

Return the tree structure as formatted context for system prompts.

`get_tree_context(include_summaries: bool = True) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `include_summaries` | `bool` | `True` | If True, include node summaries in the context. |

Returns: `str` — Formatted string representation of the tree.

### Method `PageIndexRetriever.get_tree_json`

Return the full tree data as a dictionary.

`get_tree_json() -> dict`

Returns: `dict`

### Method `PageIndexRetriever.from_json`

Create a retriever from a JSON file path or dict.

`from_json(json_data: dict | str, adapter: PageIndexLLMAdapter, expert_knowledge: Optional[str] = None, model: Optional[str] = None) -> PageIndexRetriever`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `json_data` | `dict \| str` |  |  |
| `adapter` | `PageIndexLLMAdapter` |  |  |
| `expert_knowledge` | `Optional[str]` | `None` |  |
| `model` | `Optional[str]` | `None` |  |

Returns: `PageIndexRetriever`

## Alias `TreeSearchResult`

Re-exported from [`parrot.knowledge.pageindex.schemas.TreeSearchResult`](API-Reference-parrot.knowledge.pageindex.schemas).

## Alias `find_node_by_id`

Re-exported from [`parrot.knowledge.pageindex.utils.find_node_by_id`](API-Reference-parrot.knowledge.pageindex.utils).

## Alias `get_nodes`

Re-exported from [`parrot.knowledge.pageindex.utils.get_nodes`](API-Reference-parrot.knowledge.pageindex.utils).

## Alias `llm_tree_walk`

Re-exported from [`parrot.knowledge.pageindex.llm_walk.llm_tree_walk`](API-Reference-parrot.knowledge.pageindex.llm_walk).
