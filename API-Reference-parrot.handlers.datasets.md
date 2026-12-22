# parrot.handlers.datasets

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/datasets.py)

HTTP handler for managing user's DatasetManager.

Provides REST endpoints for dataset operations:
- GET    /api/v1/agents/datasets/{agent_id}              - List datasets
- PATCH  /api/v1/agents/datasets/{agent_id}              - Activate/deactivate dataset
- PUT    /api/v1/agents/datasets/{agent_id}              - Upload Excel/CSV file
- POST   /api/v1/agents/datasets/{agent_id}              - Add SQL query or query slug
- DELETE /api/v1/agents/datasets/{agent_id}              - Delete dataset
- GET    /api/v1/agents/datasets/{agent_id}/{dataset_id} - Describe a single dataset

## Alias `CONTEXT_NAME_PATTERN`

Re-exported from [`parrot.tools.dataset_manager.config.CONTEXT_NAME_PATTERN`](API-Reference-parrot.tools.dataset_manager.config).

## Alias `DatasetAction`

Re-exported from [`parrot.models.datasets.DatasetAction`](API-Reference-parrot.models.datasets).

## Alias `DatasetDeleteResponse`

Re-exported from [`parrot.models.datasets.DatasetDeleteResponse`](API-Reference-parrot.models.datasets).

## Alias `DatasetEntry`

Re-exported from [`parrot.tools.dataset_manager.DatasetEntry`](API-Reference-parrot.tools.dataset_manager).

## Alias `DatasetListResponse`

Re-exported from [`parrot.models.datasets.DatasetListResponse`](API-Reference-parrot.models.datasets).

## Alias `DatasetManager`

Re-exported from [`parrot.tools.dataset_manager.DatasetManager`](API-Reference-parrot.tools.dataset_manager).

## Class `DatasetManagerHandler`

HTTP handler for managing a user's DatasetManager via REST API.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `user_objects_handler` | `UserObjectsHandler` | Lazy-initialized UserObjectsHandler instance. |

### Method `DatasetManagerHandler.get`

List all datasets or describe a single dataset.

`get() -> web.Response`

Returns: `web.Response` — DatasetListResponse with dataset information, or single Dataset metadata.

### Method `DatasetManagerHandler.patch`

Activate or deactivate a dataset.

Body: DatasetPatchRequest

`patch() -> web.Response`

Returns: `web.Response`

### Method `DatasetManagerHandler.put`

Upload an Excel/CSV file as a new dataset.

Accepts multipart/form-data with:
    file: The file to upload
    name: Optional dataset name (defaults to filename without extension)

`put() -> web.Response`

Returns: `web.Response`

### Method `DatasetManagerHandler.post`

Add a dataset from query/sql/datasource configuration.

Body: DatasetQueryRequest

`post() -> web.Response`

Returns: `web.Response`

### Method `DatasetManagerHandler.delete`

Delete a dataset from the DatasetManager.

`delete() -> web.Response`

Returns: `web.Response`

## Alias `DatasetPatchRequest`

Re-exported from [`parrot.models.datasets.DatasetPatchRequest`](API-Reference-parrot.models.datasets).

## Alias `DatasetPolicyError`

Re-exported from [`parrot.handlers.dataset_policy.DatasetPolicyError`](API-Reference-parrot.handlers.dataset_policy).

## Alias `DatasetQueryRequest`

Re-exported from [`parrot.models.datasets.DatasetQueryRequest`](API-Reference-parrot.models.datasets).

## Alias `DatasetUploadResponse`

Re-exported from [`parrot.models.datasets.DatasetUploadResponse`](API-Reference-parrot.models.datasets).

## Attribute `MAX_FILE_SIZE`

## Alias `POLICY_ERROR_MESSAGE`

Re-exported from [`parrot.handlers.dataset_policy.POLICY_ERROR_MESSAGE`](API-Reference-parrot.handlers.dataset_policy).

## Alias `UnknownDatasetContextError`

Re-exported from [`parrot.handlers.user_objects.UnknownDatasetContextError`](API-Reference-parrot.handlers.user_objects).

## Alias `UserObjectsHandler`

Re-exported from [`parrot.handlers.user_objects.UserObjectsHandler`](API-Reference-parrot.handlers.user_objects).

## Alias `filter_datasets_for_request`

Re-exported from [`parrot.handlers.dataset_policy.filter_datasets_for_request`](API-Reference-parrot.handlers.dataset_policy).

## Alias `request_scoped_copy`

Re-exported from [`parrot.tools.dataset_manager.sources.request_scoped_copy`](API-Reference-parrot.tools.dataset_manager.sources).
