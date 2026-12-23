# parrot.bots.mixins.intent_router

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/mixins/intent_router.py)

IntentRouterMixin — pre-RAG query routing for AI-Parrot bots.

Intercepts ``conversation()`` calls and routes the user query to the most
appropriate strategy (dataset query, vector search, tool call, graph traversal,
free LLM, etc.) before delegating to the base ``conversation()`` implementation.

Usage::

    class MyAgent(IntentRouterMixin, BasicAgent):
        pass

    agent = MyAgent(...)
    await agent.configure_router(config, registry)
    result = await agent.conversation("What were our Q1 sales?")

MRO note: ``IntentRouterMixin`` MUST appear before the concrete bot class in
the inheritance list so its ``conversation()`` method is called first.

Cross-feature dependency: The LLM routing path uses ``self.invoke()``
(FEAT-069). If invoke() is not available, the mixin falls back gracefully to
FREE_LLM.

## Alias `CapabilityRegistry`

Re-exported from [`parrot.registry.capabilities.registry.CapabilityRegistry`](API-Reference-parrot.registry.capabilities.registry).

## Alias `ContextEnvelope`

Re-exported from [`parrot.knowledge.ontology.schema.ContextEnvelope`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `EmbeddingIntentRouter`

Re-exported from [`parrot.registry.routing.embedding_router.EmbeddingIntentRouter`](API-Reference-parrot.registry.routing.embedding_router).

## Alias `EnrichedContext`

Re-exported from [`parrot.knowledge.ontology.schema.EnrichedContext`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `IntentRouterConfig`

Re-exported from [`parrot.registry.capabilities.models.IntentRouterConfig`](API-Reference-parrot.registry.capabilities.models).

## Class `IntentRouterMixin`

Mixin that adds intent-based routing to any Bot or Agent.

Must be placed before the concrete bot class in the MRO::

    class MyAgent(IntentRouterMixin, BasicAgent): ...

The mixin's ``conversation()`` intercepts calls when active and routes
through strategy discovery → candidate retrieval → decision → execution.

When inactive (``configure_router()`` not called), the mixin is a
zero-overhead no-op pass-through.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` | Passed to the next class in MRO. |

### Method `IntentRouterMixin.configure_router`

Activate the intent router with the given config and registry.

`configure_router(config: IntentRouterConfig, registry: CapabilityRegistry) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `IntentRouterConfig` |  | Router configuration (thresholds, timeouts, mode). |
| `registry` | `CapabilityRegistry` |  | The capability registry for candidate retrieval. |

### Method `IntentRouterMixin.configure_output_router`

Build the deterministic output-mode router once (CONFIGURE phase).

Loads the embedding encoder and encodes the phrase bank exactly once.
A no-op unless ``config.enable_output_mode_routing`` is True, so existing
retrieval-routing configs are unaffected.

`configure_output_router(config: IntentRouterConfig) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `IntentRouterConfig` |  | Router configuration carrying the output-mode fields (``embedding_model``, ``output_mode_routes``, ``output_mode_threshold``, ``discrepancy_margin``). |

### Method `IntentRouterMixin.conversation`

Intercept conversation to route via intent router when active.

When ``_router_active`` is False, delegates directly to
``super().conversation()`` with no overhead.

`conversation(prompt: str, **kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The user's question or message. |
| `**kwargs` | `Any` | `{}` | Forwarded to ``super().conversation()``. |

Returns: `Any` — AIMessage from the base conversation method.

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `OutputShape`

Re-exported from [`parrot.registry.routing.route_labels.OutputShape`](API-Reference-parrot.registry.routing.route_labels).

## Alias `RouteScore`

Re-exported from [`parrot.registry.routing.embedding_router.RouteScore`](API-Reference-parrot.registry.routing.embedding_router).

## Alias `RoutedContext`

Re-exported from [`parrot.registry.capabilities.models.RoutedContext`](API-Reference-parrot.registry.capabilities.models).

## Alias `RouterCandidate`

Re-exported from [`parrot.registry.capabilities.models.RouterCandidate`](API-Reference-parrot.registry.capabilities.models).

## Alias `RoutingDecision`

Re-exported from [`parrot.registry.capabilities.models.RoutingDecision`](API-Reference-parrot.registry.capabilities.models).

## Alias `RoutingTrace`

Re-exported from [`parrot.registry.capabilities.models.RoutingTrace`](API-Reference-parrot.registry.capabilities.models).

## Alias `RoutingType`

Re-exported from [`parrot.registry.capabilities.models.RoutingType`](API-Reference-parrot.registry.capabilities.models).

## Alias `TraceEntry`

Re-exported from [`parrot.registry.capabilities.models.TraceEntry`](API-Reference-parrot.registry.capabilities.models).

## Alias `current_skill_tenant`

Re-exported from [`parrot.skills.tenancy.current_skill_tenant`](API-Reference-parrot.skills.tenancy).

## Alias `extract_json_from_response`

Re-exported from [`parrot.registry.routing.llm_helper.extract_json_from_response`](API-Reference-parrot.registry.routing.llm_helper).

## Alias `internal_llm_call`

Re-exported from [`parrot.bots.internal_call.internal_llm_call`](API-Reference-parrot.bots.internal_call).

## Alias `is_inline_component`

Re-exported from [`parrot.registry.routing.route_labels.is_inline_component`](API-Reference-parrot.registry.routing.route_labels).

## Alias `parse_route_label`

Re-exported from [`parrot.registry.routing.route_labels.parse_route_label`](API-Reference-parrot.registry.routing.route_labels).

## Alias `set_output_shape`

Re-exported from [`parrot.registry.routing.route_labels.set_output_shape`](API-Reference-parrot.registry.routing.route_labels).
