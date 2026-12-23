# parrot.stores.lancedb_filters

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-embeddings/src/parrot/stores/lancedb_filters.py)

Typed predicate compiler for declared LanceDB metadata fields.

Pure string construction over a validated projection. Never interpolates an
unchecked identifier and never accepts a caller-supplied ``where`` expression.

## Class `FilterCompilationError`

Raised for unknown fields, bad operators, mixed lists or unsafe literals.

## Alias `LanceDBConfig`

Re-exported from [`parrot.stores.lancedb_models.LanceDBConfig`](API-Reference-parrot.stores.lancedb_models).

## Attribute `PARENT_DOCUMENT_TYPES`

## Alias `STANDARD_BOOL_FIELDS`

Re-exported from [`parrot.stores.lancedb_models.STANDARD_BOOL_FIELDS`](API-Reference-parrot.stores.lancedb_models).

## Alias `STANDARD_STRING_FIELDS`

Re-exported from [`parrot.stores.lancedb_models.STANDARD_STRING_FIELDS`](API-Reference-parrot.stores.lancedb_models).

## Function `combine`

AND-join the non-empty clauses, or return None when all are empty.

`combine(*clauses: str | None) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*clauses` | `str \| None` | `()` |  |

Returns: `str | None`

## Function `compile_metadata_filter`

Compile a conjunctive predicate, or return None for no metadata restriction.

`compile_metadata_filter(filters: dict[str, Any] | None, config: LanceDBConfig) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filters` | `dict[str, Any] \| None` |  |  |
| `config` | `LanceDBConfig` |  |  |

Returns: `str | None`

Raises:

- `FilterCompilationError` — unknown field, undeclared operator, raw SQL,
mixed-type list, list containing null, or a non-finite value.

## Function `parent_exclusion_clause`

Predicate excluding parents unless ``include_parents=True``.

A row is excluded when ``is_full_document`` is explicitly true, OR
``document_type`` is explicitly one of ``PARENT_DOCUMENT_TYPES``. Rows
with MISSING (NULL) markers stay visible. An ``is_chunk=True`` marker
is never consulted here, so it cannot override an explicit parent
marker — this follows the base-class documentation
(`packages/ai-parrot/src/parrot/stores/abstract.py:258`), not
PostgreSQL's stricter marker implementation.

`parent_exclusion_clause() -> str`

Returns: `str`
