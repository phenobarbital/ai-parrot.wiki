# parrot.knowledge.wiki.schema.table_metadata

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/schema/table_metadata.py)

Framework-free table-metadata model shared by the schema plane and ``parrot.bots.database``.

Kept free of ``parrot.bots`` / ``parrot.conf`` imports so the wiki CLI import chain stays light.
``parrot.bots.database.models`` re-exports these names, so existing import paths are unchanged.

## Class `Completeness`

Completeness level of a cached TableMetadata entry.

Ordered so ``meta.completeness >= required`` is the canonical check
(higher value = strictly subsumes lower levels).

## Attribute `MetadataSource`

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
| `unique_constraints` | `List[List[str]]` | `list()` |  |
| `last_accessed` | `Optional[datetime]` | `None` |  |
| `access_frequency` | `int` | `0` |  |
| `avg_query_time` | `Optional[float]` | `None` |  |
| `completeness` | `Completeness` | `Completeness.FULL` |  |
| `loaded_at` | `datetime` | `datetime.utcnow()` |  |
| `source` | `MetadataSource` | `'unknown'` |  |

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
| `unique_constraints` | `List[List[str]]` | `field(default_factory=list)` | Each inner list is one UNIQUE constraint's column set (ordered by ordinal_position). |
| `last_accessed` | `Optional[datetime]` | `None` |  |
| `access_frequency` | `int` | `0` |  |
| `avg_query_time` | `Optional[float]` | `None` |  |
| `completeness` | `Completeness` | `field(default=Completeness.FULL)` |  |
| `loaded_at` | `datetime` | `field(default_factory=datetime.utcnow)` |  |
| `source` | `MetadataSource` | `field(default='unknown')` |  |

### Method `TableMetadata.satisfies`

Return True if this entry meets or exceeds *required* completeness.

`satisfies(required: Completeness) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `required` | `Completeness` |  |  |

Returns: `bool`

### Method `TableMetadata.to_yaml_context`

Convert to YAML context optimized for LLM consumption.

`to_yaml_context() -> str`

Returns: `str`

### Method `TableMetadata.to_dict`

Serialize ``TableMetadata`` to a plain dictionary.

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — Dictionary representation suitable for JSON serialization or cache storage.
