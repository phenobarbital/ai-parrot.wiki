# parrot_tools.whatif_models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/whatif_models.py)

Validated JSON-only WhatIf contracts; no import from whatif.

Canonical Pydantic v2 models for the What-If Scenario Evolution feature
(FEAT-1021, spec revision 0.2, module M1). Every model forbids extra keys,
validates finite JSON values and typed discriminators so malformed input
fails before any mutation is applied to a scenario.

## Class `ConstraintEvaluation`

One constraint outcome; undefined never silently passes.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  |  |
| `scope` | `str` | `'overall'` |  |
| `period` | `Optional[date]` | `None` |  |
| `status` | `Literal['satisfied', 'violated', 'undefined']` |  |  |
| `actual` | `Optional[float]` | `None` |  |
| `limit` | `Optional[float]` | `None` |  |
| `reason` | `Optional[str]` | `None` |  |

## Class `DecisionVariable`

One bounded choice with increment bindings and transform bindings.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `domain` | `Literal['integer', 'real']` | `'real'` |  |
| `lower` | `float` |  |  |
| `upper` | `float` |  |  |
| `step` | `float` | `1.0` |  |
| `bindings` | `List[Dict[str, JSONValue]]` |  |  |
| `transform_bindings` | `List[TransformParameterBinding]` |  |  |

## Class `ExecutionLimits`

P2 host limits; positive integers/floats, LLM input can only reduce.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_evaluations` | `int` | `10000` |  |
| `timeout_s` | `float` | `30.0` |  |
| `max_rows` | `int` | `1000000` |  |
| `max_input_bytes` | `int` | `268435456` |  |
| `max_workers` | `int` | `1` |  |
| `queue_size` | `int` | `4` |  |

## Attribute `JSONScalar`

## Attribute `JSONValue`

## Class `MetricDefinition`

Declared metric with explicit aggregation and null policy.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `formula` | `Optional[str]` | `None` |  |
| `aggregation` | `Literal['sum', 'mean', 'weighted_mean', 'ratio_of_sums', 'count', 'nunique', 'last']` | `'sum'` |  |
| `numerator` | `Optional[str]` | `None` |  |
| `denominator` | `Optional[str]` | `None` |  |
| `weight_column` | `Optional[str]` | `None` |  |
| `unit` | `Optional[str]` | `None` |  |
| `currency` | `Optional[str]` | `None` |  |
| `domain` | `Literal['integer', 'real']` | `'real'` |  |
| `null_policy` | `Literal['error', 'skip']` | `'error'` |  |
| `report` | `bool` | `True` |  |
| `horizon_aggregation` | `Literal['sum', 'last', 'ratio_of_sums']` | `'sum'` |  |

## Class `MetricDelta`

JSON-safe per-metric delta; undefined values are None with a reason.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `baseline` | `Optional[float]` | `None` |  |
| `value` | `Optional[float]` | `None` |  |
| `change` | `Optional[float]` | `None` |  |
| `pct_change` | `Optional[float]` | `None` |  |
| `unit` | `Optional[str]` | `None` |  |
| `currency` | `Optional[str]` | `None` |  |
| `valid_count` | `int` | `0` |  |
| `omitted_count` | `int` | `0` |  |
| `reason` | `Optional[str]` | `None` |  |

## Class `PythonTransformRef`

Name/version/params reference only; forbid source code, imports and
client-supplied digests (AC19).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `transformer` | `str` |  |  |
| `version` | `str` |  |  |
| `params` | `Dict[str, JSONValue]` |  |  |
| `input_alias` | `str` | `'source'` |  |
| `output` | `str` | `'result'` |  |

## Class `RowFilter`

One conjunctive typed row filter; arity validated per operator.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `column` | `str` |  |  |
| `operator` | `Literal['eq', 'in', 'gt', 'ge', 'lt', 'le', 'is_null']` |  |  |
| `value` | `Union[JSONScalar, List[JSONScalar]]` | `None` |  |

## Class `ScenarioAction`

Canonical scenario action; field combination validated per operation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `operation` | `Literal['scale', 'increment', 'set_value', 'insert_rows', 'remove_rows', 'scale_proportional', 'python_transform']` |  |  |
| `where` | `List[RowFilter]` |  |  |
| `column` | `Optional[str]` | `None` |  |
| `value` | `JSONScalar` | `None` |  |
| `scope` | `Literal['per_row', 'per_group', 'total']` | `'per_row'` |  |
| `group_by` | `List[str]` |  |  |
| `allocation` | `Optional[Literal['equal', 'weighted']]` | `None` |  |
| `weight_column` | `Optional[str]` | `None` |  |
| `rows` | `List[Dict[str, JSONValue]]` |  |  |
| `effects` | `Dict[str, str]` |  |  |
| `compose` | `bool` | `False` |  |
| `allow_empty` | `bool` | `False` |  |
| `python` | `Optional[PythonTransformRef]` | `None` |  |

## Class `ScenarioDefinition`

Validated schema-versioned definition; rejects unknown operations,
fields and invalid limits.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_version` | `Literal[1]` | `1` |  |
| `description` | `str` | `''` |  |
| `dataset_name` | `Optional[str]` | `None` |  |
| `entity_key` | `List[str]` |  |  |
| `granularity` | `Optional[str]` | `None` |  |
| `mode` | `Literal['simulate', 'optimize', 'auto']` | `'auto'` |  |
| `metrics` | `List[MetricDefinition]` |  |  |
| `actions` | `List[ScenarioAction]` |  |  |
| `decisions` | `List[DecisionVariable]` |  |  |
| `assumptions` | `Dict[str, JSONScalar]` |  |  |
| `temporal` | `Optional[TemporalConfig]` | `None` |  |

## Class `ScenarioSummary`

JSON-safe execution and feasibility result; never serializes a
dataframe or a non-finite float.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_version` | `Literal[1]` | `1` |  |
| `scenario_id` | `str` |  |  |
| `run_id` | `str` |  |  |
| `revision` | `int` | `0` |  |
| `baseline_fingerprint` | `Optional[str]` | `None` |  |
| `execution_status` | `Literal['completed', 'limit_reached', 'no_feasible_candidate', 'failed']` | `'completed'` |  |
| `feasible` | `Optional[bool]` | `None` |  |
| `search_complete` | `bool` | `True` |  |
| `optimal` | `bool` | `False` |  |
| `metrics` | `Dict[str, MetricDelta]` |  |  |
| `constraints` | `List[ConstraintEvaluation]` |  |  |
| `actions_requested` | `int` | `0` |  |
| `actions_applied` | `int` | `0` |  |
| `actions_rejected` | `int` | `0` |  |
| `assumptions` | `Dict[str, JSONScalar]` |  |  |
| `warnings` | `List[str]` |  |  |
| `evaluations` | `int` | `0` |  |
| `elapsed_s` | `Optional[float]` | `None` |  |
| `result_dataset` | `Optional[str]` | `None` |  |
| `projection_dataset` | `Optional[str]` | `None` |  |
| `transforms` | `List[TransformProvenance]` |  |  |

## Class `TemporalConfig`

Monthly calendar and column classification for P3 projection.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `start` | `date` |  |  |
| `end` | `date` |  |  |
| `frequency` | `Literal['MS']` | `'MS'` |  |
| `entity_key` | `List[str]` |  |  |
| `effective_from` | `Optional[str]` | `None` |  |
| `effective_to` | `Optional[str]` | `None` |  |
| `column_kinds` | `Dict[str, Literal['recurring', 'one_time', 'stock']]` |  |  |
| `assume_active_for_horizon` | `bool` | `False` |  |

## Class `TransformParameterBinding`

Bind one declared numeric parameter to a decision/sample variable.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `variable_id` | `str` |  |  |
| `action_id` | `str` |  |  |
| `parameter` | `str` |  |  |
| `offset` | `float` | `0.0` |  |
| `coefficient` | `float` | `1.0` |  |

## Class `TransformParameterDomain`

Finite host-declared bounds and positive step; candidates can only
restrict them.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `domain` | `Literal['integer', 'real']` | `'real'` |  |
| `lower` | `float` |  |  |
| `upper` | `float` |  |  |
| `step` | `float` | `1.0` |  |

## Class `TransformProvenance`

Immutable JSON execution identity fixed by the host; never exposes
Python objects or host paths.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `action_id` | `str` |  |  |
| `transformer` | `str` |  |  |
| `version` | `str` |  |  |
| `code_digest` | `str` |  |  |
| `params` | `Dict[str, JSONValue]` |  |  |
| `input_alias` | `str` | `'source'` |  |
| `output` | `str` | `'result'` |  |
| `contract_digest` | `str` |  |  |
| `environment_versions` | `Dict[str, str]` |  |  |
