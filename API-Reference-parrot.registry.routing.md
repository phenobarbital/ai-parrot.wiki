# parrot.registry.routing

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/registry/routing/__init__.py)

parrot.registry.routing — Store-level router for FEAT-111.

Public symbols::

    from parrot.registry.routing import (
        # Models (TASK-785)
        StoreFallbackPolicy,
        StoreRule,
        StoreRouterConfig,
        StoreScore,
        StoreRoutingDecision,
        # YAML loader (TASK-786)
        load_store_router_config,
        # LLM helper (TASK-787)
        extract_json_from_response,
        run_llm_ranking,
        # Rules engine (TASK-788)
        apply_rules,
        DEFAULT_STORE_RULES,
        # Ontology adapter (TASK-789)
        OntologyPreAnnotator,
        # Cache (TASK-790)
        DecisionCache,
        build_cache_key,
        # Core router (TASK-792)
        StoreRouter,
        NoSuitableStoreError,
    )

## Alias `DEFAULT_STORE_RULES`

Re-exported from [`parrot.registry.routing.rules.DEFAULT_STORE_RULES`](API-Reference-parrot.registry.routing.rules).

## Alias `DecisionCache`

Re-exported from [`parrot.registry.routing.cache.DecisionCache`](API-Reference-parrot.registry.routing.cache).

## Alias `NoSuitableStoreError`

Re-exported from [`parrot.registry.routing.store_router.NoSuitableStoreError`](API-Reference-parrot.registry.routing.store_router).

## Alias `OntologyPreAnnotator`

Re-exported from [`parrot.registry.routing.ontology_signal.OntologyPreAnnotator`](API-Reference-parrot.registry.routing.ontology_signal).

## Alias `StoreFallbackPolicy`

Re-exported from [`parrot.registry.routing.models.StoreFallbackPolicy`](API-Reference-parrot.registry.routing.models).

## Alias `StoreRouter`

Re-exported from [`parrot.registry.routing.store_router.StoreRouter`](API-Reference-parrot.registry.routing.store_router).

## Alias `StoreRouterConfig`

Re-exported from [`parrot.registry.routing.models.StoreRouterConfig`](API-Reference-parrot.registry.routing.models).

## Alias `StoreRoutingDecision`

Re-exported from [`parrot.registry.routing.models.StoreRoutingDecision`](API-Reference-parrot.registry.routing.models).

## Alias `StoreRule`

Re-exported from [`parrot.registry.routing.models.StoreRule`](API-Reference-parrot.registry.routing.models).

## Alias `StoreScore`

Re-exported from [`parrot.registry.routing.models.StoreScore`](API-Reference-parrot.registry.routing.models).

## Alias `apply_rules`

Re-exported from [`parrot.registry.routing.rules.apply_rules`](API-Reference-parrot.registry.routing.rules).

## Alias `build_cache_key`

Re-exported from [`parrot.registry.routing.cache.build_cache_key`](API-Reference-parrot.registry.routing.cache).

## Alias `extract_json_from_response`

Re-exported from [`parrot.registry.routing.llm_helper.extract_json_from_response`](API-Reference-parrot.registry.routing.llm_helper).

## Alias `load_store_router_config`

Re-exported from [`parrot.registry.routing.yaml_loader.load_store_router_config`](API-Reference-parrot.registry.routing.yaml_loader).

## Alias `run_llm_ranking`

Re-exported from [`parrot.registry.routing.llm_helper.run_llm_ranking`](API-Reference-parrot.registry.routing.llm_helper).
