# parrot.tools.databasequery.sources.documentdb

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/tools/databasequery/sources/documentdb.py)

AWS DocumentDB database source for DatabaseToolkit.

Extends ``MongoSource`` for AWS DocumentDB, which uses the MongoDB wire protocol
with ``dbtype="documentdb"``. Adds SSL-by-default credential defaults required
for AWS DocumentDB connections.

Inherits ``test_connection()`` from ``MongoSource`` (MongoDB ping command via
the asyncdb mongo driver).

Part of FEAT-062 — DatabaseToolkit.
Part of FEAT-136 — database-toolkit-parity (TASK-933 test_connection inheritance).

## Class `DocumentDBSource`

AWS DocumentDB database source.

Extends ``MongoSource`` with DocumentDB-specific credential defaults:
- ``ssl=True`` (required by AWS)
- ``tlsCAFile`` defaults to the AWS global bundle path

Uses the asyncdb ``mongo`` driver with ``dbtype="documentdb"``.

### Method `DocumentDBSource.get_default_credentials`

Return default DocumentDB credentials with SSL enabled.

Delegates to ``parrot.interfaces.database.get_default_credentials("documentdb")``
which reads ``DOCUMENTDB_HOSTNAME``, ``DOCUMENTDB_PORT``,
``DOCUMENTDB_DATABASE``, ``DOCUMENTDB_USERNAME``, ``DOCUMENTDB_PASSWORD``,
``DOCUMENTDB_USE_SSL``, ``DOCUMENTDB_COLLECTION`` from navconfig.

Applies ``ssl=True`` and a default ``tlsCAFile`` path as safety
defaults if the interface does not return them (e.g., env vars not set).

`get_default_credentials() -> dict[str, Any]`

Returns: `dict[str, Any]` — Dict with DocumentDB connection parameters including SSL defaults.

## Alias `MongoSource`

Re-exported from [`parrot.tools.databasequery.sources.mongodb.MongoSource`](API-Reference-parrot.tools.databasequery.sources.mongodb).

## Alias `register_source`

Re-exported from [`parrot.tools.databasequery.sources.register_source`](API-Reference-parrot.tools.databasequery.sources).
