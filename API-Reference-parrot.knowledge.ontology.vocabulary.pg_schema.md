# parrot.knowledge.ontology.vocabulary.pg_schema

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/ontology/vocabulary/pg_schema.py)

PostgreSQL schema of the ontology vocabulary store (FEAT-824).

Idempotent DDL in a dedicated schema (default ``ontology_store``). Does not import
``parrot.knowledge.graphindex``.

## Attribute `ONTOLOGY_PG_SCHEMA_VERSION`

## Function `create_ontology_pg_pool`

Create an asyncpg pool with a pgvector codec on every connection.

`create_ontology_pg_pool(dsn: str | None = None, *, schema: str | None = None, min_size: int = 1, max_size: int = 10, **kwargs: Any) -> asyncpg.Pool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str \| None` | `None` |  |
| `schema` | `str \| None` | `None` |  |
| `min_size` | `int` | `1` |  |
| `max_size` | `int` | `10` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `asyncpg.Pool`

Raises:

- `ValueError` — When no DSN is given and ONTOLOGY_PG_DSN is unset.

## Function `ensure_schema`

Create extensions, schema, tables and indexes if missing.

`ensure_schema(pool: asyncpg.Pool, schema: str | None = None, *, embedding_dim: int | None = None, ann_index_kind: str | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `asyncpg.Pool` |  |  |
| `schema` | `str \| None` | `None` |  |
| `embedding_dim` | `int \| None` | `None` |  |
| `ann_index_kind` | `str \| None` | `None` |  |

Raises:

- `ValueError` — Unsafe schema name or unknown ANN kind.
- `RuntimeError` — An extension cannot be created.

## Attribute `logger`

## Alias `resolve_ontology_settings`

Re-exported from [`parrot.knowledge.ontology.vocabulary.settings.resolve_ontology_settings`](API-Reference-parrot.knowledge.ontology.vocabulary.settings).

## Function `validate_schema_name`

Raise ValueError unless ``schema`` is a plain, unquoted SQL identifier.

`validate_schema_name(schema: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `str` |  |  |

## Function `vector_literal`

Return the pgvector text form (``[1,2,3]``) of an embedding.

Bind it as ``$n::text::vector``: the parameter type is then ``text``, so the statement works
whether or not the pool registered the pgvector codec (a ``$n::vector`` parameter routes a
str through the codec's encoder, which rejects it).

`vector_literal(embedding: Sequence[float]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embedding` | `Sequence[float]` |  | The embedding values. |

Returns: `str` — The pgvector text literal.
