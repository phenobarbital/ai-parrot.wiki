# parrot.registry.routing.ontology_signal

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/registry/routing/ontology_signal.py)

Ontology Pre-Annotator adapter (FEAT-111 Module 5).

Wraps ``OntologyIntentResolver`` — which is soft-deprecated for strategy
routing — into a thin adapter that:

* Suppresses ``DeprecationWarning`` surgically (only during resolver calls).
* Returns a plain ``dict`` with keys like ``action``, ``pattern`` etc.
* No-ops cleanly when no resolver is configured.
* Swallows all resolver exceptions (logs WARNING + returns ``{}``).
* Works with both sync and async resolver methods (duck-typed).

Usage::

    from parrot.registry.routing import OntologyPreAnnotator

    adapter = OntologyPreAnnotator(resolver)          # or None
    annotations = await adapter.annotate("my query")  # → {"action": "graph_query", ...}

## Class `OntologyPreAnnotator`

Adapter that exposes ``OntologyIntentResolver`` as a simple annotator.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resolver` | `Optional[Any]` | `None` | An ``OntologyIntentResolver`` instance, any object that supports ``resolve_intent(query)`` or ``resolve(query)`` (sync or async), or ``None`` for a no-op annotator. |

### Method `OntologyPreAnnotator.annotate`

Annotate *query* using the configured resolver.

If no resolver is configured or any error occurs, returns ``{}``
without raising.

`annotate(query: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The user query to annotate. |

Returns: `dict` — A flat ``dict`` with keys such as ``action``, ``pattern``, ``aql``, ``suggested_post_action`` (and any extra fields the resolver might produce).  Empty dict when annotation is unavailable.
