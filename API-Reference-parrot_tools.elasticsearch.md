# parrot_tools.elasticsearch

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/elasticsearch.py)

Elasticsearch/OpenSearch Tool for AI-Parrot
Enables AI agents to query Elasticsearch indices, search logs, and extract metrics

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot_tools.abstract.AbstractToolArgsSchema`](ref:parrot_tools.abstract).

## Class `ElasticsearchOperation`

Available Elasticsearch operations

## Class `ElasticsearchTool`

Tool for querying Elasticsearch/OpenSearch indices and analyzing logs.

Capabilities:
- Execute complex searches using Elasticsearch DSL
- Query and analyze logs (especially Logstash-formatted logs)
- Extract metrics from log entries
- Perform aggregations and analytics
- List indices and explore data structure
- Retrieve specific documents

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `host` | `str` | `None` | Elasticsearch host (from ELASTICSEARCH_HOST env var if not provided) |
| `port` | `int` | `None` | Elasticsearch port (from ELASTICSEARCH_PORT env var if not provided) |
| `user` | `str` | `None` | Elasticsearch user (from ELASTICSEARCH_USER env var if not provided) |
| `password` | `str` | `None` | Elasticsearch password (from ELASTICSEARCH_PASSWORD env var if not provided) |
| `protocol` | `str` | `'http'` | Connection protocol (http or https, from ELASTICSEARCH_PROTOCOL env var) |
| `default_index` | `str` | `'logstash-*'` | Default index to query |
| `client_type` | `str` | `'auto'` | Client type ('elasticsearch', 'opensearch', or 'auto') |
| `**kwargs` |  | `{}` | Additional parameters |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `args_schema` | `type[AbstractToolArgsSchema]` |  |

## Class `ElasticsearchToolArgs`

Arguments schema for Elasticsearch operations

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `operation` | `ElasticsearchOperation` |  |
| `index` | `Optional[str]` |  |
| `query` | `Optional[Dict[str, Any]]` |  |
| `query_string` | `Optional[str]` |  |
| `log_level` | `Optional[Literal['DEBUG', 'INFO', 'WARN', 'ERROR', 'FATAL']]` |  |
| `message_filter` | `Optional[str]` |  |
| `start_time` | `Optional[str]` |  |
| `end_time` | `Optional[str]` |  |
| `aggregation` | `Optional[Dict[str, Any]]` |  |
| `metric_field` | `Optional[str]` |  |
| `metric_type` | `Optional[Literal['avg', 'sum', 'min', 'max', 'count', 'percentiles']]` |  |
| `size` | `Optional[int]` |  |
| `sort` | `Optional[List[Dict[str, Any]]]` |  |
| `fields` | `Optional[List[str]]` |  |
| `document_id` | `Optional[str]` |  |
| `group_by` | `Optional[str]` |  |
| `time_interval` | `Optional[str]` |  |

### Method `ElasticsearchToolArgs.parse_time`

Parse time string to timestamp

`parse_time(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `ElasticsearchToolArgs.parse_end_time`

Parse end time string to timestamp

`parse_end_time(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).
