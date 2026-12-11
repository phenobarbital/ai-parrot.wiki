# parrot.knowledge.ontology.vocabulary.closure

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/ontology/vocabulary/closure.py)

Hierarchy closure, cycle detection and owl:inverseOf materialisation (FEAT-824).

Pure functions over picklable models; safe to run in a process pool.

## Alias `ClosureRow`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ClosureRow`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Attribute `FAMILY_PREDICATES`

Type: `dict[str, str]`

## Attribute `OWL`

## Attribute `OWL_INVERSE_OF`

## Attribute `PARROT_NS`

## Alias `ParsedRelation`

Re-exported from [`parrot.knowledge.ontology.vocabulary.contracts.ParsedRelation`](API-Reference-parrot.knowledge.ontology.vocabulary.contracts).

## Attribute `RDFS`

## Attribute `SKOS`

## Function `build_closure`

Transitive closure per family over a DAG, including the depth-0 row of every IRI.

Precondition: no family has a cycle (validation runs first).

`build_closure(relations: Sequence[ParsedRelation], iris: Iterable[str]) -> list[ClosureRow]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `relations` | `Sequence[ParsedRelation]` |  |  |
| `iris` | `Iterable[str]` |  |  |

Returns: `list[ClosureRow]`

## Function `find_cycle`

One cycle in a hierarchy family as a list of IRIs (first IRI repeated at the end), or None.

`find_cycle(relations: Sequence[ParsedRelation], family: str) -> list[str] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `relations` | `Sequence[ParsedRelation]` |  |  |
| `family` | `str` |  |  |

Returns: `list[str] | None`

## Function `materialise_inverses`

Relations implied by owl:inverseOf, each with inferred=True.

`materialise_inverses(relations: Sequence[ParsedRelation]) -> list[ParsedRelation]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `relations` | `Sequence[ParsedRelation]` |  | Parsed relations; only asserted (``inferred=False``) ones are considered. |

Returns: `list[ParsedRelation]` — Inferred relations sorted by (subject, predicate, object); already asserted ones are not repeated.
