# parrot.bots.database

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/bots/database/__init__.py)

parrot.bots.database — Unified database agent with multi-toolkit architecture.

Every name is resolved lazily on first access (PEP 562) so that importing a
leaf module such as ``parrot.bots.database.models`` — as ``wikitoolkit``'s
schema plane does — never loads ``DatabaseAgent``, the toolkits or the cache
layer (and, through them, the ai-parrot-tools satellite).

## Exports

This package resolves its public names from its submodules, so they are documented on the
pages listed below rather than here.

- `BigQueryToolkit`
- `CacheManager`
- `CachePartition`
- `CachePartitionConfig`
- `DatabaseAgent`
- `DatabaseToolkit`
- `DatabaseToolkitConfig`
- `DocumentDBToolkit`
- `ElasticToolkit`
- `InfluxDBToolkit`
- `PostgresToolkit`
- `QueryDataset`
- `QueryResponse`
- `SQLToolkit`
- `SchemaMetadataCache`

## Submodules

- [`parrot.bots.database.agent`](API-Reference-parrot.bots.database.agent)
- [`parrot.bots.database.cache`](API-Reference-parrot.bots.database.cache)
- [`parrot.bots.database.models`](API-Reference-parrot.bots.database.models)
- [`parrot.bots.database.prompts`](API-Reference-parrot.bots.database.prompts)
- [`parrot.bots.database.retries`](API-Reference-parrot.bots.database.retries)
- [`parrot.bots.database.router`](API-Reference-parrot.bots.database.router)
- [`parrot.bots.database.toolkits`](API-Reference-parrot.bots.database.toolkits)
