# parrot.handlers.studio.toolkits

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/handlers/studio/toolkits.py)

Studio toolkit config surfaces — schema introspection + assignment
(FEAT-467 TASK-2518).

Implements spec §3 Module 10:

    GET  /api/v1/astudio/toolkits/{slug}/schema     — config schema
    POST /api/v1/astudio/agents/{name}/toolkits     — assign a configured
                                                        toolkit to the LIVE
                                                        agent instance

Three toolkits get first-class handling (``wiki``, ``dataset_manager``,
``infographic``); any other slug resolves generically via
``TOOL_REGISTRY`` + constructor-signature introspection.

## Alias `AGENTS_DIR`

Re-exported from [`parrot.conf.AGENTS_DIR`](API-Reference-parrot.conf).

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Alias `DatasetManager`

Re-exported from [`parrot.tools.dataset_manager.tool.DatasetManager`](API-Reference-parrot.tools.dataset_manager.tool).

## Alias `InfographicToolkit`

Re-exported from [`parrot.tools.infographic_toolkit.InfographicToolkit`](API-Reference-parrot.tools.infographic_toolkit).

## Alias `LLMWikiToolkit`

Re-exported from [`parrot.knowledge.wiki.LLMWikiToolkit`](API-Reference-parrot.knowledge.wiki).

## Alias `PageIndexLLMAdapter`

Re-exported from [`parrot.knowledge.pageindex.llm_adapter.PageIndexLLMAdapter`](API-Reference-parrot.knowledge.pageindex.llm_adapter).

## Alias `PageIndexToolkit`

Re-exported from [`parrot.knowledge.pageindex.toolkit.PageIndexToolkit`](API-Reference-parrot.knowledge.pageindex.toolkit).

## Alias `StudioBaseView`

Re-exported from [`parrot.handlers.studio._base.StudioBaseView`](API-Reference-parrot.handlers.studio._base).

## Alias `StudioError`

Re-exported from [`parrot.handlers.studio.models.StudioError`](API-Reference-parrot.handlers.studio.models).

## Class `StudioToolkitsHandler`

``/api/v1/astudio/toolkits/{slug}/schema`` and
``/api/v1/astudio/agents/{name}/toolkits``.

GET serves a toolkit's configuration schema; POST assigns a
configured toolkit instance onto a live agent's ``tool_manager``.

### Method `StudioToolkitsHandler.get`

`get()`

### Method `StudioToolkitsHandler.post`

`post()`

## Alias `TenantToolingRefused`

Re-exported from [`parrot.tools.tooling_policy.TenantToolingRefused`](API-Reference-parrot.tools.tooling_policy).

## Alias `ToolingSubject`

Re-exported from [`parrot.tools.tooling_policy.ToolingSubject`](API-Reference-parrot.tools.tooling_policy).

## Class `ToolkitAssignRequest`

``POST /agents/{name}/toolkits`` payload.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `slug` | `str` |  |  |
| `params` | `dict[str, Any]` |  |  |

## Alias `WikiConfig`

Re-exported from [`parrot.knowledge.wiki.WikiConfig`](API-Reference-parrot.knowledge.wiki).

## Alias `apply_exclude_tools`

Re-exported from [`parrot.tools.host_hooks.apply_exclude_tools`](API-Reference-parrot.tools.host_hooks).

## Alias `build_graph_memory_toolkit`

Re-exported from [`parrot.knowledge.graphindex.factory.build_graph_memory_toolkit`](API-Reference-parrot.knowledge.graphindex.factory).

## Alias `build_schema_envelope`

Re-exported from [`parrot.tools.config_schema.build_schema_envelope`](API-Reference-parrot.tools.config_schema).

## Alias `get_tenant_tooling_policy`

Re-exported from [`parrot.tools.tooling_policy.get_tenant_tooling_policy`](API-Reference-parrot.tools.tooling_policy).

## Alias `get_toolkit_resolver`

Re-exported from [`parrot.tools.resolver.get_toolkit_resolver`](API-Reference-parrot.tools.resolver).

## Alias `resolve_safe_path`

Re-exported from [`parrot.handlers.studio._base.resolve_safe_path`](API-Reference-parrot.handlers.studio._base).
