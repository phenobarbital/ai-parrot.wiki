# parrot.bots.ontology

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/ontology.py)

Ontology-governed agent: business tools granted per turn by the ontology (FEAT-1007 M7).

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `BasicAgent`

Re-exported from [`parrot.bots.agent.BasicAgent`](API-Reference-parrot.bots.agent).

## Alias `CapabilityEntry`

Re-exported from [`parrot.registry.capabilities.models.CapabilityEntry`](API-Reference-parrot.registry.capabilities.models).

## Alias `CapabilityRegistry`

Re-exported from [`parrot.registry.capabilities.registry.CapabilityRegistry`](API-Reference-parrot.registry.capabilities.registry).

## Alias `ContextEnvelope`

Re-exported from [`parrot.knowledge.ontology.schema.ContextEnvelope`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `FederatedGraphStore`

Re-exported from [`parrot.knowledge.ontology.federated_store.FederatedGraphStore`](API-Reference-parrot.knowledge.ontology.federated_store).

## Alias `GraphDocumentStore`

Re-exported from [`parrot.knowledge.ontology.contracts.GraphDocumentStore`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `GraphSeedLoader`

Re-exported from [`parrot.knowledge.ontology.seed.GraphSeedLoader`](API-Reference-parrot.knowledge.ontology.seed).

## Alias `GuardFactory`

Re-exported from [`parrot.knowledge.ontology.guarded_tools.GuardFactory`](API-Reference-parrot.knowledge.ontology.guarded_tools).

## Alias `IdentityMixin`

Re-exported from [`parrot.bots.mixins.IdentityMixin`](API-Reference-parrot.bots.mixins).

## Alias `IntentRouterConfig`

Re-exported from [`parrot.registry.capabilities.models.IntentRouterConfig`](API-Reference-parrot.registry.capabilities.models).

## Alias `IntentRouterMixin`

Re-exported from [`parrot.bots.mixins.intent_router.IntentRouterMixin`](API-Reference-parrot.bots.mixins.intent_router).

## Alias `MergedOntology`

Re-exported from [`parrot.knowledge.ontology.schema.MergedOntology`](API-Reference-parrot.knowledge.ontology.schema).

## Class `OntologyAgent`

Agent whose business tools are granted per turn by its ontology.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `graph_options` | `Mapping[str, Any] \| None` | `None` |  |
| `toolkit_factories` | `Mapping[str, ToolkitFactory] \| None` | `None` |  |
| `guard_factories` | `Mapping[str, GuardFactory] \| None` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `ontology_file` | `str` |  |
| `seed_file` | `str \| None` |  |
| `graph_backend` | `str` |  |
| `governed_only` | `bool` |  |

### Method `OntologyAgent.configure`

Idempotently load identity, ontology, graph seed, skills, tool builder and router.

`configure(app: web.Application | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application \| None` | `None` |  |

Raises:

- `ValueError` — No governance or no operations; graph options combined with declared graph planes;
an unknown/rejected operation skill; or a grant naming an unregistered toolkit or guard
(from OntologyToolBuilder).

### Method `OntologyAgent.seed_graph`

Run GraphSeedLoader on ``seed_file`` (under assets_dir) when set; StaleSeedError propagates.

`seed_graph(store: GraphDocumentStore, tenant_ctx: TenantContext) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `GraphDocumentStore` |  |  |
| `tenant_ctx` | `TenantContext` |  |  |

### Method `OntologyAgent.context_extra`

Extra keys for ``graph_context[0]``; ``{}`` by default.

`context_extra() -> dict[str, Any]`

Returns: `dict[str, Any]`

### Method `OntologyAgent.conversation`

Apply the input guardrail before routing, then run the routed conversation turn.

`conversation(prompt: str, **kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `Any`

### Method `OntologyAgent.ontology_process`

Resolve the caller's authorized operations and build this turn's guarded tools.

`ontology_process(query: str, user_context: dict[str, Any], tenant_id: str, domain: str | None = None) -> ContextEnvelope`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `user_context` | `dict[str, Any]` |  |  |
| `tenant_id` | `str` |  |  |
| `domain` | `str \| None` | `None` |  |

Returns: `ContextEnvelope`

### Method `OntologyAgent.shutdown`

Close page and skill resources, deactivate routing, and delegate to ``super()``.

`shutdown(**kwargs: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

## Alias `OntologyCache`

Re-exported from [`parrot.knowledge.ontology.cache.OntologyCache`](API-Reference-parrot.knowledge.ontology.cache).

## Alias `OntologyRAGMixin`

Re-exported from [`parrot.knowledge.ontology.mixin.OntologyRAGMixin`](API-Reference-parrot.knowledge.ontology.mixin).

## Alias `OntologyToolBuilder`

Re-exported from [`parrot.knowledge.ontology.guarded_tools.OntologyToolBuilder`](API-Reference-parrot.knowledge.ontology.guarded_tools).

## Alias `OntologyTurnToolsMixin`

Re-exported from [`parrot.bots.mixins.ontology_tools.OntologyTurnToolsMixin`](API-Reference-parrot.bots.mixins.ontology_tools).

## Alias `PlanePageResolver`

Re-exported from [`parrot.knowledge.ontology.pages.PlanePageResolver`](API-Reference-parrot.knowledge.ontology.pages).

## Alias `PolicyCatalog`

Re-exported from [`parrot.knowledge.ontology.policy.PolicyCatalog`](API-Reference-parrot.knowledge.ontology.policy).

## Alias `Principal`

Re-exported from [`parrot.knowledge.ontology.principal.Principal`](API-Reference-parrot.knowledge.ontology.principal).

## Alias `PrincipalResolver`

Re-exported from [`parrot.knowledge.ontology.principal.PrincipalResolver`](API-Reference-parrot.knowledge.ontology.principal).

## Alias `ResourceType`

Re-exported from [`parrot.registry.capabilities.models.ResourceType`](API-Reference-parrot.registry.capabilities.models).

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

## Alias `SkillFileRegistry`

Re-exported from [`parrot.skills.file_registry.SkillFileRegistry`](API-Reference-parrot.skills.file_registry).

## Alias `SkillFileToolkit`

Re-exported from [`parrot.skills.tools.SkillFileToolkit`](API-Reference-parrot.skills.tools).

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `TenantOntologyManager`

Re-exported from [`parrot.knowledge.ontology.tenant.TenantOntologyManager`](API-Reference-parrot.knowledge.ontology.tenant).

## Alias `ToolkitFactory`

Re-exported from [`parrot.knowledge.ontology.guarded_tools.ToolkitFactory`](API-Reference-parrot.knowledge.ontology.guarded_tools).

## Alias `build_governed_context`

Re-exported from [`parrot.knowledge.ontology.governed.build_governed_context`](API-Reference-parrot.knowledge.ontology.governed).

## Alias `create_ontology_graph_store`

Re-exported from [`parrot.knowledge.ontology.contracts.create_ontology_graph_store`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `principal_from_ambient`

Re-exported from [`parrot.knowledge.ontology.principal.principal_from_ambient`](API-Reference-parrot.knowledge.ontology.principal).
