# parrot.semantic.model

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-semantic/src/parrot/semantic/model.py)

Frozen, clean-room semantic graph built from public format definitions.

## Class `Dimension`

Named physical dimension with optional time grain.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `kind` | `Literal['categorical', 'numeric', 'time']` |  |  |
| `column` | `str` |  |  |
| `grain` | `Grain \| None` | `None` |  |

### Method `Dimension.model_post_init`

Validate the time-grain contract.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

## Alias `FilterGroup`

Re-exported from [`parrot.semantic.models.FilterGroup`](API-Reference-parrot.semantic.models).

## Alias `Grain`

Re-exported from [`parrot.semantic.models.Grain`](API-Reference-parrot.semantic.models).

## Class `Metric`

An aggregate input or a closed derived-metric expression.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `agg` | `Literal['sum', 'count', 'count_distinct', 'avg', 'min', 'max'] \| None` | `None` |  |
| `column` | `str \| None` | `None` |  |
| `sql` | `str \| None` | `None` |  |
| `filter` | `FilterGroup \| None` | `None` |  |

### Method `Metric.model_post_init`

Enforce mutually exclusive aggregate and derived shapes.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

## Class `Relationship`

Declared paired keys from one-side primary key to many-side foreign key.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `from_model` | `str` |  |  |
| `to_model` | `str` |  |  |
| `cardinality` | `Literal['one_to_many']` |  |  |
| `from_columns` | `tuple[str, ...]` |  |  |
| `to_columns` | `tuple[str, ...]` |  |  |
| `join_type` | `Literal['inner', 'left']` | `'left'` |  |

### Method `Relationship.model_post_init`

Reject malformed local key pairs before graph resolution.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

## Class `SemanticModel`

Physical schema and semantic members, with a canonical digest.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `table` | `str` |  |  |
| `columns` | `dict[str, str]` |  |  |
| `primary_key` | `tuple[str, ...]` |  |  |
| `dimensions` | `tuple[Dimension, ...]` |  |  |
| `metrics` | `tuple[Metric, ...]` |  |  |
| `relationships` | `tuple[Relationship, ...]` |  |  |

### Method `SemanticModel.model_post_init`

Publish an immutable snapshot of the physical schema.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `SemanticModel.digest`

Return canonical JSON SHA-256 without mutating nested definitions.

`digest() -> str`

Returns: `str`

## Alias `SemanticPolicyError`

Re-exported from [`parrot.semantic.errors.SemanticPolicyError`](API-Reference-parrot.semantic.errors).

## Function `validate_model_graph`

Reject unresolved references, cycles, incompatible keys and ambiguous joins.

`validate_model_graph(models: dict[str, SemanticModel]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `models` | `dict[str, SemanticModel]` |  | Models keyed by their declared names. |

Raises:

- `SemanticPolicyError` — If any physical, metric, or relationship contract is invalid.
