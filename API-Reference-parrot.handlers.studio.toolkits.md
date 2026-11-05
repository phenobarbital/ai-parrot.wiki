# parrot.handlers.studio.toolkits

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/handlers/studio/toolkits.py)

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

Re-exported from [`parrot.conf.AGENTS_DIR`](ref:parrot.conf).

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](ref:parrot.tools.abstract).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](ref:parrot.tools.toolkit).

## Alias `DatasetManager`

Re-exported from [`parrot.tools.dataset_manager.tool.DatasetManager`](ref:parrot.tools.dataset_manager.tool).

## Alias `InfographicToolkit`

Re-exported from [`parrot.tools.infographic_toolkit.InfographicToolkit`](ref:parrot.tools.infographic_toolkit).

## Alias `LLMWikiToolkit`

Re-exported from [`parrot.knowledge.wiki.LLMWikiToolkit`](ref:parrot.knowledge.wiki).

## Alias `PageIndexLLMAdapter`

Re-exported from [`parrot.knowledge.pageindex.llm_adapter.PageIndexLLMAdapter`](ref:parrot.knowledge.pageindex.llm_adapter).

## Alias `PageIndexToolkit`

Re-exported from [`parrot.knowledge.pageindex.toolkit.PageIndexToolkit`](ref:parrot.knowledge.pageindex.toolkit).

## Alias `StudioBaseView`

Re-exported from [`parrot.handlers.studio._base.StudioBaseView`](ref:parrot.handlers.studio._base).

## Alias `StudioError`

Re-exported from [`parrot.handlers.studio.models.StudioError`](ref:parrot.handlers.studio.models).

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

Re-exported from [`parrot.tools.tooling_policy.TenantToolingRefused`](ref:parrot.tools.tooling_policy).

## Alias `ToolingSubject`

Re-exported from [`parrot.tools.tooling_policy.ToolingSubject`](ref:parrot.tools.tooling_policy).

## Class `ToolkitAssignRequest`

``POST /agents/{name}/toolkits`` payload.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `slug` | `str` |  |  |
| `params` | `dict[str, Any]` |  |  |

## Alias `WikiConfig`

Re-exported from [`parrot.knowledge.wiki.WikiConfig`](ref:parrot.knowledge.wiki).

## Alias `apply_exclude_tools`

Re-exported from [`parrot.tools.host_hooks.apply_exclude_tools`](ref:parrot.tools.host_hooks).

## Alias `build_graph_memory_toolkit`

Re-exported from [`parrot.knowledge.graphindex.factory.build_graph_memory_toolkit`](ref:parrot.knowledge.graphindex.factory).

## Alias `build_schema_envelope`

Re-exported from [`parrot.tools.config_schema.build_schema_envelope`](ref:parrot.tools.config_schema).

## Alias `get_tenant_tooling_policy`

Re-exported from [`parrot.tools.tooling_policy.get_tenant_tooling_policy`](ref:parrot.tools.tooling_policy).

## Alias `get_toolkit_resolver`

Re-exported from [`parrot.tools.resolver.get_toolkit_resolver`](ref:parrot.tools.resolver).

## Alias `resolve_safe_path`

Re-exported from [`parrot.handlers.studio._base.resolve_safe_path`](ref:parrot.handlers.studio._base).
