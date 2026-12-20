# parrot.tools.database

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/tools/database.py)

Deprecated alias — use ``parrot.tools.databasequery`` instead.

This module exists for backwards compatibility only.  The ``DatabaseToolkit``
class was renamed to ``DatabaseQueryToolkit`` and moved to
``parrot.tools.databasequery`` in FEAT-105 (databasetoolkit-clash) to resolve
a name clash with ``parrot.bots.database.toolkits.base.DatabaseToolkit``.

Migration:

    # Before (deprecated):
    from parrot.tools.database import DatabaseToolkit

    # After:
    from parrot.tools.databasequery import DatabaseQueryToolkit

This shim will be removed in a future major release.

## Alias `AbstractDatabaseSource`

Re-exported from [`parrot.tools.databasequery.AbstractDatabaseSource`](API-Reference-parrot.tools.databasequery).

## Alias `ColumnMeta`

Re-exported from [`parrot.tools.databasequery.ColumnMeta`](API-Reference-parrot.tools.databasequery).

## Attribute `DatabaseToolkit`

## Alias `MetadataResult`

Re-exported from [`parrot.tools.databasequery.MetadataResult`](API-Reference-parrot.tools.databasequery).

## Alias `QueryResult`

Re-exported from [`parrot.tools.databasequery.QueryResult`](API-Reference-parrot.tools.databasequery).

## Alias `RowResult`

Re-exported from [`parrot.tools.databasequery.RowResult`](API-Reference-parrot.tools.databasequery).

## Alias `TableMeta`

Re-exported from [`parrot.tools.databasequery.TableMeta`](API-Reference-parrot.tools.databasequery).

## Alias `ValidationResult`

Re-exported from [`parrot.tools.databasequery.ValidationResult`](API-Reference-parrot.tools.databasequery).
