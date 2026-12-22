# parrot.knowledge.wiki.schema.graph_migration

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/schema/graph_migration.py)

One-shot migration of the legacy schema catalog into graph ownership.

## Alias `ConnectionSpec`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.ConnectionSpec`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GRAPH_DDL`

Re-exported from [`parrot.knowledge.wiki.schema.store.GRAPH_DDL`](API-Reference-parrot.knowledge.wiki.schema.store).

## Alias `GRAPH_SCHEMA_VERSION`

Re-exported from [`parrot.knowledge.wiki.schema.store.GRAPH_SCHEMA_VERSION`](API-Reference-parrot.knowledge.wiki.schema.store).

## Alias `GraphError`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphError`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `MigrationReport`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.MigrationReport`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `SchemaStore`

Re-exported from [`parrot.knowledge.wiki.schema.store.SchemaStore`](API-Reference-parrot.knowledge.wiki.schema.store).

## Alias `TableRef`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.TableRef`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `encode_table_id`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.encode_table_id`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Function `migrate_schema_graph`

Create a consistent backup and mark legacy schema origins as graph-managed.

The migration deliberately records no graph tables, relations, or executable
revision. A live graph build must publish those facts after the host has
revalidated the remote catalog. A failure after the backup completed keeps
the backup, so a retry needs a new destination.

`migrate_schema_graph(store: SchemaStore, mapping: dict[str, ConnectionSpec], *, backup_path: Path) -> MigrationReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `SchemaStore` |  | Existing writable schema catalog to migrate. |
| `mapping` | `dict[str, ConnectionSpec]` |  | Explicit mapping for exactly the legacy origins not yet graph-owned, or the original mapping of an already completed migration. |
| `backup_path` | `Path` |  | New path receiving the SQLite online backup. |

Returns: `MigrationReport` — A sanitized migration report.

Raises:

- `GraphError` — If the mapping is incomplete/ambiguous, the destination
already exists, a recorded backup is missing or altered, or the
migration cannot be safely applied.
