# parrot.knowledge.pageindex.ebook

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/pageindex/ebook.py)

Convert source ebook relationships to a tree without Markdown inference.

## Alias `EbookSection`

Re-exported from [`parrot.loaders.ebook.EbookSection`](API-Reference-parrot.loaders.ebook).

## Function `ebook_tree`

Validate relationships before building an exact source navigation tree.

`ebook_tree(sections: list[EbookSection]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sections` | `list[EbookSection]` |  |  |

Returns: `dict[str, Any]`
