# parrot_tools.navigator

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/navigator/__init__.py)

Navigator Toolkit for AI-Parrot.

Manages Programs, Modules, Dashboards and Widgets
for the Navigator platform via an AI agent.

Uses PageIndex (vectorless, LLM-driven RAG) for widget documentation:
- Layer 1: Tree context in system prompt (compact node summaries)
- Layer 2: search_widget_docs() for detailed retrieval per query
- Layer 3: get_widget_schema() for exact DB lookups

## Alias `NavigatorToolkit`

Re-exported from [`parrot_tools.navigator.toolkit.NavigatorToolkit`](API-Reference-parrot_tools.navigator.toolkit).
