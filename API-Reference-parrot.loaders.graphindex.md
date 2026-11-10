# parrot.loaders.graphindex

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/loaders/graphindex.py)

GraphIndexLoader — framework loader over the GraphIndex builder.

This module is the framework-facing adapter for GraphIndex. The graph tree
receives its persistence target through the backend registry while this loader
continues to expose framework ``Document`` objects to callers.

## Alias `AbstractLoader`

Re-exported from [`parrot.loaders.abstract.AbstractLoader`](API-Reference-parrot.loaders.abstract).

## Alias `BuildResult`

Re-exported from [`parrot.knowledge.graphindex.schema.BuildResult`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `Document`

Re-exported from [`parrot.stores.models.Document`](API-Reference-parrot.stores.models).

## Alias `GraphDocument`

Re-exported from [`parrot.knowledge.graphindex.models.GraphDocument`](API-Reference-parrot.knowledge.graphindex.models).

## Alias `GraphIndexBuilder`

Re-exported from [`parrot.knowledge.graphindex.builder.GraphIndexBuilder`](API-Reference-parrot.knowledge.graphindex.builder).

## Alias `GraphIndexEmbedder`

Re-exported from `parrot.knowledge.graphindex.embed.GraphIndexEmbedder`.

## Class `GraphIndexLoader`

Build a GraphIndex graph from a list of files.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Optional[Union[str, Path, List[Union[str, Path]]]]` | `None` | Path, directory, or list of paths to index. |
| `tenant_id` | `str` | `'default'` |  |
| `client` | `Any` | `None` |  |
| `model` | `Optional[str]` | `None` |  |
| `adapter` | `Any` | `None` |  |
| `output_dir` | `Optional[Union[str, Path]]` | `None` |  |
| `embedding_model` | `str` | `'default'` |  |
| `embedding_dim` | `int` | `384` |  |
| `pgvector_dsn` | `Optional[str]` | `None` |  |
| `detect_communities` | `bool` | `False` |  |
| `arango` | `Optional[dict[str, Any]]` | `None` |  |
| `arango_host` | `Optional[str]` | `None` |  |
| `arango_port` | `Optional[int]` | `None` |  |
| `arango_protocol` | `Optional[str]` | `None` |  |
| `arango_user` | `Optional[str]` | `None` |  |
| `arango_password` | `Optional[str]` | `None` |  |
| `arango_database` | `Optional[str]` | `None` |  |
| `storage_dir` | `Optional[Union[str, Path]]` | `None` |  |
| `sqlite_dir` | `Optional[Union[str, Path]]` | `None` |  |
| `backend` | `str \| None` | `None` | Explicit persistence backend; incompatible legacy arguments raise. |
| `persist_enabled` | `bool \| None` | `None` | Set to ``False`` to select the ``null`` backend. |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `extensions` | `List[str]` |  |
| `build_result` | `Optional[BuildResult]` |  |
| `nodes` | `List[UniversalNode]` |  |
| `edges` | `List[UniversalEdge]` |  |
| `graph_store` | `Any` |  |
| `builder` | `Optional[GraphIndexBuilder]` |  |

### Method `GraphIndexLoader.load`

Run the pipeline and return one document per graph node.

`load(source: Optional[Any] = None, split_documents: bool = False, **kwargs: Any) -> List[Document]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Optional[Any]` | `None` |  |
| `split_documents` | `bool` | `False` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `List[Document]`

### Method `GraphIndexLoader.build_graph`

Run the GraphIndex pipeline and expose its resulting artifacts.

`build_graph(source: Optional[Any] = None) -> BuildResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Optional[Any]` | `None` |  |

Returns: `BuildResult`

## Alias `SourceConfig`

Re-exported from [`parrot.knowledge.graphindex.schema.SourceConfig`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `build_graphindex_ontology`

Re-exported from [`parrot.knowledge.graphindex.meta_ontology.build_graphindex_ontology`](API-Reference-parrot.knowledge.graphindex.meta_ontology).

## Function `capture_persistence`

Wrap ``inner`` so every public method it exposes is forwarded.

Protocol ``isinstance`` checks (``IncrementalPersistence``,
``EmbeddingPersistence``, ...) look methods up on the type, so forwarders
are generated on a per-inner subclass rather than via ``__getattr__``.

`capture_persistence(inner: Any) -> _CapturingPersistence`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `inner` | `Any` |  |  |

Returns: `_CapturingPersistence`

## Alias `create_graph_persistence`

Re-exported from [`parrot.knowledge.graphindex.backends.create_graph_persistence`](API-Reference-parrot.knowledge.graphindex.backends).

## Alias `create_ontology_graph_store`

Re-exported from [`parrot.knowledge.ontology.contracts.create_ontology_graph_store`](API-Reference-parrot.knowledge.ontology.contracts).

## Function `from_graph_document`

Convert a GraphIndex document to a framework document.

`from_graph_document(doc: GraphDocument) -> Document`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc` | `GraphDocument` |  |  |

Returns: `Document`

## Alias `resolve_setting`

Re-exported from [`parrot.knowledge.wiki.project.resolve_setting`](API-Reference-parrot.knowledge.wiki.project).

## Function `to_graph_document`

Convert a framework document to a GraphIndex document.

`to_graph_document(doc: Document) -> GraphDocument`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc` | `Document` |  |  |

Returns: `GraphDocument`
