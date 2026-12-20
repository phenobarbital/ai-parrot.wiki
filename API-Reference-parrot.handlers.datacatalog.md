# parrot.handlers.datacatalog

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/handlers/datacatalog.py)

Administrative and caller-visible REST catalog endpoints.

## Alias `CallerScope`

Re-exported from [`parrot.datacatalog.caller.CallerScope`](API-Reference-parrot.datacatalog.caller).

## Alias `CatalogEntry`

Re-exported from [`parrot.datacatalog.models.CatalogEntry`](API-Reference-parrot.datacatalog.models).

## Alias `CatalogGrant`

Re-exported from [`parrot.datacatalog.models.CatalogGrant`](API-Reference-parrot.datacatalog.models).

## Alias `CatalogStore`

Re-exported from [`parrot.datacatalog.store.CatalogStore`](API-Reference-parrot.datacatalog.store).

## Alias `CatalogVersionConflict`

Re-exported from [`parrot.datacatalog.store.CatalogVersionConflict`](API-Reference-parrot.datacatalog.store).

## Alias `Confidentiality`

Re-exported from [`parrot.datacatalog.models.Confidentiality`](API-Reference-parrot.datacatalog.models).

## Alias `DataCatalog`

Re-exported from [`parrot.datacatalog.catalog.DataCatalog`](API-Reference-parrot.datacatalog.catalog).

## Class `DataCatalogHandler`

CRUD and refresh with scope checks on both existing and proposed namespaces.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `store` | `CatalogStore` | Return ``app['data_catalog_store']`` or a lazily created ``PgCatalogStore``. |

### Method `DataCatalogHandler.post_init`

Initialize the handler audit logger.

`post_init(*args: Any, **kwargs: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `DataCatalogHandler.get`

List or return one visible entry; hidden entry ids are 404.

`get() -> web.Response`

Returns: `web.Response`

### Method `DataCatalogHandler.post`

Create a validated entry or refresh the path entry without partial writes.

`post() -> web.Response`

Returns: `web.Response`

### Method `DataCatalogHandler.put`

Validate and conditionally replace an entry the caller may administer.

`put() -> web.Response`

Returns: `web.Response`

### Method `DataCatalogHandler.delete`

Delete an authorized existing row and return 204.

`delete() -> web.Response`

Returns: `web.Response`

## Alias `PbacClearanceResolver`

Re-exported from [`parrot.datacatalog.caller.PbacClearanceResolver`](API-Reference-parrot.datacatalog.caller).

## Alias `PgCatalogStore`

Re-exported from [`parrot.datacatalog.pg.PgCatalogStore`](API-Reference-parrot.datacatalog.pg).

## Alias `RequestScope`

Re-exported from [`parrot.handlers.scope.RequestScope`](API-Reference-parrot.handlers.scope).

## Alias `check_model_conditions`

Re-exported from [`parrot.datacatalog.confine.check_model_conditions`](API-Reference-parrot.datacatalog.confine).

## Alias `get_scope_resolver`

Re-exported from [`parrot.handlers.scope.get_scope_resolver`](API-Reference-parrot.handlers.scope).

## Alias `permission_context_for`

Re-exported from [`parrot.handlers.caller_context.permission_context_for`](API-Reference-parrot.handlers.caller_context).

## Alias `refresh_metadata`

Re-exported from [`parrot.datacatalog.refresh.refresh_metadata`](API-Reference-parrot.datacatalog.refresh).

## Function `register_catalog_clearance`

On startup, make every agent-side data catalog use the server's PBAC clearance policy.

`register_catalog_clearance(app: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |

## Alias `set_default_clearance_resolver`

Re-exported from [`parrot.datacatalog.catalog.set_default_clearance_resolver`](API-Reference-parrot.datacatalog.catalog).
