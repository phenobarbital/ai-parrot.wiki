# parrot.bots.database.toolkits.elastic

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/bots/database/toolkits/elastic.py)

ElasticToolkit — Elasticsearch DSL query support.

Inherits directly from ``DatabaseToolkit`` since Elasticsearch uses
its own DSL, not SQL.

## Alias `DatabaseToolkit`

Re-exported from [`parrot.bots.database.toolkits.base.DatabaseToolkit`](API-Reference-parrot.bots.database.toolkits.base).

## Class `ElasticToolkit`

Elasticsearch toolkit with DSL query support.

Exposes index search, DSL query generation/execution, and
aggregation as LLM-callable tools.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str` |  |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `exclude_tools` | `tuple[str, ...]` |  |

### Method `ElasticToolkit.search_schema`

Search for Elasticsearch indices matching the search term.

`search_schema(search_term: str, schema_name: Optional[str] = None, limit: int = 10) -> List[TableMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `search_term` | `str` |  |  |
| `schema_name` | `Optional[str]` | `None` |  |
| `limit` | `int` | `10` |  |

Returns: `List[TableMetadata]`

### Method `ElasticToolkit.execute_query`

Execute an Elasticsearch DSL query (as JSON string).

`execute_query(query: str, limit: int = 1000, timeout: int = 30) -> QueryExecutionResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `limit` | `int` | `1000` |  |
| `timeout` | `int` | `30` |  |

Returns: `QueryExecutionResponse`

### Method `ElasticToolkit.search_indices`

Search for Elasticsearch indices matching *search_term*.

`search_indices(search_term: str, limit: int = 10) -> List[TableMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `search_term` | `str` |  | Pattern to match index names. |
| `limit` | `int` | `10` | Maximum results. |

Returns: `List[TableMetadata]` — List of ``TableMetadata`` representing indices.

### Method `ElasticToolkit.generate_dsl_query`

Generate context for Elasticsearch DSL query generation.

`generate_dsl_query(natural_language: str, index: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `natural_language` | `str` |  | User's question. |
| `index` | `Optional[str]` | `None` | Target index name. |

Returns: `str` — Context string for DSL generation.

### Method `ElasticToolkit.run_aggregation`

Run an Elasticsearch aggregation.

`run_aggregation(index: str, agg_body: str) -> QueryExecutionResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `index` | `str` |  | Target index. |
| `agg_body` | `str` |  | Aggregation JSON body. |

Returns: `QueryExecutionResponse` — ``QueryExecutionResponse`` with aggregation results.

## Alias `QueryExecutionResponse`

Re-exported from [`parrot.bots.database.models.QueryExecutionResponse`](API-Reference-parrot.bots.database.models).

## Alias `TableMetadata`

Re-exported from [`parrot.bots.database.models.TableMetadata`](API-Reference-parrot.bots.database.models).
