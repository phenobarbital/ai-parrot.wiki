# parrot.bots.database.toolkits.documentdb

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/bots/database/toolkits/documentdb.py)

DocumentDBToolkit — MongoDB Query Language (MQL) support.

Inherits directly from ``DatabaseToolkit`` since DocumentDB/MongoDB
uses its own query language, not SQL.

## Alias `CatalogAccessDenied`

Re-exported from [`parrot.datacatalog.models.CatalogAccessDenied`](API-Reference-parrot.datacatalog.models).

## Alias `DatabaseToolkit`

Re-exported from [`parrot.bots.database.toolkits.base.DatabaseToolkit`](API-Reference-parrot.bots.database.toolkits.base).

## Class `DocumentDBToolkit`

DocumentDB/MongoDB toolkit with MQL support.

Exposes collection search, MQL query generation/execution, and
collection exploration as LLM-callable tools.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str` |  |  |
| `database_name` | `str` | `'default'` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `exclude_tools` | `tuple[str, ...]` |  |

### Method `DocumentDBToolkit.search_schema`

Search for collections matching the search term.

Denied with :class:`CatalogAccessDenied` unless ``data_catalog`` is
``TRUSTED_INTERNAL``.

`search_schema(search_term: str, schema_name: Optional[str] = None, limit: int = 10) -> List[TableMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `search_term` | `str` |  |  |
| `schema_name` | `Optional[str]` | `None` |  |
| `limit` | `int` | `10` |  |

Returns: `List[TableMetadata]`

### Method `DocumentDBToolkit.execute_query`

Execute a MongoDB query (JSON string).

Denied with :class:`CatalogAccessDenied` unless ``data_catalog`` is
``TRUSTED_INTERNAL``.

`execute_query(query: str, limit: int = 1000, timeout: int = 30) -> QueryExecutionResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `limit` | `int` | `1000` |  |
| `timeout` | `int` | `30` |  |

Returns: `QueryExecutionResponse`

### Method `DocumentDBToolkit.search_collections`

Search for MongoDB/DocumentDB collections matching *search_term*.

Denied with :class:`CatalogAccessDenied` unless ``data_catalog`` is
``TRUSTED_INTERNAL``.

`search_collections(search_term: str, database: Optional[str] = None, limit: int = 10) -> List[TableMetadata]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `search_term` | `str` |  | Pattern to match collection names. |
| `database` | `Optional[str]` | `None` | Restrict to a specific database. |
| `limit` | `int` | `10` | Maximum results. |

Returns: `List[TableMetadata]` — List of ``TableMetadata`` representing collections.

Raises:

- `CatalogAccessDenied` — If ``data_catalog`` is not ``TRUSTED_INTERNAL``.

### Method `DocumentDBToolkit.generate_mql_query`

Generate context for MongoDB query generation.

Denied with :class:`CatalogAccessDenied` unless ``data_catalog`` is
``TRUSTED_INTERNAL``.

`generate_mql_query(natural_language: str, collection: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `natural_language` | `str` |  | User's question. |
| `collection` | `Optional[str]` | `None` | Target collection name. |

Returns: `str` — Context string for MQL generation.

Raises:

- `CatalogAccessDenied` — If ``data_catalog`` is not ``TRUSTED_INTERNAL``.

### Method `DocumentDBToolkit.explore_collection`

Explore a collection's structure by sampling documents.

Denied with :class:`CatalogAccessDenied` unless ``data_catalog`` is
``TRUSTED_INTERNAL``.

`explore_collection(collection: str, sample_size: int = 5) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  | Collection name. |
| `sample_size` | `int` | `5` | Number of documents to sample. |

Returns: `str` — String describing the collection's field structure.

Raises:

- `CatalogAccessDenied` — If ``data_catalog`` is not ``TRUSTED_INTERNAL``.

## Alias `QueryExecutionResponse`

Re-exported from [`parrot.bots.database.models.QueryExecutionResponse`](API-Reference-parrot.bots.database.models).

## Alias `TableMetadata`

Re-exported from [`parrot.bots.database.models.TableMetadata`](API-Reference-parrot.bots.database.models).
