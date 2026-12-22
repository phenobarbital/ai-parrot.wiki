# parrot.datacatalog.refresh

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/datacatalog/refresh.py)

Metadata-only catalog refresh through existing datasource adapters.

## Alias `CatalogEntry`

Re-exported from [`parrot.datacatalog.models.CatalogEntry`](API-Reference-parrot.datacatalog.models).

## Alias `CatalogView`

Re-exported from [`parrot.datacatalog.catalog.CatalogView`](API-Reference-parrot.datacatalog.catalog).

## Alias `DatasetManager`

Re-exported from [`parrot.tools.dataset_manager.tool.DatasetManager`](API-Reference-parrot.tools.dataset_manager.tool).

## Alias `ResolvedEntry`

Re-exported from [`parrot.datacatalog.models.ResolvedEntry`](API-Reference-parrot.datacatalog.models).

## Function `refresh_metadata`

Read source schema in a private manager; fail without persisting partial results.

`refresh_metadata(entry: CatalogEntry, *, tenant: str | None = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `CatalogEntry` |  |  |
| `tenant` | `str \| None` | `None` |  |

Returns: `dict[str, Any]`
