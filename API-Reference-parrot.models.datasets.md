# parrot.models.datasets

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/models/datasets.py)

Pydantic models for DatasetManager HTTP operations.

These models define request/response schemas for the DatasetManagerHandler
endpoints that manage session-scoped DatasetManager instances.

## Class `DatasetAction`

Actions that can be performed on a dataset.

## Class `DatasetDeleteResponse`

Response model for DELETE /datasets/{agent_id}.

Returned after successfully deleting a dataset.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Name of deleted dataset |
| `message` | `str` | `'Dataset deleted successfully'` |  |

## Class `DatasetErrorResponse`

Error response model for dataset operations.

Used for all error responses from dataset endpoints.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `error` | `str` |  | Error message |
| `detail` | `Optional[str]` |  | Additional error details |

## Class `DatasetListResponse`

Response model for GET /datasets/{agent_id}.

Returns metadata about all datasets in the user's DatasetManager.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `datasets` | `list[dict]` |  | List of DatasetInfo dictionaries |
| `total` | `int` |  | Total number of datasets |
| `active_count` | `int` |  | Number of active datasets |

## Class `DatasetPatchRequest`

Request model for PATCH /datasets/{agent_id}.

Used to activate or deactivate a dataset in the user's DatasetManager.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset_name` | `str` |  | Name of the dataset to modify |
| `action` | `DatasetAction` |  | Action to perform |

## Class `DatasetQueryRequest`

Request model for POST /datasets/{agent_id} (add query).

Used to add a new dataset based on a SQL query or a predefined query slug.
Exactly one of `query` or `query_slug` must be provided.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Dataset name/identifier |
| `query` | `Optional[str]` |  | Raw SQL query |
| `query_slug` | `Optional[str]` |  | Query slug from QuerySource |
| `description` | `Optional[str]` | `''` | Dataset description |
| `datasource` | `Optional[dict]` | `None` | Datasource configuration. Supported types: dataframe, query_slug, sql, table, airtable, smartsheet |

### Method `DatasetQueryRequest.validate_query_source`

Ensure exactly one of query, query_slug, or datasource is provided.

`validate_query_source() -> None`

Raises:

- `ValueError` — If none of the query sources are provided, if both query
and query_slug are provided, or if datasource is provided without
a valid ``type`` field.

## Class `DatasetUploadResponse`

Response model for PUT /datasets/{agent_id}.

Returned after successfully uploading a file (Excel, CSV) as a dataset.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Dataset name assigned |
| `rows` | `int` |  | Number of rows in the uploaded dataset |
| `columns` | `int` |  | Number of columns |
| `columns_list` | `list[str]` |  | List of column names |
| `message` | `str` | `'Dataset uploaded successfully'` |  |
