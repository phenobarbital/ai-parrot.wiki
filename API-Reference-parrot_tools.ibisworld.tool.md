# parrot_tools.ibisworld.tool

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/ibisworld/tool.py)

IBISWorld Tool for AI-Parrot
Search and extract content from IBISWorld industry research articles.

## Class `IBISWorldSearchArgs`

Arguments schema for IBISWorld Search Tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Search query for IBISWorld content |
| `max_results` | `int` | `5` | Maximum number of results to return |
| `extract_content` | `bool` | `True` | If True, extract full article content from each result |
| `include_tables` | `bool` | `True` | If True, include tables and structured data from articles |

## Class `IBISWorldTool`

IBISWorld search and content extraction tool.

Searches within ibisworld.com and extracts industry research content,
including article text, statistics, and tables.
