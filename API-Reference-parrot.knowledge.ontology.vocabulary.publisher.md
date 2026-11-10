# parrot.knowledge.ontology.vocabulary.publisher

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/ontology/vocabulary/publisher.py)

Serialised, append-only publication of ontology versions to PostgreSQL (FEAT-824).

## Alias `EmbedFn`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.EmbedFn`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `OntologyContent`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.OntologyContent`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `OntologyNotFound`

Re-exported from [`parrot.knowledge.ontology.vocabulary.exceptions.OntologyNotFound`](API-Reference-parrot.knowledge.ontology.vocabulary.exceptions).

## Alias `OntologyValidationError`

Re-exported from [`parrot.knowledge.ontology.vocabulary.exceptions.OntologyValidationError`](API-Reference-parrot.knowledge.ontology.vocabulary.exceptions).

## Alias `ParsedLabel`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ParsedLabel`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `ParsedRelation`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ParsedRelation`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `ParsedStatement`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ParsedStatement`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Class `PostgresOntologyPublisher`

Serialised, append-only publication of ontology versions.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | `asyncpg.Pool` |  |  |
| `schema` | `str \| None` | `None` |  |
| `embed` | `EmbedFn \| None` | `None` |  |
| `executor` | `concurrent.futures.Executor \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `MAX_PUBLISH_RETRIES` | `int` |  |

### Method `PostgresOntologyPublisher.ensure_ontology`

Register an ontology at version zero, checking immutable base IRI identity.

`ensure_ontology(ontology_id: str, *, base_iri: str, title: str | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology_id` | `str` |  |  |
| `base_iri` | `str` |  |  |
| `title` | `str \| None` | `None` |  |

### Method `PostgresOntologyPublisher.publish`

Parse Turtle in the executor and publish the resulting content.

`publish(ontology_id: str, turtle: bytes, *, notes: str = '', shapes: bytes | None = None) -> PublishResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology_id` | `str` |  |  |
| `turtle` | `bytes` |  |  |
| `notes` | `str` | `''` |  |
| `shapes` | `bytes \| None` | `None` |  |

Returns: `PublishResult`

### Method `PostgresOntologyPublisher.publish_content`

Validate, diff against the current version, and append a new version when changed.

`publish_content(ontology_id: str, content: OntologyContent, *, notes: str = '', carry_forward_missing: bool = False) -> PublishResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology_id` | `str` |  |  |
| `content` | `OntologyContent` |  |  |
| `notes` | `str` | `''` |  |
| `carry_forward_missing` | `bool` | `False` |  |

Returns: `PublishResult`

### Method `PostgresOntologyPublisher.close`

Shut down the executor this instance created; the pool belongs to the caller.

`close() -> None`

## Alias `PublishConflict`

Re-exported from [`parrot.knowledge.ontology.vocabulary.exceptions.PublishConflict`](API-Reference-parrot.knowledge.ontology.vocabulary.exceptions).

## Alias `PublishDiff`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.PublishDiff`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `PublishResult`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.PublishResult`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `build_closure`

Re-exported from [`parrot.knowledge.ontology.vocabulary.closure.build_closure`](API-Reference-parrot.knowledge.ontology.vocabulary.closure).

## Alias `canonical_ntriples`

Re-exported from [`parrot.knowledge.ontology.vocabulary.turtle.canonical_ntriples`](API-Reference-parrot.knowledge.ontology.vocabulary.turtle).

## Alias `content_checksum`

Re-exported from [`parrot.knowledge.ontology.vocabulary.turtle.content_checksum`](API-Reference-parrot.knowledge.ontology.vocabulary.turtle).

## Alias `diff_content`

Re-exported from [`parrot.knowledge.ontology.vocabulary.turtle.diff_content`](API-Reference-parrot.knowledge.ontology.vocabulary.turtle).

## Alias `materialise_inverses`

Re-exported from [`parrot.knowledge.ontology.vocabulary.closure.materialise_inverses`](API-Reference-parrot.knowledge.ontology.vocabulary.closure).

## Alias `parse_turtle`

Re-exported from [`parrot.knowledge.ontology.vocabulary.turtle.parse_turtle`](API-Reference-parrot.knowledge.ontology.vocabulary.turtle).

## Alias `read_content`

Re-exported from [`parrot.knowledge.ontology.vocabulary._rows.read_content`](API-Reference-parrot.knowledge.ontology.vocabulary._rows).

## Alias `resolve_ontology_settings`

Re-exported from [`parrot.knowledge.ontology.vocabulary.settings.resolve_ontology_settings`](API-Reference-parrot.knowledge.ontology.vocabulary.settings).

## Alias `statement_object_hash`

Re-exported from [`parrot.knowledge.ontology.vocabulary.turtle.statement_object_hash`](API-Reference-parrot.knowledge.ontology.vocabulary.turtle).

## Alias `validate_content`

Re-exported from [`parrot.knowledge.ontology.vocabulary.turtle.validate_content`](API-Reference-parrot.knowledge.ontology.vocabulary.turtle).

## Alias `validate_schema_name`

Re-exported from [`parrot.knowledge.ontology.vocabulary.pg_schema.validate_schema_name`](API-Reference-parrot.knowledge.ontology.vocabulary.pg_schema).

## Alias `vector_literal`

Re-exported from [`parrot.knowledge.ontology.vocabulary.pg_schema.vector_literal`](API-Reference-parrot.knowledge.ontology.vocabulary.pg_schema).

## Alias `visible_iris`

Re-exported from [`parrot.knowledge.ontology.vocabulary._rows.visible_iris`](API-Reference-parrot.knowledge.ontology.vocabulary._rows).
