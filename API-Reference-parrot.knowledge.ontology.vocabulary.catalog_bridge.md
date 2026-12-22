# parrot.knowledge.ontology.vocabulary.catalog_bridge

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/ontology/vocabulary/catalog_bridge.py)

Publish a tenant's reviewed concept catalog into the vocabulary store (FEAT-824).

## Class `CatalogVocabularyPublisher`

Publishes a tenant's reviewed concept catalog as the ontology 'tenant.<tenant_id>'.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pg_pool` | `Any` |  | asyncpg-compatible pool for read-only catalog queries. |
| `publisher` | `OntologyPublisher` |  | Vocabulary publishing backend. |
| `default_lang` | `str \| None` | `None` | Optional language tag used for catalog labels. |

### Method `CatalogVocabularyPublisher.publish_tenant`

Read approved catalog data and publish one tenant vocabulary version.

`publish_tenant(tenant_id: str) -> PublishResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant whose approved catalog is published. |

Returns: `PublishResult` — The vocabulary publication result.

## Alias `ConceptRow`

Re-exported from [`parrot.knowledge.ontology.concept_catalog.models.ConceptRow`](API-Reference-parrot.knowledge.ontology.concept_catalog.models).

## Attribute `FRAMEWORK_NS`

## Alias `IsaEdgeRow`

Re-exported from [`parrot.knowledge.ontology.concept_catalog.models.IsaEdgeRow`](API-Reference-parrot.knowledge.ontology.concept_catalog.models).

## Alias `OntologyContent`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.OntologyContent`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `OntologyPublisher`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.OntologyPublisher`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `PARROT_NS`

Re-exported from [`parrot.knowledge.ontology.vocabulary.closure.PARROT_NS`](API-Reference-parrot.knowledge.ontology.vocabulary.closure).

## Alias `ParsedConcept`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ParsedConcept`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `ParsedLabel`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ParsedLabel`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `ParsedRelation`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ParsedRelation`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `ParsedStatement`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ParsedStatement`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `PublishResult`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.PublishResult`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `SKOS`

Re-exported from [`parrot.knowledge.ontology.vocabulary.closure.SKOS`](API-Reference-parrot.knowledge.ontology.vocabulary.closure).

## Function `content_from_catalog`

Project approved tenant catalog rows into vocabulary content.

`content_from_catalog(tenant_id: str, concepts: Sequence[ConceptRow], edges: Sequence[IsaEdgeRow], *, default_lang: str) -> OntologyContent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant whose catalog is being projected. |
| `concepts` | `Sequence[ConceptRow]` |  | Catalog concept rows, of which approved rows for the tenant are projected. |
| `edges` | `Sequence[IsaEdgeRow]` |  | Catalog is-a rows, of which approved rows for projected children are projected. |
| `default_lang` | `str` |  | Language tag assigned to preferred and alternate labels. |

Returns: `OntologyContent` — Deterministically ordered vocabulary content for the tenant.

## Alias `resolve_ontology_settings`

Re-exported from [`parrot.knowledge.ontology.vocabulary.settings.resolve_ontology_settings`](API-Reference-parrot.knowledge.ontology.vocabulary.settings).

## Function `tenant_base_iri`

Return the base IRI for a validated tenant id.

`tenant_base_iri(tenant_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant identifier to encode in the IRI. |

Returns: `str` — The tenant vocabulary base IRI.

## Function `tenant_ontology_id`

Return the vocabulary ontology id for a validated tenant id.

`tenant_ontology_id(tenant_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant identifier composed of ASCII letters, digits, dots, underscores, or hyphens. |

Returns: `str` — The tenant-scoped ontology identifier.

Raises:

- `ValueError` — If ``tenant_id`` contains unsupported characters.
