# parrot.interfaces.documentdb

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/interfaces/documentdb.py)

DocumentDB Interface.

Provides an async interface for managing DocumentDB/MongoDB connections
using the asyncdb library with Motor driver.

Features:
- Async-first design with proper connection management
- Fire-and-forget background saves with automatic retry
- Failed writes queue for inspection and manual retry
- Streaming iteration for large datasets
- Chunked reading for batch processing
- Async context manager support for clean resource handling

## Class `DocumentDb`

Interface for managing DocumentDB connections using asyncdb "documentdb" driver.

This class provides a high-level async interface for common DocumentDB operations
including reads, writes, streaming, and background fire-and-forget saves with
automatic retry on failure.

The class supports async context manager protocol for clean resource management:

    async with DocumentDb() as db:
        await db.write("my_collection", {"key": "value"})

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_retries` | `int` | `DEFAULT_MAX_RETRIES` | Maximum number of retry attempts for failed writes |
| `failed_writes_limit` | `int` | `DEFAULT_FAILED_WRITES_LIMIT` | Maximum number of failed writes to keep in queue |
| `retry_base_delay` | `float` | `DEFAULT_RETRY_BASE_DELAY` | Base delay for exponential backoff (seconds) |
| `**kwargs` |  | `{}` | Additional arguments (reserved for future use) |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `db` | `AsyncDB` | Return the AsyncDB driver instance, creating it if necessary. |
| `is_connected` | `bool` | Check if we have an active connection. |
| `failed_writes` | `List[FailedWrite]` | Get a copy of the failed writes queue for inspection. |
| `failed_writes_count` | `int` | Get the count of failed writes awaiting retry. |
| `pending_background_tasks` | `int` | Get the count of currently running background tasks. |

### Method `DocumentDb.documentdb_connect`

Establish connection to DocumentDB.

Calls the driver's connection() directly (not as a context manager)
so that the connection persists across operations.

`documentdb_connect() -> None`

### Method `DocumentDb.documentdb_connection`

Get a context manager for DocumentDB connection.

Returns the underlying driver connection for use in async with statements.
Prefer using the class-level async context manager when possible.

`documentdb_connection()`

### Method `DocumentDb.close`

Close the DocumentDB connection and cleanup resources.

This method:
1. Waits for pending background tasks to complete (with timeout)
2. Closes the database connection
3. Resets internal state

Should be called when done with the database, or use async context manager.

`close() -> None`

### Method `DocumentDb.get_collection`

Return a Motor collection handle from the active connection.

`get_collection(collection_name: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  |  |

### Method `DocumentDb.find_documents`

Query a collection with optional sort/limit using a raw Motor cursor.

`find_documents(collection_name: str, query: dict, sort: Optional[List[tuple]] = None, limit: Optional[int] = None, projection: Optional[dict] = None) -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  |  |
| `query` | `dict` |  |  |
| `sort` | `Optional[List[tuple]]` | `None` |  |
| `limit` | `Optional[int]` | `None` |  |
| `projection` | `Optional[dict]` | `None` |  |

Returns: `List[dict]`

### Method `DocumentDb.update_one`

Update a single document matching the query.

`update_one(collection_name: str, query: dict, update_data: dict, upsert: bool = False) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  |  |
| `query` | `dict` |  |  |
| `update_data` | `dict` |  |  |
| `upsert` | `bool` | `False` |  |

Returns: `Any`

### Method `DocumentDb.delete_many`

Delete all documents matching the query.

`delete_many(collection_name: str, query: dict) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  |  |
| `query` | `dict` |  |  |

Returns: `Any`

### Method `DocumentDb.read`

Read documents from a collection.

`read(collection_name: str, query: Optional[dict] = None, limit: Optional[int] = None, projection: Optional[dict] = None, sort: Optional[List[tuple]] = None, **kwargs) -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  | Name of the collection to query |
| `query` | `Optional[dict]` | `None` | MongoDB query filter (default: {} for all documents) |
| `limit` | `Optional[int]` | `None` | Maximum number of documents to return |
| `projection` | `Optional[dict]` | `None` | Fields to include/exclude in results |
| `sort` | `Optional[List[tuple]]` | `None` | List of (field, direction) tuples for sorting |
| `**kwargs` |  | `{}` | Additional arguments passed to the driver |

Returns: `List[dict]` — List of documents matching the query

Raises:

- `Exception` — On database errors

### Method `DocumentDb.read_one`

Read a single document from a collection.

`read_one(collection_name: str, query: dict, **kwargs) -> Optional[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  | Name of the collection |
| `query` | `dict` |  | MongoDB query filter |
| `**kwargs` |  | `{}` | Additional arguments passed to the driver |

Returns: `Optional[dict]` — The matching document, or None if not found

### Method `DocumentDb.exists`

Check if a document matching the query exists.

`exists(collection_name: str, query: dict) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  | Name of the collection |
| `query` | `dict` |  | MongoDB query filter |

Returns: `bool` — True if at least one matching document exists

### Method `DocumentDb.write`

Write document(s) to a collection.

Automatically detects whether to use insert_one or insert_many
based on the input type.

`write(collection_name: str, data: Union[dict, List[dict]], **kwargs) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  | Name of the target collection |
| `data` | `Union[dict, List[dict]]` |  | Single document (dict) or list of documents |
| `**kwargs` |  | `{}` | Additional arguments passed to the driver |

Returns: `Any` — Insert result from the driver (contains inserted_id(s))

Raises:

- `Exception` — On database errors

### Method `DocumentDb.update`

Update documents matching a query.

`update(collection_name: str, query: dict, update_data: dict, upsert: bool = False, **kwargs) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  | Name of the target collection |
| `query` | `dict` |  | MongoDB query filter to find documents to update |
| `update_data` | `dict` |  | Update operations (should include $set, $inc, etc.) |
| `upsert` | `bool` | `False` | If True, insert a new document if no match found |
| `**kwargs` |  | `{}` | Additional arguments passed to the driver |

Returns: `Any` — Update result from the driver

### Method `DocumentDb.delete`

Delete documents matching a query.

`delete(collection_name: str, query: dict, **kwargs) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  | Name of the target collection |
| `query` | `dict` |  | MongoDB query filter (empty dict would delete all!) |
| `**kwargs` |  | `{}` | Additional arguments passed to the driver |

Returns: `Any` — Delete result from the driver

Raises:

- `ValueError` — If query is empty (safety check)

### Method `DocumentDb.save_background`

Fire-and-forget save operation with automatic retry.

This method returns immediately after scheduling the write operation
as a background task. The actual write happens asynchronously with
automatic retry on failure using exponential backoff.

IMPORTANT: Must be called from within an async context (running event loop).

`save_background(collection_name: str, data: Union[dict, List[dict]], on_success: Optional[Callable[[Any], None]] = None, on_error: Optional[Callable[[Exception], None]] = None) -> asyncio.Task`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  | Name of the target collection |
| `data` | `Union[dict, List[dict]]` |  | Document(s) to save |
| `on_success` | `Optional[Callable[[Any], None]]` | `None` | Optional callback called with result on successful save |
| `on_error` | `Optional[Callable[[Exception], None]]` | `None` | Optional callback called with exception after all retries fail |

Returns: `asyncio.Task` — The asyncio.Task handling the background save

Raises:

- `RuntimeError` — If called outside an async context

### Method `DocumentDb.retry_failed_writes`

Retry all failed writes in the queue.

Attempts to write each failed operation again. Successfully written
items are removed from the queue; still-failing items are re-queued
with incremented retry count (up to 2x max_retries for manual retries).

`retry_failed_writes() -> Dict[str, int]`

Returns: `Dict[str, int]` — Dict with 'successful', 'failed', and 'total' counts

### Method `DocumentDb.clear_failed_writes`

Clear all failed writes from the queue.

Use this to discard failed writes that are no longer relevant.

`clear_failed_writes() -> int`

Returns: `int` — Number of failed writes that were cleared

### Method `DocumentDb.iterate`

Iterate over documents using a cursor (memory-efficient streaming).

This method yields documents one by one without loading the entire
result set into memory, making it suitable for processing large
collections.

`iterate(collection_name: str, query: Optional[dict] = None, batch_size: int = 100, projection: Optional[dict] = None) -> AsyncGenerator[dict, None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  | Name of the collection to iterate |
| `query` | `Optional[dict]` | `None` | MongoDB query filter (default: {} for all documents) |
| `batch_size` | `int` | `100` | Number of documents to fetch per batch from server |
| `projection` | `Optional[dict]` | `None` | Fields to include/exclude |

Returns: `AsyncGenerator[dict, None]`

### Method `DocumentDb.read_chunks`

Yield documents in chunks (batches).

Useful for batch processing where you want to handle multiple
documents at once rather than one at a time.

`read_chunks(collection_name: str, query: Optional[dict] = None, chunk_size: int = 100) -> AsyncGenerator[List[dict], None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  | Name of the collection |
| `query` | `Optional[dict]` | `None` | MongoDB query filter |
| `chunk_size` | `int` | `100` | Number of documents per chunk |

Returns: `AsyncGenerator[List[dict], None]`

### Method `DocumentDb.create_collection`

Explicitly create a collection.

Note: DocumentDB/MongoDB automatically creates collections on first write,
but explicit creation allows setting options and ensuring the collection
exists before use.

`create_collection(collection_name: str, indexes: Optional[List[Union[str, dict]]] = None, **kwargs) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  | Name of the collection to create |
| `indexes` | `Optional[List[Union[str, dict]]]` | `None` | Optional list of indexes to create (see create_indexes) |
| `**kwargs` |  | `{}` | Additional options passed to create_collection |

Returns: `bool` — True if collection was created, False if it already existed

### Method `DocumentDb.create_indexes`

Create indexes on a collection.

`create_indexes(collection_name: str, keys: List[Union[str, tuple, dict]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  | Name of the collection |
| `keys` | `List[Union[str, tuple, dict]]` |  | Index specifications. Can be:   - str: Single field name (ascending index)   - tuple: (field_name, direction) where direction is 1 or -1   - dict: Full index specification with options |

### Method `DocumentDb.create_bucket`

Create a GridFS bucket for storing large files.

GridFS is MongoDB's specification for storing large files by splitting
them into chunks. Each bucket uses two collections: {bucket}.chunks
and {bucket}.files.

`create_bucket(bucket_name: str, **kwargs) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bucket_name` | `str` |  | Name of the bucket (default is 'fs') |
| `**kwargs` |  | `{}` | Additional options for bucket creation |

Returns: `Any` — The GridFS bucket object if creation successful

### Method `DocumentDb.list_collections`

List all collections in the database.

`list_collections() -> List[str]`

Returns: `List[str]` — List of collection names

### Method `DocumentDb.drop_collection`

Drop (delete) a collection.

WARNING: This permanently deletes all documents in the collection!

`drop_collection(collection_name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection_name` | `str` |  | Name of the collection to drop |

Returns: `bool` — True if collection was dropped

## Class `FailedWrite`

Represents a failed write operation for later retry or inspection.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  |  |
| `data` | `Union[dict, List[dict]]` |  |  |
| `error` | `Exception` |  |  |
| `timestamp` | `datetime` | `(lambda: datetime.now(timezone.utc))()` |  |
| `retries` | `int` | `0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `collection` | `str` |  | Name of the target collection |
| `data` | `Union[dict, List[dict]]` |  | The document(s) that failed to write |
| `error` | `Exception` |  | The exception that caused the failure |
| `timestamp` | `datetime` | `field(default_factory=lambda: datetime.now(timezone.utc))` | When the failure occurred (UTC) |
| `retries` | `int` | `0` | Number of retry attempts made |
