# parrot.handlers.studio.catalog

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/studio/catalog.py)

Studio reference catalogs (FEAT-467 TASK-2519).

    GET /api/v1/astudio/catalog/base-classes
    GET /api/v1/astudio/catalog/llm-clients
    GET /api/v1/astudio/catalog/tools
    GET /api/v1/astudio/catalog/vector-stores
    GET /api/v1/astudio/catalog/model-params

The first four reuse existing sources of truth (no new registries), mirroring
``tools_catalog.py``'s pattern: module-level cache built on first
request, best-effort imports with swallowed failures, sorted stable
output. The ``tools`` catalog reuses ``tools_catalog._CATALOG_CACHE``
directly (same process-wide cache as ``GET /api/v1/tools/catalog``, not
a Studio-local duplicate) so the two endpoints return identical shapes
and never build the registry twice.

## Attribute `IMPORT_FAILED`

## Alias `LLMFactory`

Re-exported from [`parrot.clients.factory.LLMFactory`](API-Reference-parrot.clients.factory).

## Alias `STUDIO_CATALOG_USABLE_ONLY`

Re-exported from [`parrot.handlers.studio.key_source.STUDIO_CATALOG_USABLE_ONLY`](API-Reference-parrot.handlers.studio.key_source).

## Alias `StudioBaseView`

Re-exported from [`parrot.handlers.studio._base.StudioBaseView`](API-Reference-parrot.handlers.studio._base).

## Class `StudioCatalogHandler`

``/api/v1/astudio/catalog/{kind}`` — reference catalogs (GET-only).

### Method `StudioCatalogHandler.get`

`get()`

## Alias `StudioError`

Re-exported from [`parrot.handlers.studio.models.StudioError`](API-Reference-parrot.handlers.studio.models).

## Alias `StudioModelParams`

Re-exported from [`parrot.handlers.studio.storage.models.StudioModelParams`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioPartition`

Re-exported from [`parrot.handlers.studio.storage.models.StudioPartition`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `bots_module`

Re-exported from [`parrot.bots`](API-Reference-parrot).

## Alias `credentials_for`

Re-exported from [`parrot.handlers.studio.key_source.credentials_for`](API-Reference-parrot.handlers.studio.key_source).

## Alias `decorate_rows`

Re-exported from [`parrot.handlers.catalog_decorator.decorate_rows`](API-Reference-parrot.handlers.catalog_decorator).

## Alias `filter_catalog_for`

Re-exported from [`parrot.handlers.tools_catalog.filter_catalog_for`](API-Reference-parrot.handlers.tools_catalog).

## Attribute `logger`

## Alias `supported_stores`

Re-exported from [`parrot.stores.supported_stores`](API-Reference-parrot.stores).

## Alias `tools_catalog_module`

Re-exported from [`parrot.handlers.tools_catalog`](API-Reference-parrot.handlers).

## Alias `user_byok_providers`

Re-exported from [`parrot.handlers.studio.key_source.user_byok_providers`](API-Reference-parrot.handlers.studio.key_source).
