# parrot.handlers.tools_catalog

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/handlers/tools_catalog.py)

Handler for the tool catalog endpoint (FEAT-149 TASK-1039).

Exposes the ToolkitResolver entries (built-ins, ``parrot_tools`` and host toolkits) as a read-only JSON catalog so the
frontend can present available tools when configuring an ephemeral user agent.

Response::

    [
      {
        "slug": "weather",
        "dotted_path": "parrot_tools.weather.WeatherTool",
        "description": "Get the current weather for a location."
      },
      ...
    ]

Items are sorted by ``slug`` for deterministic responses.

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Alias `TenantToolingRefused`

Re-exported from [`parrot.tools.tooling_policy.TenantToolingRefused`](API-Reference-parrot.tools.tooling_policy).

## Class `ToolCatalogHandler`

Read-only handler that returns the global tool registry as JSON.

Only ``GET`` is supported.  The catalog is built on the first request
and cached for the lifetime of the process.

### Method `ToolCatalogHandler.post_init`

Initialise the instance logger.

`post_init(*args, **kwargs) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `ToolCatalogHandler.get`

Return the tool catalog as a JSON array.

`get() -> Any`

Returns: `Any` — HTTP 200 with a JSON array of ``{slug, dotted_path, description?}`` entries sorted by slug.

## Alias `ToolingSubject`

Re-exported from [`parrot.tools.tooling_policy.ToolingSubject`](API-Reference-parrot.tools.tooling_policy).

## Alias `ToolkitEntry`

Re-exported from [`parrot.tools.resolver.ToolkitEntry`](API-Reference-parrot.tools.resolver).

## Alias `decorate_rows`

Re-exported from [`parrot.handlers.catalog_decorator.decorate_rows`](API-Reference-parrot.handlers.catalog_decorator).

## Alias `effective_access`

Re-exported from [`parrot.tools.toolkit.effective_access`](API-Reference-parrot.tools.toolkit).

## Function `filter_catalog_for`

Entries the tenant policy permits (unchanged when it does not apply); host ``dotted_path`` is never exposed.

The host catalogue decorator (PA-6, ``app[STUDIO_CATALOG_DECORATOR]``) runs LAST, on copies of the surviving rows.

`filter_catalog_for(app: Any, subject: ToolingSubject | None, catalog: List[Dict[str, Any]]) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |
| `subject` | `ToolingSubject \| None` |  |  |
| `catalog` | `List[Dict[str, Any]]` |  |  |

Returns: `List[Dict[str, Any]]`

## Alias `get_scope_resolver`

Re-exported from [`parrot.handlers.scope.get_scope_resolver`](API-Reference-parrot.handlers.scope).

## Alias `get_tenant_tooling_policy`

Re-exported from [`parrot.tools.tooling_policy.get_tenant_tooling_policy`](API-Reference-parrot.tools.tooling_policy).

## Alias `get_toolkit_resolver`

Re-exported from [`parrot.tools.resolver.get_toolkit_resolver`](API-Reference-parrot.tools.resolver).

## Alias `has_installed_resolver`

Re-exported from [`parrot.handlers.scope.has_installed_resolver`](API-Reference-parrot.handlers.scope).
