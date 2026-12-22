# parrot.knowledge.bookstore.mcp_server

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/bookstore/mcp_server.py)

Bookstore MCP server entry point (``bookstore mcp``).

Wires the fourteen read-only ``bookstore_*`` tools into a core
:class:`~parrot.mcp.local_server.StdioMCPServer` so Claude Code (and any
MCP client) can research the personal indexed library with first-class
tools — same pattern and stdout-purity discipline as
``parrot.knowledge.wiki.mcp_server``.

Degradation matrix:

- LLM configured (``PARROT_BOOKSTORE_LLM``): full surface — hybrid
  in-book search, validated agentic retrieval and scoped cross-book tree-walks.
- No LLM, ``bm25s`` installed: ``search_book``/``search`` run BM25-only.
- No LLM: ``agentic_retrieve`` remains discoverable and errors explanatorily.
- No LLM, no ``bm25s``: ``search_book``/``search`` also error explanatorily, while
  ``catalog_search`` / ``list_books`` / ``get_card`` / ``get_toc`` /
  ``read_section`` / ``related_books`` / ``communities`` /
  ``get_community`` (the core funnel plus the FEAT-533 graph tools,
  all SQL-only) keep working fully.

## Alias `LibraryLocation`

Re-exported from [`parrot.knowledge.bookstore.config.LibraryLocation`](API-Reference-parrot.knowledge.bookstore.config).

## Alias `StdioMCPServer`

Re-exported from [`parrot.mcp.local_server.StdioMCPServer`](API-Reference-parrot.mcp.local_server).

## Function `create_bookstore_mcp_server`

Build a ``StdioMCPServer`` with the bookstore tools registered.

`create_bookstore_mcp_server(locations: list[LibraryLocation], adapter: Optional[object] = None, lightweight_model: Optional[str] = None) -> StdioMCPServer`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `locations` | `list[LibraryLocation]` |  | Resolved library locations (project first). |
| `adapter` | `Optional[object]` | `None` | Optional PageIndex LLM adapter; ``None`` = degraded. |
| `lightweight_model` | `Optional[str]` | `None` | Optional cheap model id (same provider as the adapter's client). |

Returns: `StdioMCPServer` — The configured, not-yet-started stdio server.

## Function `main`

Entry point for ``bookstore mcp`` — logs to stderr only.

stdout is reserved for the JSON-RPC channel.

`main() -> None`

## Alias `resolve_locations`

Re-exported from [`parrot.knowledge.bookstore.config.resolve_locations`](API-Reference-parrot.knowledge.bookstore.config).
