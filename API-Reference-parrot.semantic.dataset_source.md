# parrot.semantic.dataset_source

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-semantic/src/parrot/semantic/dataset_source.py)

DatasetManager source backed by one governed semantic model (FEAT-880, FEAT-1049).

## Alias `CatalogAccessDenied`

Re-exported from [`parrot.datacatalog.models.CatalogAccessDenied`](API-Reference-parrot.datacatalog.models).

## Alias `CatalogView`

Re-exported from [`parrot.datacatalog.catalog.CatalogView`](API-Reference-parrot.datacatalog.catalog).

## Alias `DataCatalog`

Re-exported from [`parrot.datacatalog.catalog.DataCatalog`](API-Reference-parrot.datacatalog.catalog).

## Alias `DataSource`

Re-exported from [`parrot.tools.dataset_manager.sources.base.DataSource`](API-Reference-parrot.tools.dataset_manager.sources.base).

## Alias `GovernedQuery`

Re-exported from [`parrot.semantic.models.GovernedQuery`](API-Reference-parrot.semantic.models).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.PermissionContext`](API-Reference-parrot.auth).

## Attribute `QUERY_FIELDS`

Type: `frozenset[str]`

## Alias `ResolvedEntry`

Re-exported from [`parrot.datacatalog.models.ResolvedEntry`](API-Reference-parrot.datacatalog.models).

## Alias `SemanticAccessError`

Re-exported from [`parrot.semantic.errors.SemanticAccessError`](API-Reference-parrot.semantic.errors).

## Class `SemanticBinding`

Frozen internal authority. Store no credentials. Resolve the live caller on every operation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `catalog` | `DataCatalog` |  |  |
| `catalog_ref` | `str` |  |  |
| `revision` | `str` |  |  |
| `connection_env` | `str` |  |  |

### Method `SemanticBinding.revision_of`

Digest the publication and dependency identities and versions of one resolved binding.

`revision_of(publication: ResolvedEntry, view: CatalogView) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `publication` | `ResolvedEntry` |  |  |
| `view` | `CatalogView` |  |  |

Returns: `str`

### Method `SemanticBinding.authorize_semantic_plan`

Check current scope, revision and physical SQL. Deny unsafe plans with CatalogAccessDenied.

`authorize_semantic_plan(plan: GovernedQuery) -> GovernedQuery`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan` | `GovernedQuery` |  | Governed plan produced for the live caller. |

Returns: `GovernedQuery` — A copy of the plan carrying only the catalog-authorized SQL.

Raises:

- `CatalogAccessDenied` — On any scope, subject, revision, lineage or rewrite mismatch.

## Class `SemanticDataSource`

Dataset source backed by one governed semantic model.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `toolkit` | `SemanticLayerToolkit` |  |  |
| `model` | `str` |  |  |
| `default_query` | `dict[str, Any] \| None` | `None` |  |
| `description` | `str \| None` | `None` |  |
| `routing_meta` | `dict \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `self_governed` | `bool` | Always True: the semantic layer governs access itself. |
| `has_builtin_cache` | `bool` | Always True: DatasetManager must not cache these rows. |
| `cache_key` | `str` | Identifier only; never a cache key for rows. |

### Method `SemanticDataSource.from_models_dir`

Build a SemanticLayerToolkit and bind ``model``; toolkit errors propagate unchanged.

`from_models_dir(*, name: str, model: str, models_dir: Path, dialect: str, default_query: dict[str, Any] | None = None, description: str | None = None, **toolkit_kwargs: Any) -> 'SemanticDataSource'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `model` | `str` |  |  |
| `models_dir` | `Path` |  |  |
| `dialect` | `str` |  |  |
| `default_query` | `dict[str, Any] \| None` | `None` |  |
| `description` | `str \| None` | `None` |  |
| `**toolkit_kwargs` | `Any` | `{}` |  |

Returns: `'SemanticDataSource'`

### Method `SemanticDataSource.describe`

Return static text describing how to query this source.

`describe() -> str`

Returns: `str`

### Method `SemanticDataSource.prefetch_schema`

Return ``{}``: visible members depend on the caller's role.

`prefetch_schema() -> dict[str, str]`

Returns: `dict[str, str]`

### Method `SemanticDataSource.current_owner`

Return the subject digest of the resolved context, or None; never raises.

`current_owner() -> str | None`

Returns: `str | None`

### Method `SemanticDataSource.fetch`

Run one governed semantic query and return its rows (see spec §3 M4 for errors).

A bound source fails closed until the governed pipeline accepts the binding.

`fetch(**params: Any) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**params` | `Any` | `{}` |  |

Returns: `pd.DataFrame`

## Alias `SemanticLayerToolkit`

Re-exported from [`parrot.semantic.toolkit.SemanticLayerToolkit`](API-Reference-parrot.semantic.toolkit).

## Alias `SemanticPolicyError`

Re-exported from [`parrot.semantic.errors.SemanticPolicyError`](API-Reference-parrot.semantic.errors).

## Alias `SemanticPublication`

Re-exported from [`parrot.datacatalog.models.SemanticPublication`](API-Reference-parrot.datacatalog.models).

## Alias `SemanticQuery`

Re-exported from [`parrot.semantic.models.SemanticQuery`](API-Reference-parrot.semantic.models).

## Alias `SemanticValidationError`

Re-exported from [`parrot.semantic.errors.SemanticValidationError`](API-Reference-parrot.semantic.errors).

## Alias `bind_semantic_context`

Re-exported from [`parrot.semantic.context.bind_semantic_context`](API-Reference-parrot.semantic.context).

## Alias `current_caller`

Re-exported from [`parrot.datacatalog.caller.current_caller`](API-Reference-parrot.datacatalog.caller).

## Alias `current_pctx`

Re-exported from [`parrot.semantic.context.current_pctx`](API-Reference-parrot.semantic.context).

## Alias `physical_table_identity`

Re-exported from [`parrot.datacatalog.models.physical_table_identity`](API-Reference-parrot.datacatalog.models).

## Alias `subject_digest`

Re-exported from [`parrot.semantic.governance.pipeline.subject_digest`](API-Reference-parrot.semantic.governance.pipeline).

## Function `validate_publication`

Check exact model graph coverage. Raise ValueError for missing, extra or ambiguous physical names.

The loaded schema, which includes every related model, is the authoritative graph: a mapping
that omits or adds a table is rejected even when the difference is an unused join. Drivers and
entry identities are checked against the caller's catalog view at binding and dispatch.

`validate_publication(toolkit: SemanticLayerToolkit, publication: SemanticPublication) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `toolkit` | `SemanticLayerToolkit` |  | Host toolkit holding the loaded model snapshot. |
| `publication` | `SemanticPublication` |  | Trusted publication payload. |

Raises:

- `ValueError` — If the model is not loaded or the table mapping differs from its graph.
