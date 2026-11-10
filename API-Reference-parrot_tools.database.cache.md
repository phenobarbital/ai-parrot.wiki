# parrot_tools.database.cache

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-tools/src/parrot_tools/database/cache.py)

## Alias `SchemaMetadata`

Re-exported from [`parrot_tools.database.models.SchemaMetadata`](API-Reference-parrot_tools.database.models).

## Class `SchemaMetadataCache`

Two-tier caching: LRU (hot data) + Optional Vector Store (cold/searchable data).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `vector_store` | `Optional[AbstractStore]` | `None` |  |
| `lru_maxsize` | `int` | `500` |  |
| `lru_ttl` | `int` | `1800` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `schema_cache` | `Dict[str, SchemaMetadata]` |  |
| `table_access_stats` | `Dict[str, int]` |  |

### Method `SchemaMetadataCache.get_table_metadata`

Get table metadata with access tracking.

`get_table_metadata(schema_name: str, table_name: str) -> Optional[TableMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_name` | `str` |  |  |
| `table_name` | `str` |  |  |

Returns: `Optional[TableMetadata]`

### Method `SchemaMetadataCache.store_table_metadata`

Store table metadata in available cache tiers.

`store_table_metadata(metadata: TableMetadata)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metadata` | `TableMetadata` |  |  |

### Method `SchemaMetadataCache.search_similar_tables`

Search for similar tables within allowed schemas.

`search_similar_tables(schema_names: List[str], query: str, limit: int = 5) -> List[TableMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_names` | `List[str]` |  |  |
| `query` | `str` |  |  |
| `limit` | `int` | `5` |  |

Returns: `List[TableMetadata]`

### Method `SchemaMetadataCache.get_schema_overview`

Get complete schema overview.

`get_schema_overview(schema_name: str) -> Optional[SchemaMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_name` | `str` |  |  |

Returns: `Optional[SchemaMetadata]`

### Method `SchemaMetadataCache.get_hot_tables`

Get most frequently accessed tables across allowed schemas.

`get_hot_tables(schema_names: List[str], limit: int = 10) -> List[tuple[str, str, int]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_names` | `List[str]` |  |  |
| `limit` | `int` | `10` |  |

Returns: `List[tuple[str, str, int]]`

## Alias `TableMetadata`

Re-exported from [`parrot_tools.database.models.TableMetadata`](API-Reference-parrot_tools.database.models).
