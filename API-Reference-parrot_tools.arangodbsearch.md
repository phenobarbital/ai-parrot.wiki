# parrot_tools.arangodbsearch

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/arangodbsearch.py)

ArangoDB Vector Search Tool for AI-Parrot Framework.

Provides comprehensive search capabilities including:
- Vector similarity search
- Full-text search (BM25)
- Hybrid search (combining vector + text)
- Graph traversal and context enrichment

## Class `ArangoDBSearchTool`

ArangoDB Vector Search Tool.

Provides unified search capabilities across vector, full-text, and graph data.
Supports:
- Semantic vector search
- BM25 full-text search
- Hybrid search combining both approaches
- Graph-enhanced search with relationship context

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `connection_params` | `Optional[Dict[str, Any]]` | `None` | Connection parameters for ArangoDB |
| `default_database` | `str` | `'_system'` | Default database name |
| `default_view` | `Optional[str]` | `None` | Default ArangoSearch view name |
| `default_graph` | `Optional[str]` | `None` | Default graph name for graph operations |
| `embedding_function` | `Optional[callable]` | `None` | Function to generate embeddings from text |
| `**kwargs` |  | `{}` |  |

### Method `ArangoDBSearchTool.close`

Close database connection.

`close()`

## Class `ArangoSearchArgs`

Arguments schema for ArangoDB search operations.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `search_type` | `SearchType` | `SearchType.VECTOR` | Type of search to perform: vector, fulltext, hybrid, or graph_traverse |
| `view_name` | `str` |  | ArangoSearch view name for search operations |
| `collection` | `Optional[str]` | `None` | Collection name (required for vector search) |
| `query_text` | `Optional[str]` | `None` | Text query for full-text or hybrid search |
| `query_vector` | `Optional[List[float]]` | `None` | Query embedding vector for vector or hybrid search |
| `top_k` | `int` | `10` | Number of results to return |
| `score_threshold` | `Optional[float]` | `None` | Minimum score threshold for results |
| `vector_field` | `str` | `'embedding'` | Field name containing embeddings |
| `text_fields` | `Optional[List[str]]` | `None` | Fields to search for full-text queries |
| `analyzer` | `str` | `'text_en'` | Text analyzer for full-text search |
| `text_weight` | `float` | `0.5` | Weight for text score in hybrid search |
| `vector_weight` | `float` | `0.5` | Weight for vector similarity in hybrid search |
| `filter_conditions` | `Optional[List[str]]` | `None` | Additional AQL filter conditions |
| `graph_name` | `Optional[str]` | `None` | Graph name for graph operations |
| `start_vertex` | `Optional[str]` | `None` | Starting vertex for graph traversal |
| `include_graph_context` | `bool` | `False` | Include neighboring nodes in results |
| `max_depth` | `int` | `2` | Maximum depth for graph traversal |
| `relation_types` | `Optional[List[str]]` | `None` | Filter by specific relationship types |

## Class `SearchType`

Supported search types.

## Function `create_arangodb_search_tool`

Factory function to create ArangoDB search tool with embedding support.

`create_arangodb_search_tool(connection_params: Optional[Dict] = None, embedding_model: Optional[str] = None, **kwargs) -> ArangoDBSearchTool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `connection_params` | `Optional[Dict]` | `None` | ArangoDB connection parameters |
| `embedding_model` | `Optional[str]` | `None` | Hugging Face model name for embeddings |
| `**kwargs` |  | `{}` | Additional tool configuration |

Returns: `ArangoDBSearchTool` — Configured ArangoDBSearchTool instance
