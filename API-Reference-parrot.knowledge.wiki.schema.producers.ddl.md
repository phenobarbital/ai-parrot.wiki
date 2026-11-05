# parrot.knowledge.wiki.schema.producers.ddl

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/schema/producers/ddl.py)

DDL producer — fold .sql files into TableRecords with sqlglot, no database needed (FEAT-600 M3).

## Alias `Completeness`

Re-exported from [`parrot.knowledge.wiki.schema.table_metadata.Completeness`](API-Reference-parrot.knowledge.wiki.schema.table_metadata).

## Alias `TableMetadata`

Re-exported from [`parrot.knowledge.wiki.schema.table_metadata.TableMetadata`](API-Reference-parrot.knowledge.wiki.schema.table_metadata).

## Alias `TableRecord`

Re-exported from [`parrot.knowledge.wiki.schema.models.TableRecord`](API-Reference-parrot.knowledge.wiki.schema.models).

## Alias `content_hash`

Re-exported from [`parrot.knowledge.wiki.schema.render.content_hash`](API-Reference-parrot.knowledge.wiki.schema.render).

## Alias `file_concept_id`

Re-exported from [`parrot.knowledge.wiki.repo_scan.file_concept_id`](API-Reference-parrot.knowledge.wiki.repo_scan).

## Function `fold_ddl`

Fold SQL files into DDL-backed table records without raising on bad statements.

`fold_ddl(files: list[Path], *, origin: str, dialect: str, root: Path, default_schema: str = 'public') -> tuple[list[TableRecord], dict[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `files` | `list[Path]` |  |  |
| `origin` | `str` |  |  |
| `dialect` | `str` |  |  |
| `root` | `Path` |  |  |
| `default_schema` | `str` | `'public'` |  |

Returns: `tuple[list[TableRecord], dict[str, str]]`

## Function `split_statements`

Split SQL at semicolons outside quotes and dollar-quoted bodies.

`split_statements(sql_text: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sql_text` | `str` |  |  |

Returns: `list[str]`
