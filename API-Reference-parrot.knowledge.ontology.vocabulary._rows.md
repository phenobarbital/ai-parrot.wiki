# parrot.knowledge.ontology.vocabulary._rows

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/ontology/vocabulary/_rows.py)

Shared PostgreSQL readers for one visible ontology version (FEAT-824).

## Alias `ClosureRow`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ClosureRow`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `OntologyContent`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.OntologyContent`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `ParsedConcept`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ParsedConcept`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `ParsedLabel`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ParsedLabel`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `ParsedRelation`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ParsedRelation`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Alias `ParsedStatement`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ParsedStatement`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Function `read_content`

Read all rows visible for an ontology at one published version.

`read_content(conn: asyncpg.Connection[Any], schema: str, ontology_id: str, version: int) -> tuple[OntologyContent, list[ClosureRow], dict[str, list[float]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `asyncpg.Connection[Any]` |  | Open PostgreSQL connection. |
| `schema` | `str` |  | Validated ontology schema name. |
| `ontology_id` | `str` |  | Registered ontology identifier. |
| `version` | `int` |  | Published version to materialize. |

Returns: `tuple[OntologyContent, list[ClosureRow], dict[str, list[float]]]` — Content, closure rows and concept embeddings at ``version``.

## Function `visible_iris`

Return concept IRIs visible at one published version.

`visible_iris(conn: asyncpg.Connection[Any], schema: str, ontology_id: str, version: int) -> frozenset[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conn` | `asyncpg.Connection[Any]` |  |  |
| `schema` | `str` |  |  |
| `ontology_id` | `str` |  |  |
| `version` | `int` |  |  |

Returns: `frozenset[str]`
