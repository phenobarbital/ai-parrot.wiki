# parrot_tools.database.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/database/models.py)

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
| `database_type` | `Optional[str]` | `Field(default='postgresql')` |  |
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

## Class `TableMetadata`

Enhanced table metadata for large-scale operations.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `str` |  |  |
| `tablename` | `str` |  |  |
| `table_type` | `str` |  |  |
| `full_name` | `str` |  |  |
| `comment` | `Optional[str]` | `None` |  |
| `columns` | `List[Dict[str, Any]]` | `list()` |  |
| `primary_keys` | `List[str]` | `list()` |  |
| `foreign_keys` | `List[Dict[str, Any]]` | `list()` |  |
| `indexes` | `List[Dict[str, Any]]` | `list()` |  |
| `row_count` | `Optional[int]` | `None` |  |
| `sample_data` | `List[Dict[str, Any]]` | `list()` |  |
| `last_accessed` | `Optional[datetime]` | `None` |  |
| `access_frequency` | `int` | `0` |  |
| `avg_query_time` | `Optional[float]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `str` |  |  |
| `tablename` | `str` |  |  |
| `table_type` | `str` |  |  |
| `full_name` | `str` |  |  |
| `comment` | `Optional[str]` | `None` |  |
| `columns` | `List[Dict[str, Any]]` | `field(default_factory=list)` |  |
| `primary_keys` | `List[str]` | `field(default_factory=list)` |  |
| `foreign_keys` | `List[Dict[str, Any]]` | `field(default_factory=list)` |  |
| `indexes` | `List[Dict[str, Any]]` | `field(default_factory=list)` |  |
| `row_count` | `Optional[int]` | `None` |  |
| `sample_data` | `List[Dict[str, Any]]` | `field(default_factory=list)` |  |
| `last_accessed` | `Optional[datetime]` | `None` |  |
| `access_frequency` | `int` | `0` |  |
| `avg_query_time` | `Optional[float]` | `None` |  |

### Method `TableMetadata.to_yaml_context`

Convert to YAML context optimized for LLM consumption.

`to_yaml_context() -> str`

Returns: `str`
