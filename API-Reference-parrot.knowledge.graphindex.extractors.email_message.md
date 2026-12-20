# parrot.knowledge.graphindex.extractors.email_message

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/graphindex/extractors/email_message.py)

Map one MIME message to GraphIndex nodes and edges, with the standard library and no LLM (FEAT-1022).

## Alias `EdgeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.EdgeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Class `EmailExtractor`

Map one MIME message to graph nodes and edges. The input is untrusted.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `loader_extractor` | `Optional[LoaderExtractor]` | `None` | Reads the PDFs. Without it every attachment becomes a single node and no PDF is opened. |
| `max_attachment_bytes` | `int` | `25 * 1024 * 1024` | A larger PDF keeps its node and is not opened. |

### Method `EmailExtractor.extract`

Return the nodes and edges of a message, ready for ``persist_graph``.

Maps headers, body, thread, people and attachments. A broken or missing ``Date`` leaves the email undated; a
broken address is skipped; a failing PDF keeps its attachment node. Each case logs a warning.

`extract(raw: bytes, *, origin: Optional[str] = None) -> tuple[list[UniversalNode], list[UniversalEdge]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw` | `bytes` |  | The message as bytes. |
| `origin` | `Optional[str]` | `None` | Mailbox, folder or feed it came from; stored as an attribute of the email. |

Returns: `tuple[list[UniversalNode], list[UniversalEdge]]` — Tuple of ``(nodes, edges)``; the email is the first node.

Raises:

- `ValueError` — When ``raw`` is empty.

## Alias `LoaderExtractor`

Re-exported from [`parrot.knowledge.graphindex.extractors.loader.LoaderExtractor`](API-Reference-parrot.knowledge.graphindex.extractors.loader).

## Alias `NodeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.NodeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Attribute `logger`

## Alias `strip_html_text`

Re-exported from [`parrot.utils.jsonld_extractors.strip_html_text`](API-Reference-parrot.utils.jsonld_extractors).
