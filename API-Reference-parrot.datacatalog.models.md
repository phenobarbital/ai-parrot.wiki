# parrot.datacatalog.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/datacatalog/models.py)

Catalog shapes, validation, and the code-only trusted sentinel.

## Alias `CATALOG_NAME_PATTERN`

Re-exported from [`parrot.tools.dataset_manager.config.CATALOG_NAME_PATTERN`](API-Reference-parrot.tools.dataset_manager.config).

## Class `CatalogAccessDenied`

Data access denied without disclosing inaccessible entries.

## Class `CatalogEntry`

A curated descriptor without persisted credentials.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entry_id` | `str \| None` | `None` |  |
| `name` | `str` |  |  |
| `tenant` | `str \| None` | `None` |  |
| `category` | `str` |  |  |
| `data_type` | `str \| None` | `None` |  |
| `product` | `str \| None` | `None` |  |
| `confidentiality` | `Confidentiality` | `Confidentiality.INTERNAL` |  |
| `description` | `str \| None` | `None` |  |
| `payload` | `Annotated[Union[DatasourceSpec, SemanticPublication], Field(discriminator='kind')]` |  |  |
| `connection_env` | `str \| None` | `None` |  |
| `tenant_key` | `str \| None` | `None` |  |
| `source_tenant` | `str \| None` | `None` |  |
| `metadata` | `dict[str, Any] \| None` | `None` |  |
| `refreshed_at` | `datetime \| None` | `None` |  |
| `is_active` | `bool` | `True` |  |
| `version` | `int` | `1` |  |
| `owner` | `str \| None` | `None` |  |

## Class `CatalogGrant`

Conjunctive agent filters; None means unrestricted within caller access.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `categories` | `list[str] \| None` | `None` |  |
| `data_types` | `list[str] \| None` | `None` |  |
| `products` | `list[str] \| None` | `None` |  |
| `names` | `list[str] \| None` | `None` |  |
| `tenant` | `str \| None` | `None` |  |

### Method `CatalogGrant.matches`

Check every configured filter against an entry.

``tenant`` pins the active tenant; global entries (``entry.tenant is None``) stay eligible.

`matches(entry: CatalogEntry) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `CatalogEntry` |  |  |

Returns: `bool`

## Class `Confidentiality`

Increasing access clearance.

## Alias `DatasourceSpec`

Re-exported from [`parrot.tools.dataset_manager.config.DatasourceSpec`](API-Reference-parrot.tools.dataset_manager.config).

## Class `ResolvedEntry`

One visible entry under its effective tenant and public name.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `CatalogEntry` |  |  |
| `tenant` | `str \| None` |  |  |
| `exposed_name` | `str` |  |  |

## Class `SemanticPublication`

Trusted payload. Validate a nonempty exact table-to-entry mapping or raise ValueError.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['semantic_model']` |  |  |
| `model` | `str` |  |  |
| `tables` | `dict[str, str]` |  |  |

## Attribute `TRUSTED_INTERNAL`

Type: `Final`

## Function `physical_table_identity`

Return the comparison identity of a physical table name (case-folded, without ``public.``).

`physical_table_identity(table: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `str` |  |  |

Returns: `str`
