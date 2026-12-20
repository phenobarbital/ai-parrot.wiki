# parrot.knowledge.manuals.datasource

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/manuals/datasource.py)

``manualcard`` ontology datasource: catalog cards to entity records (FEAT-601 M8).

## Attribute `ENTITY_FIELDS`

Type: `dict[str, frozenset[str]]`

## Attribute `ENTITY_ROUTING_ORDER`

Type: `tuple[tuple[str, str], ...]`

## Class `ManualCardDataSource`

Project the manual catalog into ontology entity records.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `SOURCE_NAME` |  |
| `config` | `Optional[dict[str, Any]]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `catalog` | `ManualCatalogStore` |  |
| `include_inactive` | `bool` |  |

### Method `ManualCardDataSource.infer_entity`

Route a field request to an entity by its first fixed key marker.

`infer_entity(fields: Optional[list[str]]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fields` | `Optional[list[str]]` |  |  |

Returns: `str`

### Method `ManualCardDataSource.records_for`

Project one entity's records; unknown entity requests fail loudly.

`records_for(entity: str, *, filters: Optional[dict[str, Any]] = None) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entity` | `str` |  |  |
| `filters` | `Optional[dict[str, Any]]` | `None` |  |

Returns: `list[dict[str, Any]]`

### Method `ManualCardDataSource.snapshot`

Return all eight prevalidated entities for graph-loader preflight.

`snapshot(*, filters: Optional[dict[str, Any]] = None) -> dict[str, list[dict[str, Any]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filters` | `Optional[dict[str, Any]]` | `None` |  |

Returns: `dict[str, list[dict[str, Any]]]`

### Method `ManualCardDataSource.extract`

Extract one entity's records; catalog failures propagate unchanged.

`extract(fields: list[str] | None = None, filters: dict[str, Any] | None = None) -> 'ExtractionResult'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fields` | `list[str] \| None` | `None` |  |
| `filters` | `dict[str, Any] \| None` | `None` |  |

Returns: `'ExtractionResult'`

### Method `ManualCardDataSource.list_fields`

Return every field supplied by any owned manuals entity.

`list_fields() -> list[str]`

Returns: `list[str]`

## Attribute `SOURCE_NAME`

## Class `UnknownFieldRequest`

A field request that no manuals entity owns, or an ambiguous mix of two.

## Function `register`

Register under ``manualcard``; idempotent and optional-loader safe.

`register() -> None`
