# parrot.semantic.engines.native

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-semantic/src/parrot/semantic/engines/native.py)

Sole native SQL AST compiler; no warehouse connection or engine dispatch.

## Alias `CompiledQuery`

Re-exported from [`parrot.semantic.models.CompiledQuery`](API-Reference-parrot.semantic.models).

## Alias `FilterGroup`

Re-exported from [`parrot.semantic.models.FilterGroup`](API-Reference-parrot.semantic.models).

## Alias `FilterLeaf`

Re-exported from [`parrot.semantic.models.FilterLeaf`](API-Reference-parrot.semantic.models).

## Alias `Grain`

Re-exported from [`parrot.semantic.models.Grain`](API-Reference-parrot.semantic.models).

## Alias `LoadedModel`

Re-exported from [`parrot.semantic.loader.LoadedModel`](API-Reference-parrot.semantic.loader).

## Alias `Metric`

Re-exported from [`parrot.semantic.model.Metric`](API-Reference-parrot.semantic.model).

## Attribute `NATIVE_AGGREGATIONS`

## Class `NativeCompiler`

Compile the closed semantic grammar to deterministic dialect SQL.

Instances hold only the immutable loaded model; every compilation builds its own plan.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `LoadedModel` |  |  |

### Method `NativeCompiler.dependencies`

Return qualified metric names the metric depends on, dependencies first.

`dependencies(metric: str) -> tuple[str, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  | A bare root-model or ``model.metric`` qualified metric name. |

Returns: `tuple[str, ...]` — Deterministic post-order of qualified names ending with the metric itself.

### Method `NativeCompiler.compile`

Build SELECT with typed filters, physical provenance and deterministic keys.

`compile(query: SemanticQuery, dialect: str) -> CompiledQuery`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `SemanticQuery` |  |  |
| `dialect` | `str` |  |  |

Returns: `CompiledQuery`

## Alias `Relationship`

Re-exported from [`parrot.semantic.model.Relationship`](API-Reference-parrot.semantic.model).

## Alias `SemanticModel`

Re-exported from [`parrot.semantic.model.SemanticModel`](API-Reference-parrot.semantic.model).

## Alias `SemanticQuery`

Re-exported from [`parrot.semantic.models.SemanticQuery`](API-Reference-parrot.semantic.models).

## Alias `SemanticValidationError`

Re-exported from [`parrot.semantic.errors.SemanticValidationError`](API-Reference-parrot.semantic.errors).
