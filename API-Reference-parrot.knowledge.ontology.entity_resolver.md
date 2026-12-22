# parrot.knowledge.ontology.entity_resolver

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/ontology/entity_resolver.py)

Entity extraction and resolution for the ontology pipeline (FEAT-158).

Converts natural-language entity mentions (e.g., "Jesús") to graph ``_id``s
using one of four pluggable strategies:

- ``exact_id_match``: exact filter on the entity's key field.
- ``fuzzy_name_match``: case-insensitive name filter.
- ``ai_assisted``: fuzzy shortlist + LLM ranking (requires ``llm_client``).
- ``hybrid_concept_match``: 3-stage cascade (synonym → vector → LLM) with
  multi-concept conjunction parsing (FEAT-159).

Typed exceptions (``EntityAmbiguityError``, ``EntityNotFoundError``) are
raised so the Mixin can translate them to appropriate ``ContextEnvelope`` states.

**Default-deny on ambiguity**: when ``ambiguity_strategy=ask_user`` or ``fail``,
multiple candidates always raise ``EntityAmbiguityError``.

## Attribute `CONJUNCTION_RE`

## Class `EntityAmbiguityError`

Raised when multiple candidates match and the strategy is ``ask_user``
or ``fail``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rule_name` | `str` |  |  |
| `mention` | `str` |  |  |
| `candidates` | `list[dict[str, Any]]` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `rule_name` |  | Name of the entity extraction rule that triggered this error. |
| `mention` |  | The extracted mention string. |
| `candidates` |  | List of candidate dicts from the graph (each has ``_id``). |

## Alias `EntityExtractionRule`

Re-exported from [`parrot.knowledge.ontology.schema.EntityExtractionRule`](API-Reference-parrot.knowledge.ontology.schema).

## Class `EntityNotFoundError`

Raised when no candidates match a required entity extraction rule.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rule_name` | `str` |  |  |
| `mention` | `str \| None` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `rule_name` |  | Name of the entity extraction rule that triggered this error. |
| `mention` |  | The extracted mention string, or ``None`` if extraction failed. |

## Class `EntityResolver`

Extracts named-entity mentions from a query and resolves them to graph
``_id``s using per-rule strategies.

Designed to sit between ``OntologyIntentResolver.resolve()`` and the
typed traversal store in the ``ontology_process`` pipeline.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `graph_store` | `OntologyTraversalStore` |  | Typed traversal store for entity lookups. |
| `ontology` | `MergedOntology` |  | Merged ontology to discover entity collection names. |
| `llm_client` | `Any \| None` | `None` | Optional LLM client; required for ``ai_assisted`` resolver. |
| `vector_store` | `Any \| None` | `None` | Optional PgVectorStore for ``hybrid_concept_match`` vector search stage.  When ``None``, stage 2 is skipped. |
| `concept_instances` | `list[Any] \| None` | `None` | Optional list of concept objects/dicts for synonym matching in ``hybrid_concept_match`` stage 1.  Each item must expose ``concept_id``, ``label``, and ``synonyms`` (duck-typing). When ``None``, stage 1 is skipped and resolution goes directly to vector search. |

### Method `EntityResolver.extract_and_resolve`

Extract entity mentions from ``query`` and resolve each to a graph ``_id``.

For each rule in ``pattern.entity_extraction``:
1. Extract the mention from the query (heuristic or LLM-assisted).
2. Resolve candidates via the rule's strategy.
3. Apply ambiguity handling or pick logic.
4. Return the winning ``_id``.

`extract_and_resolve(pattern: TraversalPattern, query: str, user_context: dict[str, Any], tenant_id: str) -> dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pattern` | `TraversalPattern` |  | The matched ``TraversalPattern`` with ``entity_extraction``. |
| `query` | `str` |  | The user's natural-language query. |
| `user_context` | `dict[str, Any]` |  | Session data (``user_id``, ``department``, ``manager_id``, etc.). |
| `tenant_id` | `str` |  | Tenant identifier for graph-store scoping. |

Returns: `dict[str, str]` — Mapping of ``rule_name`` → resolved graph ``_id``.

Raises:

- `EntityAmbiguityError` — When multiple candidates match and the rule's
``ambiguity_strategy`` is ``ask_user`` or ``fail``, or when
``use_context`` re-ranking still yields multiple equally-ranked
candidates.
- `EntityNotFoundError` — When no candidates match and ``rule.required``
is ``True``.
- `NotImplementedError` — When ``rule.resolver == "hybrid_concept_match"``
(reserved for FEAT-concept-document-authority).

## Alias `MergedOntology`

Re-exported from [`parrot.knowledge.ontology.schema.MergedOntology`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `OntologyTraversalStore`

Re-exported from [`parrot.knowledge.ontology.contracts.OntologyTraversalStore`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `TraversalPattern`

Re-exported from [`parrot.knowledge.ontology.schema.TraversalPattern`](API-Reference-parrot.knowledge.ontology.schema).
