# parrot.tools.dataset_manager.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/tools/dataset_manager/config.py)

DatasetManager configuration (FEAT-593): persisted datasource descriptors.

## Class `AirtableDatasource`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `Literal['airtable']` |  |
| `base_id` | `str` |  |
| `table` | `str` |  |
| `view` | `str \| None` |  |
| `api_key` | `str \| None` |  |

## Attribute `CATALOG_NAME_PATTERN`

## Attribute `CONTEXT_NAME_PATTERN`

## Alias `CatalogGrant`

Re-exported from [`parrot.datacatalog.models.CatalogGrant`](API-Reference-parrot.datacatalog.models).

## Class `DatasetManagerConfig`

Constructor flags, optional catalog grant, and datasource lists.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `df_prefix` | `str` | `'df'` |  |
| `generate_guide` | `bool` | `True` |  |
| `include_summary_stats` | `bool` | `False` |  |
| `auto_detect_types` | `bool` | `True` |  |
| `usage_rules` | `str \| None` | `None` |  |
| `datasources` | `list[Annotated[Union[DatasourceSpec, SemanticRequirement], Field(discriminator='kind')]]` |  |  |
| `contexts` | `dict[str, list[DatasourceSpec]]` |  |  |
| `data_catalog` | `CatalogGrant \| None` | `None` |  |

## Attribute `DatasourceSpec`

## Class `DeltaTableDatasource`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `Literal['deltatable']` |  |
| `path` | `str` |  |
| `table_name` | `str \| None` |  |
| `mode` | `str` |  |
| `credentials` | `dict[str, Any] \| None` |  |

## Attribute `FILE_SUFFIXES`

## Class `FileDatasource`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `Literal['file']` |  |
| `path` | `str` |  |
| `delta_path` | `str \| None` |  |
| `is_parquet` | `bool` |  |
| `effective_delta_path` | `str` |  |

## Class `IcebergDatasource`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `Literal['iceberg']` |  |
| `table_id` | `str` |  |
| `catalog_params` | `dict[str, Any]` |  |
| `factory` | `str` |  |
| `credentials` | `dict[str, Any] \| None` |  |
| `dsn` | `str \| None` |  |

## Class `MongoDatasource`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `Literal['mongo']` |  |
| `collection` | `str` |  |
| `database` | `str` |  |
| `credentials` | `dict[str, Any] \| None` |  |
| `dsn` | `str \| None` |  |
| `required_filter` | `bool` |  |

## Class `QuerySlugDatasource`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `Literal['query_slug']` |  |
| `slug` | `str` |  |
| `permanent_filter` | `dict[str, Any] \| None` |  |

## Class `SemanticRequirement`

Agent request. Forbid extras and unsupported query keys. Raise ValueError on malformed input.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['semantic']` |  |  |
| `name` | `str` |  |  |
| `catalog_ref` | `str` |  |  |
| `default_query` | `dict[str, Any] \| None` | `None` |  |

## Class `SmartsheetDatasource`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `Literal['smartsheet']` |  |
| `sheet_id` | `str` |  |
| `access_token` | `str \| None` |  |

## Class `SqlDatasource`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `Literal['sql']` |  |
| `sql` | `str` |  |
| `driver` | `str` |  |
| `dsn` | `str \| None` |  |
| `credentials` | `dict[str, Any] \| None` |  |

## Class `TableDatasource`

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `Literal['table']` |  |
| `table` | `str` |  |
| `driver` | `str` |  |
| `dsn` | `str \| None` |  |
| `credentials` | `dict[str, Any] \| None` |  |
| `strict_schema` | `bool` |  |
| `permanent_filter` | `dict[str, Any] \| None` |  |
| `allowed_columns` | `list[str] \| None` |  |
