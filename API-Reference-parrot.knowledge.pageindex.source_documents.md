# parrot.knowledge.pageindex.source_documents

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/pageindex/source_documents.py)

Build ``source_documents`` entries for PageIndex retrieval tools.

One source per document and page, or per document and section when the
document has no pages. Entries are :meth:`SourceDocument.to_dict` dicts
with ``source_type == "pageindex"``; the model never sees them — they
travel in ``ToolResult.metadata`` only.

## Alias `DocumentRevision`

Re-exported from [`parrot.knowledge.pageindex.segments.DocumentRevision`](API-Reference-parrot.knowledge.pageindex.segments).

## Attribute `SOURCE_TYPE`

## Alias `SegmentAddress`

Re-exported from [`parrot.knowledge.pageindex.segments.SegmentAddress`](API-Reference-parrot.knowledge.pageindex.segments).

## Alias `SourceDocument`

Re-exported from [`parrot.models.responses.SourceDocument`](API-Reference-parrot.models.responses).

## Function `sources_from_ledger_entries`

One source per page (or per section) of what an agentic loop read.

`sources_from_ledger_entries(entries: List[Dict[str, Any]], revisions: Dict[Any, Optional[DocumentRevision]], *, tree_name: Optional[str] = None) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entries` | `List[Dict[str, Any]]` |  | Dumped ``LedgerEntry`` dicts (``doc_id``, ``revision``, ``seq``) — what the loop read, never its candidates. |
| `revisions` | `Dict[Any, Optional[DocumentRevision]]` |  | ``(doc_id, revision) -> DocumentRevision \| None`` lookups. |
| `tree_name` | `Optional[str]` | `None` | Tree the retrieval ran on. |

Returns: `List[Dict[str, Any]]` — List of ``SourceDocument`` dicts in ledger order.

## Function `sources_from_nodes`

One source per node whose text ``retrieve`` returned.

`sources_from_nodes(nodes: List[Dict[str, Any]], revisions: Dict[Any, Optional[DocumentRevision]], *, tree_name: Optional[str] = None) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `List[Dict[str, Any]]` |  | Tree node dicts (``node_id``, ``title``, ``start_index``, ``end_index``, ``doc_id``, ``revision``) in answer order. |
| `revisions` | `Dict[Any, Optional[DocumentRevision]]` |  | ``(doc_id, revision) -> DocumentRevision \| None`` lookups. |
| `tree_name` | `Optional[str]` | `None` | Tree the retrieval ran on. |

Returns: `List[Dict[str, Any]]` — List of ``SourceDocument`` dicts, one per node, in the same order.

## Function `sources_from_read_result`

One source per page (or per section) of the segments a read returned.

`sources_from_read_result(result: Dict[str, Any], revision: Optional[DocumentRevision]) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Dict[str, Any]` |  | A dumped ``ReadResult`` (``read_pages`` / ``read_segments``). |
| `revision` | `Optional[DocumentRevision]` |  | The revision the segments came from, or ``None`` when the revision file no longer exists — sources then carry the ``doc_id`` as file name and no path. |

Returns: `List[Dict[str, Any]]` — List of ``SourceDocument`` dicts in first-read order.
