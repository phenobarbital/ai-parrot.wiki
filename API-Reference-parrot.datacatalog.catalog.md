# parrot.datacatalog.catalog

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/datacatalog/catalog.py)

Resolve catalog rows into immutable per-caller capabilities.

## Alias `CallerScope`

Re-exported from [`parrot.datacatalog.caller.CallerScope`](API-Reference-parrot.datacatalog.caller).

## Alias `CatalogAccessDenied`

Re-exported from [`parrot.datacatalog.models.CatalogAccessDenied`](API-Reference-parrot.datacatalog.models).

## Alias `CatalogEntry`

Re-exported from [`parrot.datacatalog.models.CatalogEntry`](API-Reference-parrot.datacatalog.models).

## Alias `CatalogGrant`

Re-exported from [`parrot.datacatalog.models.CatalogGrant`](API-Reference-parrot.datacatalog.models).

## Alias `CatalogStore`

Re-exported from [`parrot.datacatalog.store.CatalogStore`](API-Reference-parrot.datacatalog.store).

## Class `CatalogView`

Capabilities for one resolved call; hidden slug keys are never serialized.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entries` | `tuple[ResolvedEntry, ...]` |  |  |
| `_catalogued_slugs` | `frozenset[tuple[str \| None, str]]` | `frozenset()` |  |
| `_shared_tables` | `frozenset[tuple[str, str \| None, str, str]]` | `frozenset()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entries` | `tuple[ResolvedEntry, ...]` |  |  |

### Method `CatalogView.shared_slug_keys`

Return the tenant columns of the global templates over one stored query slug.

`shared_slug_keys(slug: str, source_tenant: str | None) -> set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `slug` | `str` |  |  |
| `source_tenant` | `str \| None` |  |  |

Returns: `set[str]`

### Method `CatalogView.tenant_constraint`

Return the ``(column, tenants)`` filter one table requires, or ``None`` when it is not shared.

A filter is never dropped because another entry over the same table declares none: that
entry only adds its owner's tenant to the allowed values.

`tenant_constraint(*, driver: str, connection_env: str | None, table: str, matches: list[ResolvedEntry]) -> tuple[str, list[str]] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `str` |  |  |
| `connection_env` | `str \| None` |  |  |
| `table` | `str` |  |  |
| `matches` | `list[ResolvedEntry]` |  |  |

Returns: `tuple[str, list[str]] | None`

### Method `CatalogView.slug`

Return only visible query_slug descriptors in the requested source store.

`slug(slug: str, *, source_tenant: str | None) -> list[ResolvedEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `slug` | `str` |  |  |
| `source_tenant` | `str \| None` |  |  |

Returns: `list[ResolvedEntry]`

### Method `CatalogView.is_catalogued_slug`

Check private global slug membership for migration refusal only.

`is_catalogued_slug(slug: str, *, source_tenant: str | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `slug` | `str` |  |  |
| `source_tenant` | `str \| None` |  |  |

Returns: `bool`

### Method `CatalogView.tables`

Group visible table descriptors by normalized schema.table and connection.

`tables(*, driver: str, connection_env: str | None) -> dict[str, list[ResolvedEntry]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `str` |  |  |
| `connection_env` | `str \| None` |  |  |

Returns: `dict[str, list[ResolvedEntry]]`

### Method `CatalogView.authorize_sql`

Authorize all physical tables and force safe tenant predicates before execution.

`authorize_sql(sql: str, *, driver: str, dialect: str, connection_env: str | None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sql` | `str` |  |  |
| `driver` | `str` |  |  |
| `dialect` | `str` |  |  |
| `connection_env` | `str \| None` |  |  |

Returns: `str`

### Method `CatalogView.datasources`

Return catalog entries suitable for replay by the dataset manager.

Publications (semantic_model entries) are excluded. For each remaining entry,
the payload is copied with the exposed name, optional DSN from the connection
environment, and tenant-based permanent filters applied.

`datasources() -> list[BaseModel]`

Returns: `list[BaseModel]`

## Alias `ClearanceResolver`

Re-exported from [`parrot.datacatalog.caller.ClearanceResolver`](API-Reference-parrot.datacatalog.caller).

## Alias `Confidentiality`

Re-exported from [`parrot.datacatalog.models.Confidentiality`](API-Reference-parrot.datacatalog.models).

## Class `DataCatalog`

Cache source rows, never caller visibility or a resolved view.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `CatalogStore` |  |  |
| `grant` | `CatalogGrant \| None` | `None` |  |
| `clearance` | `ClearanceResolver \| None` | `None` |  |
| `ttl` | `float \| None` | `None` |  |
| `authenticated_clearance` | `Confidentiality \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `generation` | `int` | Invalidation generation of the neutral caches this catalog reads (the owner's when borrowed).  :meth:`invalidate` increments it, so a holder of state derived from a resolved view can tell that the view must be resolved again. |

### Method `DataCatalog.is_compatible_with`

Return True when ``owner`` has the same store, TTL and exact grant.

The same store means the same object, or the same type and value identity (for
``PgCatalogStore``, the same DSN). This is the single compatibility gate for both
neutral-metadata sharing and public snapshot handoff. The comparison is exact: a
strict subset grant, a broader grant, a disjoint grant or a changed tenant pin is
incompatible.

`is_compatible_with(owner: DataCatalog) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `owner` | `DataCatalog` |  |  |

Returns: `bool`

### Method `DataCatalog.share_metadata_from`

Borrow compatible neutral caches only. On mismatch keep isolated caches and resolve normally.

`share_metadata_from(owner: DataCatalog) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `owner` | `DataCatalog` |  |  |

Returns: `bool`

### Method `DataCatalog.from_config`

Normalize a declarative grant; reject the sentinel here.

`from_config(value: DataCatalog | CatalogGrant | dict | None) -> DataCatalog | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `DataCatalog \| CatalogGrant \| dict \| None` |  |  |

Returns: `DataCatalog | None`

### Method `DataCatalog.resolve`

Intersect grant, tenant, shadowing, active status and per-call clearance.

`resolve(caller: CallerScope) -> CatalogView`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `caller` | `CallerScope` |  |  |

Returns: `CatalogView`

### Method `DataCatalog.resolve_semantic_binding`

Return one publication and only its mapped tables. Raise CatalogAccessDenied on incomplete or ambiguous scope.

The full graph is authorized against a fresh, uncached view: the publication and
every mapped physical table must be visible to this same caller, active, of kind
table, on one canonical driver and one connection identity. The returned view is
narrowed to the mapped table entries while the hidden shared-table and slug guard
key sets are preserved, so tenant predicates from outside the visible subset still
apply. Every denial raises :class:`CatalogAccessDenied` without exposing hidden
names, and the narrowed view is never serialized to the agent.

`resolve_semantic_binding(caller: CallerScope, catalog_ref: str) -> tuple[ResolvedEntry, CatalogView]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `caller` | `CallerScope` |  |  |
| `catalog_ref` | `str` |  |  |

Returns: `tuple[ResolvedEntry, CatalogView]`

### Method `DataCatalog.invalidate`

Drop row caches after a local mutation, fencing shared and dependent generations.

`invalidate() -> None`

## Alias `FOLDING_DIALECTS`

Re-exported from [`parrot.utils.sql_cte.FOLDING_DIALECTS`](API-Reference-parrot.utils.sql_cte).

## Alias `PgCatalogStore`

Re-exported from [`parrot.datacatalog.pg.PgCatalogStore`](API-Reference-parrot.datacatalog.pg).

## Alias `ReadOnlyViolation`

Re-exported from [`parrot.tools.dataset_manager.sources.resolver.ReadOnlyViolation`](API-Reference-parrot.tools.dataset_manager.sources.resolver).

## Alias `ResolvedEntry`

Re-exported from [`parrot.datacatalog.models.ResolvedEntry`](API-Reference-parrot.datacatalog.models).

## Alias `RlsPredicate`

Re-exported from [`parrot.auth.rls_registry.RlsPredicate`](API-Reference-parrot.auth.rls_registry).

## Alias `TRUSTED_INTERNAL`

Re-exported from [`parrot.datacatalog.models.TRUSTED_INTERNAL`](API-Reference-parrot.datacatalog.models).

## Alias `current_caller`

Re-exported from [`parrot.datacatalog.caller.current_caller`](API-Reference-parrot.datacatalog.caller).

## Alias `inject_rls_sql`

Re-exported from [`parrot.tools.dataset_manager.sources.rls.inject_rls_sql`](API-Reference-parrot.tools.dataset_manager.sources.rls).

## Alias `is_cte_reference`

Re-exported from [`parrot.utils.sql_cte.is_cte_reference`](API-Reference-parrot.utils.sql_cte).

## Alias `physical_table_identity`

Re-exported from [`parrot.datacatalog.models.physical_table_identity`](API-Reference-parrot.datacatalog.models).

## Alias `physical_tables`

Re-exported from [`parrot.tools.dataset_manager.sources.resolver.physical_tables`](API-Reference-parrot.tools.dataset_manager.sources.resolver).

## Function `set_default_clearance_resolver`

Set the process-wide resolver used by catalogs built without one (the server's PBAC).

`set_default_clearance_resolver(resolver: ClearanceResolver | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resolver` | `ClearanceResolver \| None` |  |  |

## Function `view_for_gate`

Resolve a toolkit's ``data_catalog`` binding for the current caller.

Returns ``None`` when the binding is ``TRUSTED_INTERNAL``.

`view_for_gate(binding: object, owner: str) -> CatalogView | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `binding` | `object` |  |  |
| `owner` | `str` |  |  |

Returns: `CatalogView | None`

Raises:

- `CatalogAccessDenied` — ``owner`` has no data catalog configured.
