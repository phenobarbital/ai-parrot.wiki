# parrot.tools.dataset_manager.sources

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/tools/dataset_manager/sources/__init__.py)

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

Re-exported from [`parrot.tools.dataset_manager.sources.airtable.AirtableSource`](API-Reference-parrot.tools.dataset_manager.sources.airtable).

## Alias `CompositeDataSource`

Re-exported from [`parrot.tools.dataset_manager.sources.composite.CompositeDataSource`](API-Reference-parrot.tools.dataset_manager.sources.composite).

## Alias `DataSource`

Re-exported from [`parrot.tools.dataset_manager.sources.base.DataSource`](API-Reference-parrot.tools.dataset_manager.sources.base).

## Alias `DeltaTableSource`

Re-exported from [`parrot.tools.dataset_manager.sources.deltatable.DeltaTableSource`](API-Reference-parrot.tools.dataset_manager.sources.deltatable).

## Alias `IcebergSource`

Re-exported from [`parrot.tools.dataset_manager.sources.iceberg.IcebergSource`](API-Reference-parrot.tools.dataset_manager.sources.iceberg).

## Alias `InMemorySource`

Re-exported from [`parrot.tools.dataset_manager.sources.memory.InMemorySource`](API-Reference-parrot.tools.dataset_manager.sources.memory).

## Alias `JoinSpec`

Re-exported from [`parrot.tools.dataset_manager.sources.composite.JoinSpec`](API-Reference-parrot.tools.dataset_manager.sources.composite).

## Alias `MongoSource`

Re-exported from [`parrot.tools.dataset_manager.sources.mongo.MongoSource`](API-Reference-parrot.tools.dataset_manager.sources.mongo).

## Alias `MultiQuerySlugSource`

Re-exported from [`parrot.tools.dataset_manager.sources.query_slug.MultiQuerySlugSource`](API-Reference-parrot.tools.dataset_manager.sources.query_slug).

## Alias `QuerySlugSource`

Re-exported from [`parrot.tools.dataset_manager.sources.query_slug.QuerySlugSource`](API-Reference-parrot.tools.dataset_manager.sources.query_slug).

## Alias `SQLQuerySource`

Re-exported from [`parrot.tools.dataset_manager.sources.sql.SQLQuerySource`](API-Reference-parrot.tools.dataset_manager.sources.sql).

## Alias `SmartsheetSource`

Re-exported from [`parrot.tools.dataset_manager.sources.smartsheet.SmartsheetSource`](API-Reference-parrot.tools.dataset_manager.sources.smartsheet).

## Alias `TableSource`

Re-exported from [`parrot.tools.dataset_manager.sources.table.TableSource`](API-Reference-parrot.tools.dataset_manager.sources.table).

## Alias `request_scoped_copy`

Re-exported from [`parrot.tools.dataset_manager.sources.scoped_copy.request_scoped_copy`](API-Reference-parrot.tools.dataset_manager.sources.scoped_copy).
