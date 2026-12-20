# parrot.bots.database.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/database/models.py)

## Alias `Completeness`

Re-exported from [`parrot.knowledge.wiki.schema.table_metadata.Completeness`](API-Reference-parrot.knowledge.wiki.schema.table_metadata).

## Class `DatabaseResponse`

Component-based database response.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `Optional[str]` | `None` |  |
| `data` | `Optional[Union[List[Dict], pd.DataFrame]]` | `None` |  |
| `execution_plan` | `Optional[str]` | `None` |  |
| `documentation` | `Optional[str]` | `None` |  |
| `examples` | `Optional[List[str]]` | `None` |  |
| `performance_metrics` | `Optional[Dict[str, Any]]` | `None` |  |
| `schema_context` | `Optional[str]` | `None` |  |
| `optimization_tips` | `Optional[List[str]]` | `None` |  |
| `sample_data` | `Optional[List[Dict]]` | `None` |  |
| `is_documentation` | `bool` | `False` |  |
| `row_count` | `int` | `0` |  |
| `execution_time_ms` | `float` | `0.0` |  |
| `components_included` | `OutputComponent` | `OutputComponent.NONE` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `Optional[str]` | `None` |  |
| `data` | `Optional[Union[List[Dict], pd.DataFrame]]` | `None` |  |
| `execution_plan` | `Optional[str]` | `None` |  |
| `documentation` | `Optional[str]` | `None` |  |
| `examples` | `Optional[List[str]]` | `None` |  |
| `performance_metrics` | `Optional[Dict[str, Any]]` | `None` |  |
| `schema_context` | `Optional[str]` | `None` |  |
| `optimization_tips` | `Optional[List[str]]` | `None` |  |
| `sample_data` | `Optional[List[Dict]]` | `None` |  |
| `is_documentation` | `bool` | `False` |  |
| `row_count` | `int` | `0` |  |
| `execution_time_ms` | `float` | `0.0` |  |
| `components_included` | `OutputComponent` | `OutputComponent.NONE` |  |

### Method `DatabaseResponse.to_markdown`

Convert response to markdown format.

`to_markdown() -> str`

Returns: `str`

### Method `DatabaseResponse.to_json`

Convert DatabaseResponse to JSON format.

`to_json() -> str`

Returns: `str`

### Method `DatabaseResponse.to_dict`

Convert to dictionary format for programmatic access.

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `DatabaseResponse.has_component`

Check if response includes a specific component.

`has_component(component: OutputComponent) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `OutputComponent` |  |  |

Returns: `bool`

### Method `DatabaseResponse.get_data_summary`

Get summary information about the data.

`get_data_summary() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Attribute `INTENT_COMPONENT_MAPPING`

Type: `Dict[QueryIntent, OutputComponent]`

## Alias `MetadataSource`

Re-exported from [`parrot.knowledge.wiki.schema.table_metadata.MetadataSource`](API-Reference-parrot.knowledge.wiki.schema.table_metadata).

## Class `OutputComponent`

Flags for different response components - allows combinations.

## Class `OutputFormat`

Defines the desired format of the response.

## Alias `PandasTable`

Re-exported from [`parrot.models.tables.PandasTable`](API-Reference-parrot.models.tables).

## Class `QueryDataset`

Result dataset for a single executed query.

Wraps PandasTable with DB-specific metadata so consumers can
distinguish a 'no results' empty table from a non-tabular response.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Optional[PandasTable]` | `None` | Tabular result rows; null for non-tabular responses. |
| `columns` | `List[str]` |  |  |
| `row_count` | `int` | `0` |  |
| `execution_time_ms` | `Optional[float]` | `None` |  |

## Class `QueryExecutionRequest`

Structured input for query execution.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `sql_query` | `str` |  |  |
| `limit` | `Optional[int]` | `1000` |  |
| `timeout` | `int` | `30` |  |
| `explain_analyze` | `bool` | `False` |  |
| `dry_run` | `bool` | `False` |  |
| `schema_name` | `str` |  |  |

## Class `QueryExecutionResponse`

Structured output from query execution.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `success` | `bool` |  |  |
| `data` | `Optional[Any]` | `None` |  |
| `row_count` | `int` | `0` |  |
| `execution_time_ms` | `float` |  |  |
| `columns` | `List[str]` |  |  |
| `query_plan` | `Optional[str]` | `None` |  |
| `error_message` | `Optional[str]` | `None` |  |
| `schema_used` | `str` |  |  |
| `metadata` | `Optional[Dict[str, Any]]` |  |  |

## Class `QueryIntent`

Defines the user's query intents for comprehensive database operations.

## Class `QueryResponse`

Structured LLM output for DatabaseAgent.ask().

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `explanation` | `str` |  | Human-readable summary of the query and its result. |
| `query` | `Optional[str]` | `None` | The SQL/DSL the agent generated and executed. |
| `data` | `Optional[QueryDataset]` | `None` | Inline dataset; populated when row_count <= inline_threshold. |
| `data_variable` | `Optional[str]` | `None` | Variable name holding the result DataFrame (for large datasets). |
| `data_variables` | `Optional[List[str]]` | `None` | Multi-dataset variant; list of variable names. |

## Attribute `ROLE_COMPONENT_DEFAULTS`

Type: `Dict[UserRole, OutputComponent]`

## Class `RouteDecision`

Query routing decision for schema-centric operations.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `intent` | `QueryIntent` |  |  |
| `components` | `OutputComponent` |  |  |
| `user_role` | `UserRole` |  |  |
| `primary_schema` | `str` |  |  |
| `allowed_schemas` | `List[str]` |  |  |
| `needs_metadata_discovery` | `bool` | `True` |  |
| `needs_query_generation` | `bool` | `True` |  |
| `needs_execution` | `bool` | `True` |  |
| `needs_plan_analysis` | `bool` | `False` |  |
| `data_limit` | `Optional[int]` | `1000` |  |
| `include_full_data` | `bool` | `False` |  |
| `convert_to_dataframe` | `bool` | `False` |  |
| `execution_options` | `Dict[str, Any]` | `dict()` |  |
| `confidence` | `float` | `0.8` |  |
| `target_database` | `Optional[str]` | `None` |  |
| `role_source` | `str` | `'default'` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `intent` | `QueryIntent` |  |  |
| `components` | `OutputComponent` |  |  |
| `user_role` | `UserRole` |  |  |
| `primary_schema` | `str` |  |  |
| `allowed_schemas` | `List[str]` |  |  |
| `needs_metadata_discovery` | `bool` | `True` |  |
| `needs_query_generation` | `bool` | `True` |  |
| `needs_execution` | `bool` | `True` |  |
| `needs_plan_analysis` | `bool` | `False` |  |
| `data_limit` | `Optional[int]` | `1000` |  |
| `include_full_data` | `bool` | `False` |  |
| `convert_to_dataframe` | `bool` | `False` |  |
| `execution_options` | `Dict[str, Any]` | `field(default_factory=dict)` |  |
| `confidence` | `float` | `0.8` |  |
| `target_database` | `Optional[str]` | `None` |  |
| `role_source` | `str` | `'default'` |  |

## Class `SchemaMetadata`

Metadata for a single schema (client).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `database_name` | `str` |  |  |
| `schema` | `str` |  |  |
| `table_count` | `int` |  |  |
| `view_count` | `int` |  |  |
| `total_rows` | `Optional[int]` | `None` |  |
| `last_analyzed` | `Optional[datetime]` | `None` |  |
| `database_type` | `Optional[str]` | `'postgresql'` |  |
| `tables` | `Dict[str, 'TableMetadata']` | `dict()` |  |
| `views` | `Dict[str, 'TableMetadata']` | `dict()` |  |
| `functions` | `List[Dict[str, Any]]` | `list()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `database_name` | `str` |  |  |
| `schema` | `str` |  |  |
| `table_count` | `int` |  |  |
| `view_count` | `int` |  |  |
| `total_rows` | `Optional[int]` | `None` |  |
| `last_analyzed` | `Optional[datetime]` | `None` |  |
| `database_type` | `Optional[str]` | `'postgresql'` |  |
| `tables` | `Dict[str, 'TableMetadata']` | `field(default_factory=dict)` |  |
| `views` | `Dict[str, 'TableMetadata']` | `field(default_factory=dict)` |  |
| `functions` | `List[Dict[str, Any]]` | `field(default_factory=list)` |  |

### Method `SchemaMetadata.get_all_objects`

Get all tables and views.

`get_all_objects() -> Dict[str, 'TableMetadata']`

Returns: `Dict[str, 'TableMetadata']`

## Alias `TableMetadata`

Re-exported from [`parrot.knowledge.wiki.schema.table_metadata.TableMetadata`](API-Reference-parrot.knowledge.wiki.schema.table_metadata).

## Class `UserRole`

Define user roles with specific output preferences.

## Function `components_from_string`

Parse components from comma-separated string.

`components_from_string(components_str: str) -> OutputComponent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `components_str` | `str` |  |  |

Returns: `OutputComponent`

## Function `customize_components`

Customize output components based on base role.

`customize_components(base_role: UserRole, add: Optional[OutputComponent] = None, remove: Optional[OutputComponent] = None) -> OutputComponent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_role` | `UserRole` |  |  |
| `add` | `Optional[OutputComponent]` | `None` |  |
| `remove` | `Optional[OutputComponent]` | `None` |  |

Returns: `OutputComponent`

## Function `get_default_components`

Get default output components for a user role.

`get_default_components(user_role: UserRole) -> OutputComponent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_role` | `UserRole` |  |  |

Returns: `OutputComponent`
