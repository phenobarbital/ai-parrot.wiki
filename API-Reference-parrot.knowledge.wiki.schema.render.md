# parrot.knowledge.wiki.schema.render

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/schema/render.py)

Deterministic projection of schema records into wiki pages (FEAT-600 M1).

## Alias `ColumnRecord`

Re-exported from [`parrot.knowledge.wiki.schema.models.ColumnRecord`](API-Reference-parrot.knowledge.wiki.schema.models).

## Attribute `Edge`

## Alias `SchemaSourceConfig`

Re-exported from [`parrot.knowledge.wiki.schema.models.SchemaSourceConfig`](API-Reference-parrot.knowledge.wiki.schema.models).

## Alias `TableMetadata`

Re-exported from [`parrot.knowledge.wiki.schema.table_metadata.TableMetadata`](API-Reference-parrot.knowledge.wiki.schema.table_metadata).

## Alias `TableRecord`

Re-exported from [`parrot.knowledge.wiki.schema.models.TableRecord`](API-Reference-parrot.knowledge.wiki.schema.models).

## Attribute `VOLATILE_FIELDS`

Type: `tuple[str, ...]`

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Function `content_hash`

Return the stable SHA-1 of metadata excluding volatile fields.

`content_hash(metadata: TableMetadata) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metadata` | `TableMetadata` |  | The database metadata to normalize. |

Returns: `str` — SHA-1 hexadecimal digest of its durable JSON projection.

## Function `render_ddl`

Render canonical CREATE TABLE SQL for the record's dialect.

`render_ddl(record: TableRecord) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `TableRecord` |  | Table record to project. |

Returns: `str` — Pretty, deterministic CREATE TABLE SQL.

## Function `render_page`

Project a table record into its page, column rows, and relation edges.

`render_page(record: TableRecord) -> tuple[WikiPageRecord, list[ColumnRecord], list[Edge]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `TableRecord` |  | Table record to render. |

Returns: `tuple[WikiPageRecord, list[ColumnRecord], list[Edge]]` — Page, column records, and provenance-bearing relation edges.

## Function `render_schema_page`

Render a schema page listing its tables.

`render_schema_page(origin: str, schema: str, table_ids: list[str]) -> WikiPageRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `origin` | `str` |  | Source alias. |
| `schema` | `str` |  | Database schema name. |
| `table_ids` | `list[str]` |  | Table concept IDs in the schema. |

Returns: `WikiPageRecord` — Schema wiki page.

## Function `render_source_page`

Render a source page containing configuration names but never a DSN value.

`render_source_page(cfg: SchemaSourceConfig) -> WikiPageRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cfg` | `SchemaSourceConfig` |  | Source configuration to project. |

Returns: `WikiPageRecord` — Source wiki page.

## Alias `schema_concept_id`

Re-exported from [`parrot.knowledge.wiki.schema.ids.schema_concept_id`](API-Reference-parrot.knowledge.wiki.schema.ids).

## Alias `source_concept_id`

Re-exported from [`parrot.knowledge.wiki.schema.ids.source_concept_id`](API-Reference-parrot.knowledge.wiki.schema.ids).

## Alias `table_concept_id`

Re-exported from [`parrot.knowledge.wiki.schema.ids.table_concept_id`](API-Reference-parrot.knowledge.wiki.schema.ids).
