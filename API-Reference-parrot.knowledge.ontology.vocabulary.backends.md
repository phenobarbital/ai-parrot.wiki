# parrot.knowledge.ontology.vocabulary.backends

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/ontology/vocabulary/backends.py)

Name-keyed registry of vocabulary-store backends with lazy factories (FEAT-824).

## Alias `OntologyStore`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.OntologyStore`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Class `VocabularyBackendSpec`

Registry entry for a lazily imported vocabulary backend factory.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `factory` | `str` |  |  |
| `required_options` | `tuple[str, ...]` | `()` |  |
| `extra` | `str \| None` | `None` |  |

## Function `create_ontology_store`

Build a vocabulary store using a registered backend factory.

`create_ontology_store(backend: str | None = None, **options: Any) -> OntologyStore`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `str \| None` | `None` | Registered backend name. When omitted, resolve ``ONTOLOGY_BACKEND``. |
| `**options` | `Any` | `{}` | Options passed to the selected backend factory. |

Returns: `OntologyStore` — The constructed ontology store.

Raises:

- `ValueError` — If the backend is unknown or a required option is missing.
- `ImportError` — If an optional backend driver is absent.

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).

## Function `register_vocabulary_backend`

Register or replace a backend specification.

`register_vocabulary_backend(spec: VocabularyBackendSpec) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `VocabularyBackendSpec` |  | Backend specification stored under its name. |

## Function `vocabulary_backend_names`

Return registered names in registration order.

`vocabulary_backend_names() -> tuple[str, ...]`

Returns: `tuple[str, ...]`
