# parrot.knowledge.wiki.schema.producers.live

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/schema/producers/live.py)

Live producer — table records from SQLToolkit dialect hooks (FEAT-600 M2).

## Alias `SQLToolkit`

Re-exported from [`parrot.bots.database.toolkits.sql.SQLToolkit`](API-Reference-parrot.bots.database.toolkits.sql).

## Alias `SchemaSourceConfig`

Re-exported from [`parrot.knowledge.wiki.schema.models.SchemaSourceConfig`](API-Reference-parrot.knowledge.wiki.schema.models).

## Alias `TableRecord`

Re-exported from [`parrot.knowledge.wiki.schema.models.TableRecord`](API-Reference-parrot.knowledge.wiki.schema.models).

## Alias `content_hash`

Re-exported from [`parrot.knowledge.wiki.schema.render.content_hash`](API-Reference-parrot.knowledge.wiki.schema.render).

## Function `introspect`

Build full table records while tolerating individual lookup failures.

`introspect(cfg: SchemaSourceConfig, dsn: str, *, tables: list[str] | None = None, toolkit: SQLToolkit | None = None) -> tuple[list[TableRecord], dict[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cfg` | `SchemaSourceConfig` |  | Declared source configuration. Only its alias is logged. |
| `dsn` | `str` |  | Resolved connection string. |
| `tables` | `list[str] \| None` | `None` | Optional ``schema.table`` subset. |
| `toolkit` | `SQLToolkit \| None` | `None` | Optional injected toolkit for tests. |

Returns: `tuple[list[TableRecord], dict[str, str]]` — Successful table records and failures keyed by table or schema.

## Attribute `logger`

## Function `toolkit_for`

Create the dialect-appropriate toolkit without connecting.

`toolkit_for(cfg: SchemaSourceConfig, dsn: str) -> SQLToolkit`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cfg` | `SchemaSourceConfig` |  | Declared source configuration. |
| `dsn` | `str` |  | Resolved database connection string. |

Returns: `SQLToolkit` — A toolkit configured for the source dialect and allowed schemas.
