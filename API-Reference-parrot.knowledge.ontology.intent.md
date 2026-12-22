# parrot.knowledge.ontology.intent

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/ontology/intent.py)

Dual-path intent resolution for ontology graph RAG.

.. deprecated::
    ``OntologyIntentResolver`` is soft-deprecated in favour of
    :class:`parrot.bots.mixins.intent_router.IntentRouterMixin`, which provides
    unified routing across datasets, tools, vector stores, and graph sources.
    ``OntologyIntentResolver`` remains available and functional but is now a
    single-source sub-strategy within the broader intent routing framework.
    It will not be removed in the foreseeable future.

## Class `IntentDecision`

Structured output from LLM intent classification.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `action` | `Literal['graph_query', 'vector_only']` |  |  |
| `pattern` | `str \| None` | `None` |  |
| `query` | `str \| None` | `None` |  |
| `suggested_post_action` | `str \| None` | `None` |  |

## Alias `MergedOntology`

Re-exported from [`parrot.knowledge.ontology.schema.MergedOntology`](API-Reference-parrot.knowledge.ontology.schema).

## Class `OntologyIntentResolver`

Resolve user queries into graph traversal intents.

Two resolution paths:

**Fast path** (deterministic, ~0ms):
    Scans query for keywords matching ``trigger_intents`` in traversal
    patterns. If match found, immediately returns the predefined pattern.

**LLM path** (~200-800ms):
    Sends query + ontology schema to LLM for classification using
    structured output. LLM either selects a known pattern or generates
    dynamic AQL.

The fast path is tried first. If no match, the LLM path is used.
If neither matches, returns ``vector_only``.

.. deprecated::
    Prefer :class:`parrot.bots.mixins.intent_router.IntentRouterMixin`
    as the primary routing mechanism. ``OntologyIntentResolver`` is now a
    sub-strategy within the intent router's ``GRAPH_PAGEINDEX`` path.
    It remains functional and will not be removed in the foreseeable future.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology` | `MergedOntology` |  | The merged ontology for this tenant. |
| `llm_client` | `Any` | `None` | LLM client for the LLM path (optional — fast path works without it). |
| `dialect` | `str` | `'aql'` | Query dialect of dynamic queries (default ``aql``). |

### Method `OntologyIntentResolver.resolve`

Resolve a user query into an intent.

`resolve(query: str, user_context: dict[str, Any]) -> ResolvedIntent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The user's natural language query. |
| `user_context` | `dict[str, Any]` |  | Session data (user_id, tenant, etc.) needed to populate AQL bind variables. |

Returns: `ResolvedIntent` — ResolvedIntent indicating graph_query or vector_only.

## Alias `QueryValidationError`

Re-exported from [`parrot.knowledge.ontology.exceptions.QueryValidationError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `ResolvedIntent`

Re-exported from [`parrot.knowledge.ontology.schema.ResolvedIntent`](API-Reference-parrot.knowledge.ontology.schema).

## Attribute `logger`

## Alias `validate_query`

Re-exported from [`parrot.knowledge.ontology.validators.validate_query`](API-Reference-parrot.knowledge.ontology.validators).
