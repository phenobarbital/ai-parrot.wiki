# parrot_tools.arxiv_tool

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/arxiv_tool.py)

ArxivTool - Search and retrieve papers from arXiv.org

## Class `ArxivSearchArgsSchema`

Schema for arXiv search arguments.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `query` | `str` |  |
| `max_results` | `int` |  |
| `sort_by` | `str` |  |
| `sort_order` | `str` |  |

## Class `ArxivTool`

Tool for searching academic papers on arXiv.org.

This tool allows searching for papers by keywords, authors, categories, or any combination.
Returns comprehensive paper information including:
- Title
- Authors
- Publication date
- Abstract/Summary
- ArXiv ID
- PDF URL
- Categories

Example queries:
- "machine learning transformers"
- "quantum computing"
- "au:LeCun" (search by author)
- "cat:cs.AI" (search by category)

See https://info.arxiv.org/help/api/user-manual.html for advanced query syntax.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `args_schema` | `Type[BaseModel]` |  |
| `return_direct` | `bool` |  |
