# parrot_tools.db

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/db.py)

Unified Database Tool for AI-Parrot

Consolidates schema extraction, knowledge base building, query generation,
validation, and execution into a single, powerful database interface.

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot_tools.abstract.AbstractToolArgsSchema`](ref:parrot_tools.abstract).

## Class `DatabaseFlavor`

Supported database flavors.

## Class `DatabaseTool`

Unified Database Tool that handles the complete database interaction pipeline:

1. Schema Discovery: Extract and cache table schemas from any supported database
2. Knowledge Base Building: Store schema metadata in vector store for RAG
3. Query Generation: Convert natural language to database-specific queries
4. Query Validation: Syntax checking, security validation, cost estimation
5. Query Execution: Safe execution with proper error handling
6. Structured Output: Format results according to specified schemas

This tool consolidates the functionality of SchemaTool, DatabaseQueryTool,
and SQLAgent into a single, cohesive interface.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `knowledge_store` | `Optional[AbstractStore]` | `None` | Vector store for schema metadata and RAG |
| `default_connection_params` | `Optional[Dict[DatabaseFlavor, Dict]]` | `None` | Default connection parameters per database type |
| `enable_query_caching` | `bool` | `True` | Whether to cache query results |
| `llm` | `Optional[Union[AbstractClient, str]]` | `None` | LLM to use for query generation and validation |
| `**kwargs` |  | `{}` |  |

## Class `DatabaseToolArgs`

Arguments for the unified database tool.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `natural_language_query` | `Optional[str]` |  |
| `sql_query` | `Optional[str]` |  |
| `database_flavor` | `DatabaseFlavor` |  |
| `connection_params` | `Optional[Dict[str, Any]]` |  |
| `schema_names` | `List[str]` |  |
| `operation` | `Literal['schema_extract', 'query_generate', 'query_validate', 'query_execute', 'full_pipeline', 'explain_query']` |  |
| `max_rows` | `int` |  |
| `timeout_seconds` | `int` |  |
| `dry_run` | `bool` |  |
| `output_format` | `OutputFormat` |  |
| `structured_output_schema` | `Optional[Dict[str, Any]]` |  |
| `update_knowledge_base` | `bool` |  |
| `cache_duration_hours` | `int` |  |

### Method `DatabaseToolArgs.validate_query_input`

`validate_query_input() -> 'DatabaseToolArgs'`

Returns: `'DatabaseToolArgs'`

## Class `OutputFormat`

Supported output formats.

## Class `QueryType`

Supported query types.

## Class `QueryValidationResult`

Result of query validation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `is_valid` | `bool` |  |  |
| `query_type` | `Optional[QueryType]` |  |  |
| `affected_tables` | `List[str]` |  |  |
| `estimated_cost` | `Optional[float]` |  |  |
| `warnings` | `List[str]` |  |  |
| `errors` | `List[str]` |  |  |
| `security_checks` | `Dict[str, bool]` |  |  |

## Class `SchemaMetadata`

Metadata for a database schema.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_name` | `str` |  |  |
| `tables` | `List[Dict[str, Any]]` |  |  |
| `views` | `List[Dict[str, Any]]` |  |  |
| `functions` | `List[Dict[str, Any]]` |  |  |
| `procedures` | `List[Dict[str, Any]]` |  |  |
| `indexes` | `List[Dict[str, Any]]` |  |  |
| `constraints` | `List[Dict[str, Any]]` |  |  |
| `last_updated` | `datetime` |  |  |
| `database_flavor` | `DatabaseFlavor` |  |  |

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).
