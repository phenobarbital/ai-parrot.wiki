# parrot.knowledge.wiki.schema.store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/schema/store.py)

SchemaStore — SQLiteWikiStore specialisation for schema.db with columns.

## Attribute `COLUMNS_DDL`

## Alias `ColumnRecord`

Re-exported from [`parrot.knowledge.wiki.schema.models.ColumnRecord`](API-Reference-parrot.knowledge.wiki.schema.models).

## Attribute `GRAPH_DDL`

## Attribute `GRAPH_SCHEMA_VERSION`

## Alias `GraphError`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphError`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `GraphSnapshot`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.GraphSnapshot`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `RefreshReport`

Re-exported from [`parrot.knowledge.wiki.schema.graph_models.RefreshReport`](API-Reference-parrot.knowledge.wiki.schema.graph_models).

## Alias `SQLitePragmaPolicy`

Re-exported from [`parrot.knowledge.wiki.store.SQLitePragmaPolicy`](API-Reference-parrot.knowledge.wiki.store).

## Alias `SQLiteWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.SQLiteWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Class `SchemaStore`

SQLiteWikiStore specialisation for schema.db with a columns side table.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `db_path` | `str \| Path` |  |  |
| `wiki_name` | `str` | `'schema'` |  |
| `read_only` | `bool` | `False` |  |
| `sqlite_policy` | `Optional[SQLitePragmaPolicy]` | `None` |  |
| `persistent_writer` | `bool` | `False` |  |

### Method `SchemaStore.initialize_graph`

Initialize the versioned graph extension without changing wiki user_version.

`initialize_graph() -> None`

### Method `SchemaStore.read_graph`

Read every component of one graph revision in a pinned transaction.

`read_graph(connection_id: str) -> GraphSnapshot`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `connection_id` | `str` |  |  |

Returns: `GraphSnapshot`

### Method `SchemaStore.publish_graph`

Publish a graph snapshot, its legacy projections, and its revision atomically.

`publish_graph(snapshot: GraphSnapshot, *, expected_revision: int, legacy_origin: str | None = None) -> RefreshReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `snapshot` | `GraphSnapshot` |  | Complete next graph revision to publish. |
| `expected_revision` | `int` |  | Current revision expected by the caller. |
| `legacy_origin` | `str \| None` | `None` | Legacy origin the connection replaces. On the first publication it defaults to the connection id, is checked for unmigrated legacy pages and recorded; afterwards it must match the recorded origin, and None keeps it. |

Returns: `RefreshReport`

Raises:

- `GraphError` — If the revision conflicts, graph storage is absent, migration is required, or the legacy
origin configuration is invalid.

### Method `SchemaStore.assert_legacy_write_allowed`

Reject legacy writes for an origin already managed by the graph plane.

`assert_legacy_write_allowed(origin: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `origin` | `str` |  |  |

### Method `SchemaStore.upsert_columns`

Replace all rows of each table id present in ``columns``.

`upsert_columns(columns: list[ColumnRecord]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `columns` | `list[ColumnRecord]` |  |  |

Returns: `int`

### Method `SchemaStore.columns_for`

Return columns for one table ordered by ordinal.

`columns_for(table_id: str) -> list[ColumnRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `table_id` | `str` |  |  |

Returns: `list[ColumnRecord]`

### Method `SchemaStore.find_columns`

Find columns by name substring and/or foreign-key target prefix.

`find_columns(name: Optional[str] = None, fk_target_prefix: Optional[str] = None, limit: int = 50) -> list[ColumnRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `Optional[str]` | `None` |  |
| `fk_target_prefix` | `Optional[str]` | `None` |  |
| `limit` | `int` | `50` |  |

Returns: `list[ColumnRecord]`

### Method `SchemaStore.replace_schema_slice`

Replace schema pages, edges, and columns atomically.

`replace_schema_slice(origin: str, pages: list[WikiPageRecord], columns: list[ColumnRecord], edges: list[tuple[str, str, str, str]]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `origin` | `str` |  |  |
| `pages` | `list[WikiPageRecord]` |  |  |
| `columns` | `list[ColumnRecord]` |  |  |
| `edges` | `list[tuple[str, str, str, str]]` |  |  |

Returns: `dict[str, Any]`

### Method `SchemaStore.fold_ddl_table`

Fold one DDL-derived table page, never overwriting a live page.

The existing-page check and the resulting write share one immediate
transaction, so a concurrent live sync cannot commit in between and
then be overwritten by DDL facts.

`fold_ddl_table(page: WikiPageRecord, columns: list[ColumnRecord], edges: list[tuple[str, str, str, str]], *, changed_only: bool = False) -> Literal['created', 'updated', 'unchanged']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `WikiPageRecord` |  | Rendered DDL table page. |
| `columns` | `list[ColumnRecord]` |  | Column rows for the table. |
| `edges` | `list[tuple[str, str, str, str]]` |  | ``(src, dst, rel, provenance)`` edges rendered with the page. |
| `changed_only` | `bool` | `False` | Skip the write when the stored content hash matches. |

Returns: `Literal['created', 'updated', 'unchanged']` — ``"unchanged"`` when a live page was kept (only ``defined_in`` edges are added) or the content hash matched under ``changed_only``; otherwise ``"created"`` or ``"updated"``.

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Alias `render_schema_page`

Re-exported from [`parrot.knowledge.wiki.schema.render.render_schema_page`](API-Reference-parrot.knowledge.wiki.schema.render).

## Alias `schema_concept_id`

Re-exported from [`parrot.knowledge.wiki.schema.ids.schema_concept_id`](API-Reference-parrot.knowledge.wiki.schema.ids).

## Alias `source_concept_id`

Re-exported from [`parrot.knowledge.wiki.schema.ids.source_concept_id`](API-Reference-parrot.knowledge.wiki.schema.ids).
