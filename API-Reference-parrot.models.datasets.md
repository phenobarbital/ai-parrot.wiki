# parrot.models.datasets

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/models/datasets.py)

Pydantic models for DatasetManager HTTP operations.

These models define request/response schemas for the DatasetManagerHandler
endpoints that manage session-scoped DatasetManager instances.

## Class `DatasetAction`

Actions that can be performed on a dataset.

## Class `DatasetContextRequest`

Body of the dataset-context branch of PATCH /api/v1/agents/chat/{agent_id} (FEAT-949).

Built only from the ``dataset_context`` and ``query_slugs`` keys of the request body.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset_context` | `Optional[str]` | `None` | Context to activate; null clears it |
| `query_slugs` | `list[ExtraQuerySlug]` |  | Query slugs added to the active catalog |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `clears_context` | `bool` | Return true when ``dataset_context`` was sent explicitly as null. |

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

## Class `ExtraQuerySlug`

One client-supplied query slug to add to the active dataset catalog (FEAT-949).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `slug` | `str` |  | QuerySource slug |
| `name` | `Optional[str]` | `None` | Dataset name; defaults to the slug |
| `description` | `Optional[str]` | `None` | Dataset description |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `dataset_name` | `str` | Return ``name`` when given, otherwise the slug as a valid identifier. |
