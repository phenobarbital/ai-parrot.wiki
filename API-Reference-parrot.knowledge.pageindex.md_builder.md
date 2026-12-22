# parrot.knowledge.pageindex.md_builder

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/pageindex/md_builder.py)

PageIndex tree builder for Markdown documents.

## Alias `PageIndexLLMAdapter`

Re-exported from [`parrot.knowledge.pageindex.llm_adapter.PageIndexLLMAdapter`](API-Reference-parrot.knowledge.pageindex.llm_adapter).

## Alias `count_tokens`

Re-exported from [`parrot.knowledge.pageindex.utils.count_tokens`](API-Reference-parrot.knowledge.pageindex.utils).

## Alias `create_clean_structure_for_description`

Re-exported from [`parrot.knowledge.pageindex.utils.create_clean_structure_for_description`](API-Reference-parrot.knowledge.pageindex.utils).

## Function `generate_node_summary_md`

Generate a summary for a markdown node.

`generate_node_summary_md(node: dict, adapter: PageIndexLLMAdapter) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  |  |
| `adapter` | `PageIndexLLMAdapter` |  |  |

Returns: `str`

## Function `generate_prefix_summaries`

Generate prefix summaries for all nodes.

`generate_prefix_summaries(tree: list[dict], adapter: PageIndexLLMAdapter) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `list[dict]` |  |  |
| `adapter` | `PageIndexLLMAdapter` |  |  |

## Attribute `logger`

## Function `md_to_tree`

Build a PageIndex tree from markdown text.

The tree itself — headings, nesting, node ids, per-node text — is derived
from the Markdown alone. The adapter is needed only for the optional LLM
passes (``if_add_node_summary``, ``if_add_doc_description``); pass ``None``
to build the structure offline and they are skipped.

`md_to_tree(md_text: str, adapter: PageIndexLLMAdapter | None = None, options: dict | config | None = None, doc_name: str = 'document.md') -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `md_text` | `str` |  | Full markdown document text. |
| `adapter` | `PageIndexLLMAdapter \| None` | `None` | LLM adapter wrapping any AbstractClient, or ``None`` for a structure-only build. |
| `options` | `dict \| config \| None` | `None` | Configuration dict or SimpleNamespace. |
| `doc_name` | `str` | `'document.md'` | Document identifier. |

Returns: `dict` — Dictionary with doc_name and structure (the tree).

## Function `parse_markdown_structure`

Parse markdown text into a flat list of section entries.

Fenced code blocks (``` or ~~~, CommonMark rules) are opaque: lines inside
them are appended to the current section's text and are never interpreted
as headings. A block closes on a fence of the same character whose length
is at least the opening length; an unterminated fence extends to the end
of the document.

`parse_markdown_structure(md_text: str) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `md_text` | `str` |  | Full markdown document text. |

Returns: `list[dict]` — Section entries with ``structure``, ``title``, ``level``, ``line_num``, ``text`` and ``token_count`` keys, in document order.

## Function `sections_to_tree`

Convert flat section list to hierarchical tree.

`sections_to_tree(sections: list[dict]) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sections` | `list[dict]` |  |  |

Returns: `list[dict]`

## Function `thin_tree`

Remove nodes below the token threshold.

`thin_tree(tree: list[dict], max_token_threshold: int = 200) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `list[dict]` |  |  |
| `max_token_threshold` | `int` | `200` |  |

Returns: `list[dict]`

## Alias `write_node_id`

Re-exported from [`parrot.knowledge.pageindex.utils.write_node_id`](API-Reference-parrot.knowledge.pageindex.utils).
