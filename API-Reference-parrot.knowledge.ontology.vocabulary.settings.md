# parrot.knowledge.ontology.vocabulary.settings

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/ontology/vocabulary/settings.py)

ONTOLOGY_* settings for the vocabulary store, resolved at call time (FEAT-824).

## Class `OntologyStoreSettings`

Resolved ONTOLOGY_* settings (spec section 2 settings table).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `str` | `'postgres'` |  |
| `dsn` | `str \| None` | `None` |  |
| `schema_name` | `str` | `'ontology_store'` |  |
| `embedding_dim` | `int` | `1024` |  |
| `ann_index_kind` | `str` | `'hnsw'` |  |
| `snapshot_dir` | `Path` | `Path('~/.parrot/ontology')` |  |
| `snapshot_url` | `str \| None` | `None` |  |
| `default_lang` | `str` | `'es'` |  |

## Function `resolve_ontology_settings`

Resolve settings via explicit values, environment, navconfig, then defaults.

`resolve_ontology_settings(*, backend: str | None = None, dsn: str | None = None, schema: str | None = None) -> OntologyStoreSettings`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `str \| None` | `None` | Explicit backend override. |
| `dsn` | `str \| None` | `None` | Explicit PostgreSQL DSN override. |
| `schema` | `str \| None` | `None` | Explicit PostgreSQL schema override. |

Returns: `OntologyStoreSettings` — The resolved and validated ontology-store settings.

Raises:

- `ValueError` — When the schema name is not a plain SQL identifier, or the
ANN index kind is not ``hnsw`` or ``ivfflat``.
