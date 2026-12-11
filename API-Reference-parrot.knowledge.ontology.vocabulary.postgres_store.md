# parrot.knowledge.ontology.vocabulary.postgres_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/ontology/vocabulary/postgres_store.py)

OntologyStore over PostgreSQL versioned rows (FEAT-824).

## Alias `ClosureFamily`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ClosureFamily`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `ConceptRef`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ConceptRef`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `OntologyNotFound`

Re-exported from [`parrot.knowledge.ontology.vocabulary.exceptions.OntologyNotFound`](API-Reference-parrot.knowledge.ontology.vocabulary.exceptions).

## Alias `OntologyStore`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.OntologyStore`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `OntologyVersionNotFound`

Re-exported from [`parrot.knowledge.ontology.vocabulary.exceptions.OntologyVersionNotFound`](API-Reference-parrot.knowledge.ontology.vocabulary.exceptions).

## Class `PostgresOntologyStore`

OntologyStore over PostgreSQL. Each call captures one version and reads only at it.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `Any` |  |  |
| `schema` | `str \| None` | `None` |  |
| `dsn` | `str \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `backend_name` | `str` |  |
| `TRGM_THRESHOLD` | `float` |  |
| `RRF_K` | `int` |  |
| `MAX_HOPS` | `int` |  |

### Method `PostgresOntologyStore.version`

Current published version; 0 when registered but never published. Raises OntologyNotFound.

`version(ontology_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology_id` | `str` |  |  |

Returns: `int`

### Method `PostgresOntologyStore.status`

Version, backend name and whether the data may be behind the central store.

`status(ontology_id: str) -> StoreStatus`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology_id` | `str` |  |  |

Returns: `StoreStatus`

### Method `PostgresOntologyStore.get`

Concept visible at `as_of` (default: current). None when the IRI is not visible.

Raises OntologyVersionNotFound.

`get(ontology_id: str, iri: str, *, as_of: int | None = None) -> ConceptRef | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology_id` | `str` |  |  |
| `iri` | `str` |  |  |
| `as_of` | `int \| None` | `None` |  |

Returns: `ConceptRef | None`

### Method `PostgresOntologyStore.resolve`

Hybrid lookup (exact, trigram, vector) fused with RRF; deprecated concepts are excluded.

`resolve(ontology_id: str, term: str, *, lang: str | None = None, k: int = 10, kinds: Sequence[str] | None = None, embedding: Sequence[float] | None = None) -> list[Resolution]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology_id` | `str` |  |  |
| `term` | `str` |  |  |
| `lang` | `str \| None` | `None` |  |
| `k` | `int` | `10` |  |
| `kinds` | `Sequence[str] \| None` | `None` |  |
| `embedding` | `Sequence[float] \| None` | `None` |  |

Returns: `list[Resolution]`

### Method `PostgresOntologyStore.expand`

Closure of `iris` at one version; it always contains the input IRIs.

`expand(ontology_id: str, iris: Sequence[str], *, family: ClosureFamily = 'subclass', direction: Literal['down', 'up', 'both'] = 'down', max_depth: int | None = None, include_deprecated: bool = False, as_of: int | None = None) -> set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology_id` | `str` |  |  |
| `iris` | `Sequence[str]` |  |  |
| `family` | `ClosureFamily` | `'subclass'` |  |
| `direction` | `Literal['down', 'up', 'both']` | `'down'` |  |
| `max_depth` | `int \| None` | `None` |  |
| `include_deprecated` | `bool` | `False` |  |
| `as_of` | `int \| None` | `None` |  |

Returns: `set[str]`

### Method `PostgresOntologyStore.neighbors`

Outbound asserted and inferred `(predicate, object_iri)` pairs.

`neighbors(ontology_id: str, iri: str, predicate: str | None = None, *, as_of: int | None = None) -> list[tuple[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology_id` | `str` |  |  |
| `iri` | `str` |  |  |
| `predicate` | `str \| None` | `None` |  |
| `as_of` | `int \| None` | `None` |  |

Returns: `list[tuple[str, str]]`

### Method `PostgresOntologyStore.canonical`

Map each IRI to its live replacement (cycle-safe, at most 16 hops); unchanged IRIs are omitted.

`canonical(ontology_id: str, iris: Sequence[str]) -> dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology_id` | `str` |  |  |
| `iris` | `Sequence[str]` |  |  |

Returns: `dict[str, str]`

### Method `PostgresOntologyStore.export`

Serialise the asserted graph visible at `as_of`.

`export(ontology_id: str, fmt: Literal['turtle', 'jsonld'] = 'turtle', *, as_of: int | None = None) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology_id` | `str` |  |  |
| `fmt` | `Literal['turtle', 'jsonld']` | `'turtle'` |  |
| `as_of` | `int \| None` | `None` |  |

Returns: `bytes`

### Method `PostgresOntologyStore.close`

Release connections and file handles.

`close() -> None`

### Method `PostgresOntologyStore.load_version`

Everything visible at one version — rows, closure, embeddings — for build_snapshot.

`load_version(ontology_id: str, version: int | None = None) -> VersionContent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology_id` | `str` |  |  |
| `version` | `int \| None` | `None` |  |

Returns: `VersionContent`

## Alias `Resolution`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.Resolution`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `StoreStatus`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.StoreStatus`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `VersionContent`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.VersionContent`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `content_checksum`

Re-exported from [`parrot.knowledge.ontology.vocabulary.turtle.content_checksum`](API-Reference-parrot.knowledge.ontology.vocabulary.turtle).

## Alias `create_ontology_pg_pool`

Re-exported from [`parrot.knowledge.ontology.vocabulary.pg_schema.create_ontology_pg_pool`](API-Reference-parrot.knowledge.ontology.vocabulary.pg_schema).

## Alias `read_content`

Re-exported from [`parrot.knowledge.ontology.vocabulary._rows.read_content`](API-Reference-parrot.knowledge.ontology.vocabulary._rows).

## Alias `resolve_ontology_settings`

Re-exported from [`parrot.knowledge.ontology.vocabulary.settings.resolve_ontology_settings`](API-Reference-parrot.knowledge.ontology.vocabulary.settings).

## Alias `serialize`

Re-exported from [`parrot.knowledge.ontology.vocabulary.turtle.serialize`](API-Reference-parrot.knowledge.ontology.vocabulary.turtle).

## Alias `vector_literal`

Re-exported from [`parrot.knowledge.ontology.vocabulary.pg_schema.vector_literal`](API-Reference-parrot.knowledge.ontology.vocabulary.pg_schema).
