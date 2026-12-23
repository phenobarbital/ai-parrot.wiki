# parrot.knowledge.wiki.schema.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/schema/models.py)

Schema-plane records and configuration (FEAT-600 M1).

## Class `ColumnRecord`

Row of the `columns` side table.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `table_id` | `str` |  |  |
| `ordinal` | `int` |  |  |
| `name` | `str` |  |  |
| `data_type` | `str` |  |  |
| `nullable` | `bool` | `True` |  |
| `default` | `str \| None` | `None` |  |
| `comment` | `str \| None` | `None` |  |
| `is_primary_key` | `bool` | `False` |  |
| `fk_target` | `str \| None` | `None` | "table:<origin>/<schema>.<table>.<column>" |

## Class `LookupResult`

Payload of wiki_schema_lookup / `schema lookup`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `page_id` | `str` |  |  |
| `frontmatter` | `dict[str, Any]` |  |  |
| `ddl` | `str` |  |  |
| `columns` | `list[ColumnRecord]` |  |  |
| `relations` | `list[dict[str, Any]]` |  |  |
| `annotations` | `list[dict[str, Any]]` |  |  |
| `age_days` | `float` |  |  |
| `stale` | `bool` |  |  |

## Class `SchemaPlaneConfig`

`schema:` block of .parrot/wiki.json (mirrors DecisionConfig on WikiProjectConfig).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `True` |  |
| `sources` | `dict[str, SchemaSourceConfig]` |  |  |
| `stale_after_days` | `dict[int, int]` |  |  |

## Class `SchemaSourceConfig`

One declared SQL source. Never holds a DSN — only the env-var NAME (spec G7).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `alias` | `str` |  | Origin alias; defaults to the dialect at add-source time |
| `dialect` | `str` |  | Key of _SQLGLOT_DIALECT_MAP (toolkits/sql.py:45) |
| `dsn_env` | `str` |  | Environment variable NAME holding the DSN |
| `allowed_schemas` | `list[str]` |  |  |
| `tables` | `list[str] \| None` | `None` | Optional "schema.table" allowlist |
| `include_samples` | `list[str]` |  | Per-table sample_data allowlist |
| `ddl_paths` | `list[str]` |  | Repo-relative .sql paths/globs for ingest-ddl --changed |

## Class `SyncReport`

Result of sync / ingest_ddl.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `created` | `list[str]` |  |  |
| `updated` | `list[str]` |  |  |
| `unchanged` | `list[str]` |  |  |
| `removed` | `list[str]` |  |  |
| `failed` | `dict[str, str]` |  |  |
| `parse_errors` | `dict[str, str]` |  |  |

## Alias `TableMetadata`

Re-exported from [`parrot.knowledge.wiki.schema.table_metadata.TableMetadata`](API-Reference-parrot.knowledge.wiki.schema.table_metadata).

## Class `TableRecord`

TableMetadata plus the plane-only identity fields.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `origin` | `str` |  |  |
| `dialect` | `str` |  |  |
| `metadata` | `TableMetadata` |  |  |
| `content_hash` | `str` |  |  |
| `introspected_at` | `str` |  | ISO-8601 UTC |
| `defined_in` | `list[str]` |  | file:<rel_path> ids |
