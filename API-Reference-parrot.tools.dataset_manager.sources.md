# parrot.tools.dataset_manager.sources

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/tools/dataset_manager/sources/__init__.py)

DataSource implementations for DatasetManager.

Available source types:
- DataSource: Abstract base class (ABC)
- InMemorySource: Wraps an already-loaded pd.DataFrame
- QuerySlugSource: Wraps QuerySource slug (lazy, no schema prefetch by default)
- MultiQuerySlugSource: Wraps multiple QuerySource slugs
- SQLQuerySource: User-provided SQL with {param} interpolation
- TableSource: Table reference with INFORMATION_SCHEMA schema prefetch
- AirtableSource: Airtable table or view
- SmartsheetSource: Smartsheet sheet
- CompositeDataSource: Virtual dataset that JOINs two or more existing datasets
- IcebergSource: Apache Iceberg table via asyncdb iceberg driver
  (requires asyncdb[iceberg] extra)
- MongoSource: MongoDB/DocumentDB collection via asyncdb mongo driver
  (requires asyncdb[mongo] extra)
- DeltaTableSource: Delta Lake table via asyncdb delta driver (local, S3, GCS)
  (requires asyncdb[delta] extra)

## Alias `AirtableSource`

Re-exported from [`parrot.tools.dataset_manager.sources.airtable.AirtableSource`](ref:parrot.tools.dataset_manager.sources.airtable).

## Alias `CompositeDataSource`

Re-exported from [`parrot.tools.dataset_manager.sources.composite.CompositeDataSource`](ref:parrot.tools.dataset_manager.sources.composite).

## Alias `DataSource`

Re-exported from [`parrot.tools.dataset_manager.sources.base.DataSource`](ref:parrot.tools.dataset_manager.sources.base).

## Alias `DeltaTableSource`

Re-exported from [`parrot.tools.dataset_manager.sources.deltatable.DeltaTableSource`](ref:parrot.tools.dataset_manager.sources.deltatable).

## Alias `IcebergSource`

Re-exported from [`parrot.tools.dataset_manager.sources.iceberg.IcebergSource`](ref:parrot.tools.dataset_manager.sources.iceberg).

## Alias `InMemorySource`

Re-exported from [`parrot.tools.dataset_manager.sources.memory.InMemorySource`](ref:parrot.tools.dataset_manager.sources.memory).

## Alias `JoinSpec`

Re-exported from [`parrot.tools.dataset_manager.sources.composite.JoinSpec`](ref:parrot.tools.dataset_manager.sources.composite).

## Alias `MongoSource`

Re-exported from [`parrot.tools.dataset_manager.sources.mongo.MongoSource`](ref:parrot.tools.dataset_manager.sources.mongo).

## Alias `MultiQuerySlugSource`

Re-exported from [`parrot.tools.dataset_manager.sources.query_slug.MultiQuerySlugSource`](ref:parrot.tools.dataset_manager.sources.query_slug).

## Alias `QuerySlugSource`

Re-exported from [`parrot.tools.dataset_manager.sources.query_slug.QuerySlugSource`](ref:parrot.tools.dataset_manager.sources.query_slug).

## Alias `SQLQuerySource`

Re-exported from [`parrot.tools.dataset_manager.sources.sql.SQLQuerySource`](ref:parrot.tools.dataset_manager.sources.sql).

## Alias `SmartsheetSource`

Re-exported from [`parrot.tools.dataset_manager.sources.smartsheet.SmartsheetSource`](ref:parrot.tools.dataset_manager.sources.smartsheet).

## Alias `TableSource`

Re-exported from [`parrot.tools.dataset_manager.sources.table.TableSource`](ref:parrot.tools.dataset_manager.sources.table).

## Alias `request_scoped_copy`

Re-exported from [`parrot.tools.dataset_manager.sources.scoped_copy.request_scoped_copy`](ref:parrot.tools.dataset_manager.sources.scoped_copy).
