# parrot.knowledge.graphindex.extractors.llm

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/graphindex/extractors/llm.py)

LLM-typed knowledge extraction into the graph (schema-constrained).

Replaces a classical NER/relation pipeline with one structured-output
call: the Pydantic schema is the only "training data". Extracted
entities are deduplicated against the existing graph (exact, alias, and
fuzzy title matching), merges are additive and inspectable (canonical
nodes keep aliases + a merge rationale), and everything lands in ONE
audited, revertible commit attributed to the extracting agent/run.

The other extractors in this package are structural (tree-sitter, file
headings); this one turns free text — conversation notes, documents,
decisions — into typed nodes and edges.

## Alias `CommitReceipt`

Re-exported from [`parrot.knowledge.graphindex.schema.CommitReceipt`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `EdgeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.EdgeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Class `ExtractedEntity`

A typed entity extracted from free text.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `kind` | `str` | `'concept'` |  |
| `summary` | `str` | `''` |  |
| `aliases` | `list[str]` |  |  |
| `confidence` | `float` | `0.8` |  |

## Class `ExtractedGraph`

The structured-output contract for one extraction call.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entities` | `list[ExtractedEntity]` |  |  |
| `relations` | `list[ExtractedRelation]` |  |  |

## Class `ExtractedRelation`

A typed relation between two extracted entities.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  |  |
| `target` | `str` |  |  |
| `kind` | `str` | `'references'` |  |
| `rationale` | `str` | `''` |  |
| `confidence` | `float` | `0.8` |  |

## Class `ExtractionPublishResult`

Outcome of :meth:`LLMGraphExtractor.extract_and_publish`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `receipt` | `CommitReceipt` |  |  |
| `extracted` | `ExtractedGraph` |  |  |
| `update` | `GraphUpdate` |  |  |

## Alias `GraphPublisher`

Re-exported from [`parrot.knowledge.graphindex.publish.GraphPublisher`](API-Reference-parrot.knowledge.graphindex.publish).

## Alias `GraphUpdate`

Re-exported from [`parrot.knowledge.graphindex.schema.GraphUpdate`](API-Reference-parrot.knowledge.graphindex.schema).

## Class `LLMGraphExtractor`

Extract typed knowledge from text and publish it durably.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `Any` |  | An ``AbstractClient`` (uses its provider-native structured output via ``invoke(output_type=...)``). |
| `publisher` | `Optional[GraphPublisher]` | `None` | Optional :class:`GraphPublisher`; required for :meth:`extract_and_publish`. |

### Method `LLMGraphExtractor.extract`

Run the schema-constrained extraction call.

`extract(text: str) -> ExtractedGraph`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Free text to extract from. |

Returns: `ExtractedGraph` — The parsed :class:`ExtractedGraph`.

### Method `LLMGraphExtractor.extract_and_publish`

Extract, dedup against the existing graph, and commit.

Matched entities are merged ADDITIVELY: the canonical node keeps
its identity and gains the new surface forms in
``domain_tags['aliases']`` plus a ``merge_rationale`` entry — no
node is ever destroyed by extraction, and the whole batch is one
revertible commit.

`extract_and_publish(text: str, source_uri: str, agent_id: str = 'agent', run_id: Optional[str] = None) -> tuple[CommitReceipt, ExtractedGraph]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Free text to extract from. |
| `source_uri` | `str` |  | Citation URI for the extracted knowledge. |
| `agent_id` | `str` | `'agent'` | Agent identity for attribution. |
| `run_id` | `Optional[str]` | `None` | Optional run/session id for lineage. |

Returns: `tuple[CommitReceipt, ExtractedGraph]` — class:`ExtractionPublishResult` with the commit receipt, the raw extraction, and the committed update.

Raises:

- `RuntimeError` — When no publisher is configured.

## Alias `NodeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.NodeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `Provenance`

Re-exported from [`parrot.knowledge.graphindex.schema.Provenance`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Attribute `logger`
