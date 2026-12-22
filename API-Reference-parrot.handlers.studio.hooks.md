# parrot.handlers.studio.hooks

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/studio/hooks.py)

Host hooks of the Studio runtime: ONE place that names every ``app[...]`` key a host may register.

Every hook is optional and absent = the previous behaviour. A host registers them on the aiohttp ``app`` before
startup completes; importing a name from here is also the host's boot-time feature probe (an ``ImportError`` means
the installed parrot does not have that hook).

## Alias `CATALOG_KINDS`

Re-exported from [`parrot.handlers.catalog_decorator.CATALOG_KINDS`](API-Reference-parrot.handlers.catalog_decorator).

## Alias `CatalogDecorator`

Re-exported from [`parrot.handlers.catalog_decorator.CatalogDecorator`](API-Reference-parrot.handlers.catalog_decorator).

## Alias `FEATURES`

Re-exported from [`parrot.tools.host_hooks.FEATURES`](API-Reference-parrot.tools.host_hooks).

## Alias `STUDIO_CATALOG_DECORATOR`

Re-exported from [`parrot.handlers.catalog_decorator.STUDIO_CATALOG_DECORATOR`](API-Reference-parrot.handlers.catalog_decorator).

## Alias `STUDIO_CATALOG_USABLE_ONLY`

Re-exported from [`parrot.handlers.studio.key_source.STUDIO_CATALOG_USABLE_ONLY`](API-Reference-parrot.handlers.studio.key_source).

## Alias `STUDIO_EGRESS_GUARD`

Re-exported from [`parrot.tools.egress.STUDIO_EGRESS_GUARD`](API-Reference-parrot.tools.egress).

## Alias `STUDIO_EXPORTS_STORE_ONLY`

Re-exported from [`parrot.tools.exports_mode.STUDIO_EXPORTS_STORE_ONLY`](API-Reference-parrot.tools.exports_mode).

## Alias `STUDIO_KEY_SOURCE_CHOICE`

Re-exported from [`parrot.handlers.studio.key_source.STUDIO_KEY_SOURCE_CHOICE`](API-Reference-parrot.handlers.studio.key_source).

## Alias `STUDIO_TOOLKIT_PARAM_HOOK`

Re-exported from [`parrot.tools.host_hooks.STUDIO_TOOLKIT_PARAM_HOOK`](API-Reference-parrot.tools.host_hooks).

## Alias `STUDIO_TOOL_CALL_GUARDRAILS`

Re-exported from [`parrot.tools.host_hooks.STUDIO_TOOL_CALL_GUARDRAILS`](API-Reference-parrot.tools.host_hooks).

## Alias `ToolParamRefused`

Re-exported from [`parrot.tools.host_hooks.ToolParamRefused`](API-Reference-parrot.tools.host_hooks).

## Alias `ToolkitParamHook`

Re-exported from [`parrot.tools.host_hooks.ToolkitParamHook`](API-Reference-parrot.tools.host_hooks).
