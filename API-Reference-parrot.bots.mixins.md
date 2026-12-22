# parrot.bots.mixins

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/mixins/__init__.py)

Bot mixins package for AI-Parrot.

Provides optional mix-in classes that add capabilities to bots:
- IntentRouterMixin: pre-RAG query routing with strategy cascade and HITL support.
- MetricRoutingMixin: metric default-shape routing after phrasing-router abstention.
- IdentityMixin: file-based identity injection + hot reload (FEAT-321).
- ModelSwitchingMixin: dual-LLM switching — cross-provider fallback on error
  or contrastive dual-model answers with per-model attribution.
- InfographicAuthoringMixin: infographic authoring for data agents (lazy).
- NarrativeMixin: reusable ``Narrator`` implementation over skills (lazy).
- GlossaryMixin: inject definitions of internal terms found in the question (lazy).

``InfographicAuthoringMixin`` and ``NarrativeMixin`` are loaded lazily via
``__getattr__`` to avoid pulling the heavy a2ui/recipes/catalog import chain
into every agent that merely uses ``IdentityMixin`` or ``IntentRouterMixin``.
``GlossaryMixin`` is lazy so agents without a glossary never import it.

## Alias `IdentityMixin`

Re-exported from [`parrot.bots.mixins.identity.IdentityMixin`](API-Reference-parrot.bots.mixins.identity).

## Alias `IntentRouterMixin`

Re-exported from [`parrot.bots.mixins.intent_router.IntentRouterMixin`](API-Reference-parrot.bots.mixins.intent_router).

## Alias `MetricRoutingMixin`

Re-exported from [`parrot.bots.mixins.metric_routing.MetricRoutingMixin`](API-Reference-parrot.bots.mixins.metric_routing).

## Alias `ModelSwitchMode`

Re-exported from [`parrot.bots.mixins.model_switching.ModelSwitchMode`](API-Reference-parrot.bots.mixins.model_switching).

## Alias `ModelSwitchingMixin`

Re-exported from [`parrot.bots.mixins.model_switching.ModelSwitchingMixin`](API-Reference-parrot.bots.mixins.model_switching).
