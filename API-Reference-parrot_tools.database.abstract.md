# parrot_tools.database.abstract

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/database/abstract.py)

## Class `AbstractSchemaManagerTool`

Abstract base for database-specific schema management tools.

Handles all schema-related operations:
- Schema analysis and metadata extraction
- Schema search and discovery
- Metadata caching and retrieval

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `allowed_schemas` | `List[str]` |  |  |
| `engine` | `AsyncEngine` | `None` |  |
| `metadata_cache` | `SchemaMetadataCache` | `None` |  |
| `vector_store` | `Optional[AbstractStore]` | `None` |  |
| `dsn` | `Optional[str]` | `None` |  |
| `database_type` | `str` | `'postgresql'` |  |
| `session_maker` | `Optional[sessionmaker]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `engine` | `Optional[AsyncEngine]` |  |

### Method `AbstractSchemaManagerTool.analyze_all_schemas`

Analyze all allowed schemas and populate metadata cache.
Returns dict of schema_name -> table_count.

`analyze_all_schemas() -> Dict[str, int]`

Returns: `Dict[str, int]`

### Method `AbstractSchemaManagerTool.analyze_schema`

Analyze individual schema and return table count.
Must be implemented by database-specific subclasses.

`analyze_schema(schema_name: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_name` | `str` |  |  |

Returns: `int`

### Method `AbstractSchemaManagerTool.analyze_table`

Analyze individual table metadata.
Must be implemented by database-specific subclasses.

`analyze_table(session: AsyncSession, schema_name: str, table_name: str, table_type: str, comment: Optional[str]) -> TableMetadata`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `AsyncSession` |  |  |
| `schema_name` | `str` |  |  |
| `table_name` | `str` |  |  |
| `table_type` | `str` |  |  |
| `comment` | `Optional[str]` |  |  |

Returns: `TableMetadata`

### Method `AbstractSchemaManagerTool.search_schema`

Search database schema - returns raw TableMetadata for agent use.

`search_schema(search_term: str, search_type: str = 'all', limit: int = 10) -> List[TableMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `search_term` | `str` |  |  |
| `search_type` | `str` | `'all'` |  |
| `limit` | `int` | `10` |  |

Returns: `List[TableMetadata]`

### Method `AbstractSchemaManagerTool.get_table_details`

Get detailed metadata for a specific table.

`get_table_details(schema: str, tablename: str) -> Optional[TableMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `str` |  |  |
| `tablename` | `str` |  |  |

Returns: `Optional[TableMetadata]`

### Method `AbstractSchemaManagerTool.get_schema_overview`

Get overview of a specific schema.

`get_schema_overview(schema_name: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_name` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `AbstractSchemaManagerTool.get_allowed_schemas`

Get the list of schemas this tool can search.

`get_allowed_schemas() -> List[str]`

Returns: `List[str]`

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot_tools.abstract.AbstractToolArgsSchema`](ref:parrot_tools.abstract).

## Alias `SchemaMetadataCache`

Re-exported from [`parrot_tools.database.cache.SchemaMetadataCache`](ref:parrot_tools.database.cache).

## Class `SchemaSearchArgs`

Arguments for schema search tool.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `search_term` | `str` |  |
| `schema_name` | `Optional[str]` |  |
| `table_name` | `Optional[str]` |  |
| `search_type` | `str` |  |
| `limit` | `int` |  |

## Alias `TableMetadata`

Re-exported from [`parrot_tools.database.models.TableMetadata`](ref:parrot_tools.database.models).

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).
