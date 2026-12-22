# parrot.tools.sources

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/tools/sources.py)

Per-turn collection of tool ``source_documents``.

Contract (owner request 2026-12-14, brief ``tool-source-documents``):

- A retrieval tool returns ``ToolResult.metadata["source_documents"]``, a
  list of :meth:`parrot.models.responses.SourceDocument.to_dict` dicts.
- ``source_documents`` is what the model **read**, not what it cited. A tool
  that returns only titles or summaries (``search``, ``outline``,
  ``list_documents``) adds none.
- Granularity: one source per document and page, or per document and
  section when the document has no pages.
- Merge order: vector store first, then tools in the order their results
  arrive, without duplicates.
- ``return_sources=False`` removes the tool sources too.
- Failed calls add nothing: the collection point in
  :meth:`parrot.tools.manager.ToolManager.execute_tool` is only reached on
  success.
- The model sees no difference: results, prompts and tool schemas stay the
  same.

Deduplication note: :func:`merge_source_documents` treats two entries as the same
when ``(parent_document_id or source or filename, chunk_id, page_number,
chunk_index)`` are equal, while :func:`source_documents_from_results` dedupes the
chunks of one search on ``filename#chunk_index``. A producer whose sources must
collapse with the vector-store copies of the same passage (as
``VectorStoreSearchTool`` does by calling the same conversion) has to fill those
four fields the same way; a new producer (for example GraphIndex) should either do
so or align the two rules.

This module must not import ``parrot.bots`` or ``parrot.clients`` (import
cycle with ``tools/manager.py``).

## Attribute `SOURCE_DOCUMENTS_KEY`

## Alias `SourceDocument`

Re-exported from [`parrot.models.responses.SourceDocument`](API-Reference-parrot.models.responses).

## Function `bind_tool_sources`

Bind a fresh collector list to the current turn.

`bind_tool_sources() -> Tuple[List[Dict[str, Any]], Token]`

Returns: `Tuple[List[Dict[str, Any]], Token]` — The new list (callers build the response from this local list, never from the ContextVar) and the token to pass to func:`reset_tool_sources`.

## Function `merge_source_documents`

Concatenate source groups in order and drop duplicates.

Entries may be dicts or ``SourceDocument`` objects and are returned as
they came. The first occurrence of an identity wins.

`merge_source_documents(*groups: Any) -> List[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*groups` | `Any` | `()` |  |

Returns: `List[Any]`

## Function `record_tool_sources`

Append the ``source_documents`` dicts of one tool result to the turn.

Does nothing when no turn is bound, when the key is missing or when the
value is not a list; entries that are not dicts are ignored. Never
raises.

`record_tool_sources(metadata: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metadata` | `Any` |  |  |

## Function `reset_tool_sources`

Restore the collector that was bound before :func:`bind_tool_sources`.

`reset_tool_sources(token: Token) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `Token` |  |  |

## Function `source_documents_from_results`

Build one :class:`SourceDocument` per distinct chunk of a search.

Shared conversion used by ``AbstractBot._extract_sources_documents``
(vector context before the model runs) and by retrieval tools such as
``VectorStoreSearchTool`` (sources attached to the tool result). It
skips results without metadata and drops repeats by
``filename#chunk_index``.

`source_documents_from_results(search_results: List[Any]) -> List[SourceDocument]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `search_results` | `List[Any]` |  | List of ``SearchResult`` objects from a vector store search. |

Returns: `List[SourceDocument]` — List of :class:`SourceDocument` objects with full metadata.
