# parrot.semantic.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-semantic/src/parrot/semantic/models.py)

Semantic query and result contracts.

## Class `CompiledQuery`

Pre-governance compiler output without subject-derived content.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `sql` | `str` |  |  |
| `dialect` | `str` |  |  |
| `members` | `tuple[str, ...]` |  |  |
| `tables` | `tuple[str, ...]` |  |  |
| `cache_key` | `str` |  |  |

## Class `FilterGroup`

A nested boolean group of semantic filters.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `op` | `Literal['and', 'or']` |  |  |
| `items` | `list['FilterLeaf \| FilterGroup']` |  |  |

### Method `FilterGroup.require_items`

Reject empty boolean groups.

`require_items() -> 'FilterGroup'`

Returns: `'FilterGroup'`

## Class `FilterLeaf`

A typed predicate over one semantic member.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `member` | `str` |  |  |
| `op` | `FilterOp` |  |  |
| `values` | `list[str \| int \| float \| bool]` |  |  |

### Method `FilterLeaf.validate_value_arity`

Require the operator's defined number of filter values.

`validate_value_arity() -> 'FilterLeaf'`

Returns: `'FilterLeaf'`

## Attribute `FilterOp`

## Class `GovernedQuery`

Governed executable query with provenance and physical lineage.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `sql` | `str` |  |  |
| `dialect` | `str` |  |  |
| `driver` | `str` |  |  |
| `tables` | `tuple[str, ...]` |  |  |
| `rls_applied` | `tuple[str, ...]` |  |  |
| `masked_columns` | `tuple[str, ...]` |  |  |
| `limit` | `int` |  |  |
| `subject_digest` | `str` |  |  |
| `members` | `tuple[str, ...]` |  |  |
| `physical_columns` | `tuple[str, ...]` |  |  |

## Attribute `Grain`

## Class `Limits`

Default and maximum row caps with positive ordered values.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `default` | `int` | `1000` |  |
| `max` | `int` | `10000` |  |

### Method `Limits.validate_ordering`

Require positive defaults that do not exceed the maximum.

`validate_ordering() -> 'Limits'`

Returns: `'Limits'`

## Class `ModelMember`

Catalog metadata whose access is determined by policy.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `kind` | `Literal['metric', 'dimension', 'time_dimension', 'entity']` |  |  |
| `description` | `str` | `''` |  |
| `grain` | `Grain \| None` | `None` |  |
| `sensitive` | `bool` | `False` |  |

## Class `OrderBy`

A semantic member ordering clause.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `member` | `str` |  |  |
| `grain` | `Grain \| None` | `None` |  |
| `desc` | `bool` | `False` |  |

## Class `SemanticQuery`

Validated, credential-free request for a semantic query.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  |  |
| `metrics` | `list[str]` |  |  |
| `dimensions` | `list[str]` |  |  |
| `time_dimensions` | `list[TimeDimension]` |  |  |
| `filters` | `FilterGroup \| None` | `None` |  |
| `order_by` | `list[OrderBy]` |  |  |
| `limit` | `int \| None` | `None` |  |
| `offset` | `int` | `0` |  |
| `timezone` | `str \| None` | `None` |  |
| `saved_query` | `str \| None` | `None` |  |

### Method `SemanticQuery.validate_structure`

Validate structural query constraints before model resolution.

`validate_structure() -> 'SemanticQuery'`

Returns: `'SemanticQuery'`

### Method `SemanticQuery.canonical_json`

Return sorted-key, whitespace-free JSON for versioned cache keys.

`canonical_json() -> str`

Returns: `str`

### Method `SemanticQuery.validate_against`

Reject unknown members, mixed filter kinds, and invalid time grains.

`validate_against(member_kinds: dict[str, str], time_dimensions: set[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `member_kinds` | `dict[str, str]` |  | Mapping from member name to its semantic kind. |
| `time_dimensions` | `set[str]` |  | Names of time dimensions exposed by the model. |

Raises:

- `SemanticValidationError` — If a referenced member or time grain is invalid.

## Class `SemanticQueryResult`

Rows and execution metadata returned by the semantic layer.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `columns` | `list[str]` |  |  |
| `rows` | `list[dict[str, Any]]` |  |  |
| `row_count` | `int` |  |  |
| `truncated` | `bool` |  |  |
| `duration_ms` | `int` |  |  |
| `compiled_sql` | `str` |  |  |
| `audit_id` | `str` |  |  |
| `result_id` | `str \| None` | `None` |  |

## Alias `SemanticValidationError`

Re-exported from [`parrot.semantic.errors.SemanticValidationError`](API-Reference-parrot.semantic.errors).

## Class `TimeDimension`

A time dimension and its required aggregation grain.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `grain` | `Grain \| None` | `None` |  |
| `date_range` | `tuple[str, str] \| None` | `None` |  |

### Method `TimeDimension.require_grain`

Require a grain for each selected time dimension.

`require_grain() -> 'TimeDimension'`

Returns: `'TimeDimension'`
