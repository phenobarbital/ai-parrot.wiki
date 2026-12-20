# parrot.knowledge.graphindex.pg_schema

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/graphindex/pg_schema.py)

Postgres schema, migration, and connection-pool base for GraphIndex (FEAT-520).

Module 1 of the GraphIndex Postgres backend. Owns the ``graphindex.*``
bitemporal schema (spec §2 "Schema DDL"), an idempotent versioned migration
in the house ``_MIGRATION_COLUMNS`` style (``wiki/store.py:166``,
``persist_sqlite.py:109``), asyncpg pool creation with pgvector codec
registration, and navconfig-backed settings.

``asyncpg`` is the only driver used anywhere in this backend — no other
ORM/SQL-toolkit imports (spec U4/D8).

## Attribute `DEFAULT_ANN_INDEX_KIND`

## Attribute `DEFAULT_EMBEDDING_DIM`

## Attribute `DEFAULT_PG_SCHEMA`

## Attribute `GRAPHINDEX_FTS_REGCONFIG`

Type: `dict[str, str]`

## Attribute `PG_SCHEMA_VERSION`

## Class `PgSettings`

Resolved GraphIndex Postgres settings.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `Optional[str]` | `None` |  |
| `schema_name` | `str` | `DEFAULT_PG_SCHEMA` |  |
| `embedding_dim` | `int` | `DEFAULT_EMBEDDING_DIM` |  |
| `ann_index_kind` | `str` | `DEFAULT_ANN_INDEX_KIND` |  |

## Function `create_pg_pool`

Create an asyncpg pool configured for the GraphIndex Postgres backend.

Registers the pgvector codec and sets ``search_path`` on every new
connection so callers can reference unqualified table names.

`create_pg_pool(dsn: Optional[str] = None, *, schema: str = DEFAULT_PG_SCHEMA, min_size: int = 1, max_size: int = 10, **kwargs: Any) -> asyncpg.Pool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `Optional[str]` | `None` | asyncpg-compatible DSN. Defaults to ``GRAPHINDEX_PG_DSN`` (resolved at call time from env/navconfig). |
| `schema` | `str` | `DEFAULT_PG_SCHEMA` | Schema to set as the connection's search_path. |
| `min_size` | `int` | `1` | Minimum pool size. |
| `max_size` | `int` | `10` | Maximum pool size. |
| `**kwargs` | `Any` | `{}` | Extra kwargs forwarded to ``asyncpg.create_pool``. |

Returns: `asyncpg.Pool` — A ready-to-use ``asyncpg.Pool``.

Raises:

- `ValueError` — When no DSN is resolved (no override and
``GRAPHINDEX_PG_DSN`` is set), or ``schema`` is not a safe SQL
identifier.

## Function `ensure_ann_index`

Idempotently create the ANN index on ``graphindex.embeddings.embedding``.

Config-driven, not called by :func:`ensure_schema` automatically —
building an ANN index is a deliberate operational step (ivfflat in
particular benefits from running after data is loaded). ``kind``
defaults to ``"ivfflat"`` per TASK-2770's OQ3 spike measurements
(``artifacts/logs/feat-520-oq3-spike.md``); ``"hnsw"`` remains
available and config-selectable.

`ensure_ann_index(pool: asyncpg.Pool, *, schema: str = DEFAULT_PG_SCHEMA, kind: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `asyncpg.Pool` |  | An asyncpg connection pool. |
| `schema` | `str` | `DEFAULT_PG_SCHEMA` | The target schema name. |
| `kind` | `Optional[str]` | `None` | ``"hnsw"`` or ``"ivfflat"``. |

Raises:

- `ValueError` — For an unknown ``kind`` or an unsafe ``schema`` name.

## Function `ensure_schema`

Idempotently create/migrate the ``graphindex.*`` schema.

Safe to call on every store initialization: a second call against an
already-migrated schema is a no-op beyond the version-stamp upsert. A
session-level advisory lock, taken before the transaction opens,
serialises concurrent first uses of the same schema, and the
post-migration block creates the GIN index on
``node_versions.domain_tags``.

`ensure_schema(pool: asyncpg.Pool, schema: str = DEFAULT_PG_SCHEMA) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `asyncpg.Pool` |  | An asyncpg connection pool (see ``create_pg_pool``). |
| `schema` | `str` | `DEFAULT_PG_SCHEMA` | The target schema name. |

Raises:

- `ValueError` — When ``schema`` is not a safe SQL identifier.

## Attribute `logger`

## Function `resolve_pg_settings`

Resolve ``GRAPHINDEX_PG_*`` settings at call time.

Precedence (via ``resolve_setting``): explicit argument, environment,
navconfig, default. No framework default DSN is applied here; a caller
that owns one passes it explicitly as ``dsn``.

`resolve_pg_settings(*, dsn: Optional[str] = None, schema: Optional[str] = None) -> PgSettings`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `Optional[str]` | `None` | Explicit DSN override. |
| `schema` | `Optional[str]` | `None` | Explicit schema-name override. |

Returns: `PgSettings` — The resolved settings.

Raises:

- `ValueError` — When the resolved schema name is not a safe identifier.

## Function `resolve_regconfig`

Resolve the FTS regconfig for a namespace via longest-prefix match.

`resolve_regconfig(namespace: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `str` |  | A node/edge namespace such as ``"legal:core"`` or ``"sym:python"``. |

Returns: `str` — The configured regconfig name, or ``"simple"`` when no prefix in ``GRAPHINDEX_FTS_REGCONFIG`` matches.

## Function `tenant_schema_name`

Return the schema that isolates one tenant: ``graphindex_<name>_<hash>``.

The name is the tenant id in lower case with every other character as ``_`` (at most 40). The hash is the first 8 hex
digits of the SHA-256 of the id, and keeps apart tenants whose names look alike. The result has at most 60 characters,
under the limit of Postgres (63).

`tenant_schema_name(tenant_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | The tenant identifier. |

Returns: `str` — A schema name accepted by :func:`validate_schema_name`.

Raises:

- `ValueError` — When ``tenant_id`` is empty.

## Function `validate_embedding_dim`

Reject a vector whose length does not match the configured dimension.

`validate_embedding_dim(vector: list[float], *, dim: Optional[int] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `vector` | `list[float]` |  | The embedding to validate. |
| `dim` | `Optional[int]` | `None` | Expected dimension; defaults to ``GRAPHINDEX_EMBEDDING_DIM``. |

Raises:

- `ValueError` — When ``len(vector) != dim``.

## Function `validate_schema_name`

Reject a schema name that is not a safe, unquoted SQL identifier.

`validate_schema_name(schema: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `str` |  | The schema name to validate. |

Raises:

- `ValueError` — When ``schema`` does not match ``^[a-z_][a-z0-9_]*$``.
