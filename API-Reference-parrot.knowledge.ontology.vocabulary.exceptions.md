# parrot.knowledge.ontology.vocabulary.exceptions

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/ontology/vocabulary/exceptions.py)

Typed errors of the ontology vocabulary store (FEAT-824).

## Alias `OntologyError`

Re-exported from [`parrot.knowledge.ontology.exceptions.OntologyError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Class `OntologyNotFound`

The ontology_id is not registered.

## Class `OntologyValidationError`

Publication rejected; ``issues`` holds every ValidationIssue.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issues` | `Sequence[ValidationIssue]` |  |  |

## Class `OntologyVersionNotFound`

as_of names a version that was never published, or one a snapshot does not hold.

## Class `PublishConflict`

The base version kept moving; bounded retries were exhausted.

## Alias `ValidationIssue`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ValidationIssue`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Class `VocabularyError`

Base class for vocabulary-store errors.
