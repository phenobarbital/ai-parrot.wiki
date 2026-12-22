# parrot.knowledge.ontology.vocabulary.turtle

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/ontology/vocabulary/turtle.py)

Turtle ⇄ OntologyContent mapping, canonical form and checksum (FEAT-824).

Pure, synchronous functions; rdflib is imported inside them.

## Attribute `DCTERMS`

## Attribute `KIND_BY_TYPE`

Type: `dict[str, str]`

## Attribute `LABEL_KIND_BY_PREDICATE`

Type: `dict[str, str]`

## Alias `OWL`

Re-exported from [`parrot.knowledge.ontology.vocabulary.closure.OWL`](API-Reference-parrot.knowledge.ontology.vocabulary.closure).

## Alias `OntologyContent`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.OntologyContent`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `OntologyValidationError`

Re-exported from [`parrot.knowledge.ontology.vocabulary.exceptions.OntologyValidationError`](API-Reference-parrot.knowledge.ontology.vocabulary.exceptions).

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

## Alias `PublishDiff`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.PublishDiff`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `RDFS`

Re-exported from [`parrot.knowledge.ontology.vocabulary.closure.RDFS`](API-Reference-parrot.knowledge.ontology.vocabulary.closure).

## Attribute `RDF_TYPE`

## Alias `SKOS`

Re-exported from [`parrot.knowledge.ontology.vocabulary.closure.SKOS`](API-Reference-parrot.knowledge.ontology.vocabulary.closure).

## Alias `ValidationIssue`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ValidationIssue`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Function `canonical_ntriples`

Return sorted N-Triples of the asserted graph, excluding inferred relations.

`canonical_ntriples(content: OntologyContent) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `OntologyContent` |  |  |

Returns: `bytes`

## Function `content_checksum`

Return the SHA-256 hex digest of the canonical asserted graph.

`content_checksum(content: OntologyContent) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `OntologyContent` |  |  |

Returns: `str`

## Function `diff_content`

Return the row-level difference from ``base`` to ``candidate``.

`diff_content(base: OntologyContent | None, candidate: OntologyContent) -> PublishDiff`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base` | `OntologyContent \| None` |  | Existing published content, or ``None`` for the first publication. |
| `candidate` | `OntologyContent` |  | Content proposed for publication. |

Returns: `PublishDiff` — Added and changed concepts, new deprecations, and asserted relation counts.

## Function `parse_turtle`

Parse Turtle into rows according to the vocabulary mapping rules.

`parse_turtle(turtle: bytes, *, base_iri: str, default_lang: str) -> OntologyContent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turtle` | `bytes` |  | UTF-8 Turtle document. |
| `base_iri` | `str` |  | Base IRI used to resolve relative IRIs and stored on the result. |
| `default_lang` | `str` |  | Language assigned to label literals without a language tag. |

Returns: `OntologyContent` — Deterministically ordered ontology content.

Raises:

- `OntologyValidationError` — If parsing fails or the graph contains a blank node.

## Function `serialize`

Serialize the asserted graph as Turtle or JSON-LD.

`serialize(content: OntologyContent, fmt: Literal['turtle', 'jsonld']) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `OntologyContent` |  |  |
| `fmt` | `Literal['turtle', 'jsonld']` |  |  |

Returns: `bytes`

## Function `statement_object_hash`

Return the SHA-256 of a statement object's canonical JSON representation.

`statement_object_hash(obj: Mapping[str, Any]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `obj` | `Mapping[str, Any]` |  |  |

Returns: `str`

## Function `validate_content`

Validate bundled SHACL shapes, optional shapes, and Parrot rules.

`validate_content(content: OntologyContent, *, previous_iris: frozenset[str] = frozenset(), shapes: bytes | None = None) -> list[ValidationIssue]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `OntologyContent` |  | Candidate ontology content to validate. |
| `previous_iris` | `frozenset[str]` | `frozenset()` | Concept IRIs in the version being replaced. |
| `shapes` | `bytes \| None` | `None` | Optional caller-provided SHACL Turtle shapes. |

Returns: `list[ValidationIssue]` — Every validation issue, sorted by code and subject. An empty list means valid.
