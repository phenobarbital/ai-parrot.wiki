# parrot_tools.whatif

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/whatif.py)

What-If Scenario Analysis Tool for AI-Parrot
Supports derived metrics, constraints, and optimization

## Alias `AbstractTool`

Re-exported from `parrot_tools.abstract.AbstractTool`.

## Class `Action`

Defines a possible action

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `column` | `str` |  |  |
| `operation` | `str` |  |  |
| `value` | `any` |  |  |
| `cost` | `float` | `0.0` |  |
| `affects_derived` | `bool` | `False` |  |
| `alternative_group` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `column` | `str` |  |  |
| `operation` | `str` |  |  |
| `value` | `any` |  |  |
| `cost` | `float` | `0.0` |  |
| `affects_derived` | `bool` | `False` |  |
| `alternative_group` | `Optional[str]` | `None` |  |

## Class `Constraint`

Defines a constraint

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  |  |
| `type` | `ConstraintType` |  |  |
| `value` | `float` |  |  |
| `reference_metric` | `Optional[str]` | `None` |  |
| `scope` | `Literal['overall', 'per_period']` | `'overall'` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  |  |
| `type` | `ConstraintType` |  |  |
| `value` | `float` |  |  |
| `reference_metric` | `Optional[str]` | `None` |  |
| `scope` | `Literal['overall', 'per_period']` | `'overall'` |  |

## Alias `ConstraintEvaluation`

Re-exported from [`parrot_tools.whatif_models.ConstraintEvaluation`](API-Reference-parrot_tools.whatif_models).

## Class `ConstraintType`

Type of constraint

## Class `CuratedTransformRegistration`

Host-only policy wrapping an A2UI :class:`RegisteredTransformer`.

Validates the host declaration (version, digest, params model, declared
effects and optimizable domains) and derives a normalized contract digest
from the params schema, declared columns/dtypes, aliases and domains.

shortcut: one DataFrame input and one selected DataFrame output per
transform; upgrade when an authorized multi-input contract with explicit
per-source snapshots is approved (spec §7 Known Shortcuts).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `registered` | `RegisteredTransformer` |  |  |
| `version` | `str` |  |  |
| `code_digest` | `str` |  |  |
| `params_model` | `type[BaseModel]` |  |  |
| `writes_columns` | `frozenset[str]` | `frozenset()` |  |
| `output_dtypes` | `dict[str, str]` |  |  |
| `changes_rows` | `bool` | `False` |  |
| `optimizable_params` | `dict[str, TransformParameterDomain]` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` | Registered transformer name from the A2UI manifest. |

### Method `CuratedTransformRegistration.validate_params`

Validate raw JSON params through the host model in strict mode.

Returns the normalized JSON params (``model_dump(mode="json")``);
never invokes the curated function (§2.5).

`validate_params(params: Mapping[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `params` | `Mapping[str, Any]` |  |  |

Returns: `dict[str, Any]`

### Method `CuratedTransformRegistration.describe`

Discovery payload: name/version/digest/schema/effects; never code or callables.

`describe() -> dict[str, Any]`

Returns: `dict[str, Any]`

## Alias `DecisionVariable`

Re-exported from [`parrot_tools.whatif_models.DecisionVariable`](API-Reference-parrot_tools.whatif_models).

## Class `DerivedMetric`

Calculated metric with explicit aggregation; additive sum remains the legacy default.

Rates should use ratio_of_sums with numerator and denominator columns.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `formula` | `str` |  |
| `description` | `Optional[str]` |  |

### Method `DerivedMetric.to_definition`

Preserve aggregation metadata across execution and analysis boundaries.

`to_definition() -> MetricDefinition`

Returns: `MetricDefinition`

## Alias `ExecutionLimits`

Re-exported from [`parrot_tools.whatif_models.ExecutionLimits`](API-Reference-parrot_tools.whatif_models).

## Alias `MetricDefinition`

Re-exported from [`parrot_tools.whatif_models.MetricDefinition`](API-Reference-parrot_tools.whatif_models).

## Alias `MetricDelta`

Re-exported from [`parrot_tools.whatif_models.MetricDelta`](API-Reference-parrot_tools.whatif_models).

## Class `MetricsCalculator`

Validate formulas and compute dependency-ordered metrics with declared aggregation.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `formulas` | `Dict[str, str]` |  |
| `descriptions` | `Dict[str, str]` |  |
| `definitions` | `Dict[str, MetricDefinition]` |  |

### Method `MetricsCalculator.register_metric`

Register a derived metric (legacy entry point, additive ``sum``).

`register_metric(name: str, formula: str, description: str = '')`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `formula` | `str` |  |  |
| `description` | `str` | `''` |  |

### Method `MetricsCalculator.register_definition`

Register a validated metric; reject cycles/unknown dependencies when preparing the schema.

`register_definition(definition: MetricDefinition) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `MetricDefinition` |  |  |

### Method `MetricsCalculator.calculate`

Calculate a derived metric through the restricted evaluator.

`calculate(df: pd.DataFrame, metric_name: str) -> pd.Series`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` |  |  |
| `metric_name` | `str` |  |  |

Returns: `pd.Series`

### Method `MetricsCalculator.add_to_dataframe`

Materialize all derived columns in a copy, in topological order.

Pre-existing derived columns are replaced so published data and
reported metrics always agree; index alignment is preserved.

`add_to_dataframe(df: pd.DataFrame) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` |  |  |

Returns: `pd.DataFrame`

### Method `MetricsCalculator.aggregate`

Aggregate a materialized metric according to its definition.

A metric with division (ratio) is never summed by inference: it
requires an explicit aggregation declaration. Returns ``None`` when
the value is undefined (all values skipped, zero denominator).

`aggregate(df: pd.DataFrame, metric_name: str) -> Optional[float]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` |  |  |
| `metric_name` | `str` |  |  |

Returns: `Optional[float]`

### Method `MetricsCalculator.get_base_value`

Legacy entry point over the same evaluator; undefined values raise a coded ValueError.

`get_base_value(df: pd.DataFrame, metric_name: str) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` |  |  |
| `metric_name` | `str` |  |  |

Returns: `float`

## Class `Objective`

Defines an optimization objective

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  |  |
| `type` | `ObjectiveType` |  |  |
| `target_value` | `Optional[float]` | `None` |  |
| `weight` | `float` | `1.0` |  |
| `scale` | `Optional[float]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  |  |
| `type` | `ObjectiveType` |  |  |
| `target_value` | `Optional[float]` | `None` |  |
| `weight` | `float` | `1.0` |  |
| `scale` | `Optional[float]` | `None` |  |

## Class `ObjectiveType`

Type of optimization objective

## Alias `PythonTransformRef`

Re-exported from [`parrot_tools.whatif_models.PythonTransformRef`](API-Reference-parrot_tools.whatif_models).

## Alias `RowFilter`

Re-exported from [`parrot_tools.whatif_models.RowFilter`](API-Reference-parrot_tools.whatif_models).

## Alias `ScenarioAction`

Re-exported from [`parrot_tools.whatif_models.ScenarioAction`](API-Reference-parrot_tools.whatif_models).

## Alias `ScenarioDefinition`

Re-exported from [`parrot_tools.whatif_models.ScenarioDefinition`](API-Reference-parrot_tools.whatif_models).

## Class `ScenarioOptimizer`

Optimizer with support for derived metrics

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_df` | `pd.DataFrame` |  |  |
| `calculator` | `MetricsCalculator` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `default_scales` | `Dict[str, float]` |  |
| `base_values` | `Dict[str, Optional[float]]` |  |

### Method `ScenarioOptimizer.evaluate_scenario`

Evaluate metrics of a scenario (including derived).

Values come from the declared aggregation of each metric; pct_change
follows the spec policy: ``(scenario - baseline) / abs(baseline) * 100``,
zero baseline with zero change -> 0, zero baseline with non-zero change
-> ``None`` (``ZERO_BASELINE``). NaN/Inf are never emitted.

`evaluate_scenario(df: pd.DataFrame) -> Dict[str, Dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` |  |  |

Returns: `Dict[str, Dict]`

### Method `ScenarioOptimizer.check_constraints`

Check if scenario meets constraints.

An undefined metric/ratio never passes silently: it is reported as a
violation with its reason. Pass ``metrics`` to reuse an evaluation
already materialized for the same frame.

`check_constraints(df: pd.DataFrame, constraints: List[Constraint], metrics: Optional[Dict[str, Dict]] = None) -> Tuple[bool, List[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` |  |  |
| `constraints` | `List[Constraint]` |  |  |
| `metrics` | `Optional[Dict[str, Dict]]` | `None` |  |

Returns: `Tuple[bool, List[str]]`

### Method `ScenarioOptimizer.assess_constraints`

Evaluate every constraint against an already materialized metric map.

Returns one ``(ConstraintEvaluation, message)`` pair per constraint;
``message`` is empty for satisfied constraints.

`assess_constraints(metrics: Dict[str, Dict], constraints: List[Constraint]) -> List[Tuple[ConstraintEvaluation, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metrics` | `Dict[str, Dict]` |  |  |
| `constraints` | `List[Constraint]` |  |  |

Returns: `List[Tuple[ConstraintEvaluation, str]]`

### Method `ScenarioOptimizer.objective_scale`

Positive normalization scale of an objective.

Without an explicit scale, ``max(abs(baseline), 1)`` is used and the
value is recorded in :attr:`default_scales` as a visible assumption.

`objective_scale(objective: Objective) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `objective` | `Objective` |  |  |

Returns: `float`

### Method `ScenarioOptimizer.objective_function`

Calculate the normalized weighted objective value (higher is better).

Each contribution is ``weight * direction * (value - baseline) / scale``
(target objectives use ``-abs(value - target) / scale``); there is no
implicit action-cost penalty. Pass ``metrics`` to reuse an evaluation.

`objective_function(df: pd.DataFrame, objectives: List[Objective], metrics: Optional[Dict[str, Dict]] = None) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` |  |  |
| `objectives` | `List[Objective]` |  |  |
| `metrics` | `Optional[Dict[str, Dict]]` | `None` |  |

Returns: `float`

### Method `ScenarioOptimizer.evaluate_candidate`

Materialize a candidate once; objectives and constraints share it.

`evaluate_candidate(df: pd.DataFrame, constraints: List[Constraint], objectives: List[Objective]) -> Tuple[Dict[str, Dict], List[Tuple[ConstraintEvaluation, str]], float]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` |  |  |
| `constraints` | `List[Constraint]` |  |  |
| `objectives` | `List[Objective]` |  |  |

Returns: `Tuple[Dict[str, Dict], List[Tuple[ConstraintEvaluation, str]], float]`

## Class `ScenarioResult`

Internal result with current/projection frames, actions and a cached summary.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scenario_name` | `str` |  |  |
| `base_df` | `pd.DataFrame` |  |  |
| `result_df` | `pd.DataFrame` |  |  |
| `actions` | `List[Action]` |  |  |
| `optimizer` | `ScenarioOptimizer` |  |  |
| `calculator` | `MetricsCalculator` |  |  |
| `projection_df` | `Optional[pd.DataFrame]` | `None` |  |
| `summary_cache` | `Optional[ScenarioSummary]` | `None` |  |
| `_metrics_cache` | `Optional[Dict[str, Dict]]` | `None` |  |
| `decision_values` | `Dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `scenario_name` | `str` |  |  |
| `base_df` | `pd.DataFrame` |  |  |
| `result_df` | `pd.DataFrame` |  |  |
| `actions` | `List[Action]` |  |  |
| `optimizer` | `ScenarioOptimizer` |  |  |
| `calculator` | `MetricsCalculator` |  |  |
| `projection_df` | `Optional[pd.DataFrame]` | `None` |  |
| `summary_cache` | `Optional[ScenarioSummary]` | `None` |  |
| `decision_values` | `Dict[str, Any]` | `field(default_factory=dict)` |  |

### Method `ScenarioResult.compare`

Return the legacy comparison shape plus status from the cached evaluation.

The metrics mapping is computed once (by the solver, from the same
evaluation used for objectives and constraints) and cached on the
result; repeated calls (table, verdict, visualization) never trigger
another calculation. A result without a feasible candidate has no
frame and therefore no metrics.

`compare() -> Dict`

Returns: `Dict`

### Method `ScenarioResult.visualize`

Generate visual summary of the scenario

`visualize() -> str`

Returns: `str`

## Alias `ScenarioSummary`

Re-exported from [`parrot_tools.whatif_models.ScenarioSummary`](API-Reference-parrot_tools.whatif_models).

## Alias `ToolResult`

Re-exported from `parrot_tools.abstract.ToolResult`.

## Alias `TransformParameterDomain`

Re-exported from [`parrot_tools.whatif_models.TransformParameterDomain`](API-Reference-parrot_tools.whatif_models).

## Alias `TransformProvenance`

Re-exported from [`parrot_tools.whatif_models.TransformProvenance`](API-Reference-parrot_tools.whatif_models).

## Attribute `WHATIF_SYSTEM_PROMPT`

## Class `WhatIfAction`

Possible action to take.

Preserve type/target/parameters; validate and normalize only supported
operation contracts. Legacy ``type`` names map onto the canonical
operations of :class:`parrot_tools.whatif_models.ScenarioAction`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `str` |  | Type: close_region, exclude_values, adjust_metric, set_value, scale_proportional |
| `target` | `str` |  |  |
| `parameters` | `Annotated[Dict, BeforeValidator(validate_dict_or_json)]` |  |  |

### Method `WhatIfAction.percentage_parameters`

Normalize an explicit multiplier into a fixed percentage without losing selectors.

`percentage_parameters() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `WhatIfAction.to_scenario_action`

Return the canonical action or raise a coded validation error
without applying any mutation.

Unknown types, unknown parameter keys, malformed JSON and non-finite
values are rejected here; a partially valid batch never becomes an
empty or silently defaulted action.

`to_scenario_action() -> ScenarioAction`

Returns: `ScenarioAction`

## Class `WhatIfConstraint`

Constraint for scenario

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `str` |  | Type: max_change, min_value, max_value, or ratio |
| `metric` | `str` |  |  |
| `value` | `float` |  |  |
| `reference_metric` | `Optional[str]` | `None` |  |
| `scope` | `Literal['overall', 'per_period']` | `'overall'` |  |

## Class `WhatIfDSL`

Compose validated tabular changes while preserving the original dataframe.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df` | `pd.DataFrame` |  |  |
| `name` | `str` | `'scenario'` |  |
| `definition` | `Optional[ScenarioDefinition]` | `None` |  |
| `transforms` | `Optional[Mapping[str, CuratedTransformRegistration]]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `objectives` | `List[Objective]` |  |
| `constraints` | `List[Constraint]` |  |
| `possible_actions` | `List[Action]` |  |
| `applied_actions` | `List[Action]` |  |
| `entity_key` | `List[str]` |  |
| `fixed_actions` | `List[ScenarioAction]` |  |
| `decisions` | `List[DecisionVariable]` |  |

### Method `WhatIfDSL.register_derived_metric`

Register a derived metric

`register_derived_metric(name: str, formula: str, description: str = '')`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `formula` | `str` |  |  |
| `description` | `str` | `''` |  |

### Method `WhatIfDSL.initialize_optimizer`

Initialize optimizer after registering metrics

`initialize_optimizer()`

### Method `WhatIfDSL.minimize`

Minimize a metric

`minimize(metric: str, weight: float = 1.0) -> WhatIfDSL`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  |  |
| `weight` | `float` | `1.0` |  |

Returns: `WhatIfDSL`

### Method `WhatIfDSL.maximize`

Maximize a metric

`maximize(metric: str, weight: float = 1.0) -> WhatIfDSL`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  |  |
| `weight` | `float` | `1.0` |  |

Returns: `WhatIfDSL`

### Method `WhatIfDSL.target`

Reach a target value

`target(metric: str, value: float, weight: float = 1.0) -> WhatIfDSL`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  |  |
| `value` | `float` |  |  |
| `weight` | `float` | `1.0` |  |

Returns: `WhatIfDSL`

### Method `WhatIfDSL.constrain_change`

Constraint: metric cannot change more than X%

`constrain_change(metric: str, max_pct: float, *, scope: Literal['overall', 'per_period'] = 'overall') -> WhatIfDSL`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  |  |
| `max_pct` | `float` |  |  |
| `scope` | `Literal['overall', 'per_period']` | `'overall'` |  |

Returns: `WhatIfDSL`

### Method `WhatIfDSL.constrain_min`

Constraint: metric must stay above X

`constrain_min(metric: str, min_value: float, *, scope: Literal['overall', 'per_period'] = 'overall') -> WhatIfDSL`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  |  |
| `min_value` | `float` |  |  |
| `scope` | `Literal['overall', 'per_period']` | `'overall'` |  |

Returns: `WhatIfDSL`

### Method `WhatIfDSL.constrain_max`

Constraint: metric must stay below X

`constrain_max(metric: str, max_value: float, *, scope: Literal['overall', 'per_period'] = 'overall') -> WhatIfDSL`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  |  |
| `max_value` | `float` |  |  |
| `scope` | `Literal['overall', 'per_period']` | `'overall'` |  |

Returns: `WhatIfDSL`

### Method `WhatIfDSL.constrain_ratio`

Constraint: ratio between two metrics

`constrain_ratio(metric: str, reference: str, max_ratio: float, *, scope: Literal['overall', 'per_period'] = 'overall') -> WhatIfDSL`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  |  |
| `reference` | `str` |  |  |
| `max_ratio` | `float` |  |  |
| `scope` | `Literal['overall', 'per_period']` | `'overall'` |  |

Returns: `WhatIfDSL`

### Method `WhatIfDSL.can_close_regions`

Define that regions can be closed

`can_close_regions(regions: Optional[List[str]] = None) -> WhatIfDSL`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `regions` | `Optional[List[str]]` | `None` |  |

Returns: `WhatIfDSL`

### Method `WhatIfDSL.can_exclude_values`

Define that specific values can be excluded from a column (generic version of can_close_regions)

`can_exclude_values(column: str, values: Optional[List[str]] = None) -> WhatIfDSL`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `column` | `str` |  |  |
| `values` | `Optional[List[str]]` | `None` |  |

Returns: `WhatIfDSL`

### Method `WhatIfDSL.can_adjust_metric`

Define that a metric can be adjusted.

`can_adjust_metric(metric: str, min_pct: float = -50, max_pct: float = 50, group_by: Optional[str] = None) -> WhatIfDSL`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metric` | `str` |  | Metric to adjust |
| `min_pct` | `float` | `-50` | Minimum % change |
| `max_pct` | `float` | `50` | Maximum % change |
| `group_by` | `Optional[str]` | `None` | Optional column to group by (e.g. 'region' or 'Project') |

Returns: `WhatIfDSL`

### Method `WhatIfDSL.can_scale_proportional`

Allow scaling a base metric and adjust others proportionally.

Example: Increase 'visits' and have 'revenue' and 'expenses' scale
according to revenue_per_visit and expenses_per_visit.

`can_scale_proportional(base_column: str, affected_columns: List[str], min_pct: float = -50, max_pct: float = 100, group_by: Optional[str] = None) -> WhatIfDSL`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_column` | `str` |  | Base column to scale (e.g., 'visits') |
| `affected_columns` | `List[str]` |  | Columns that adjust proportionally (e.g., ['revenue', 'expenses']) |
| `min_pct` | `float` | `-50` | Minimum % change |
| `max_pct` | `float` | `100` | Maximum % change |
| `group_by` | `Optional[str]` | `None` | Optional column to group by |

Returns: `WhatIfDSL`

### Method `WhatIfDSL.can_scale_entity`

Allow scaling specific entities (rows) by a percentage.

Example: Scale Project 'Belkin' Revenue and Expenses by -50%
This creates actions that filter by entity_column and scale target_columns.

`can_scale_entity(entity_column: str, target_columns: List[str], entities: Optional[List[str]] = None, min_pct: float = -100, max_pct: float = 100) -> WhatIfDSL`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entity_column` | `str` |  | Column to filter by (e.g., 'Project', 'region') |
| `target_columns` | `List[str]` |  | Columns to scale (e.g., ['Revenue', 'Expenses']) |
| `entities` | `Optional[List[str]]` | `None` | Specific entities to allow scaling. If None, uses all unique values. |
| `min_pct` | `float` | `-100` | Minimum % change (e.g., -50 for "reduce to 50%") |
| `max_pct` | `float` | `100` | Maximum % change |

Returns: `WhatIfDSL`

### Method `WhatIfDSL.add_action`

Append a fixed logical action; reject unknown keys, missing matches and conflicting effects.

The whole batch is prevalidated before any mutation: an invalid
action raises a coded error and the DSL keeps its previous state.

`add_action(action: ScenarioAction) -> WhatIfDSL`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `action` | `ScenarioAction` |  |  |

Returns: `WhatIfDSL`

### Method `WhatIfDSL.add_decision`

Register one bounded choice and its dependent effects; require valid domain and finite coefficients.

`add_decision(decision: DecisionVariable) -> WhatIfDSL`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `decision` | `DecisionVariable` |  |  |

Returns: `WhatIfDSL`

### Method `WhatIfDSL.solve`

Apply fixed actions or optimize bounded choices; report truthful status.

`solve(max_actions: int = 5, algorithm: str = 'greedy', *, mode: str = 'auto', limits: Optional[ExecutionLimits] = None) -> ScenarioResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_actions` | `int` | `5` | Maximum number of legacy actions / greedy rounds. |
| `algorithm` | `str` | `'greedy'` | ``greedy`` (heuristic), ``exhaustive`` (complete search) or ``genetic`` (deprecated alias of ``exhaustive``). |
| `mode` | `str` | `'auto'` | ``simulate`` applies every fixed action and checks the final state; ``optimize`` searches bounded decisions; ``auto`` picks ``optimize`` only when objectives or decisions exist (constraints alone never activate optimization). |
| `limits` | `Optional[ExecutionLimits]` | `None` | Host execution limits; defaults to :class:`ExecutionLimits`. |

Returns: `ScenarioResult` — class:`ScenarioResult` whose summary separates ``execution_status``, ``feasible``, ``search_complete`` and ``optimal``. A temporal definition also produces a separate ``projection_df`` while preserving the current ``result_df``. Without a feasible candidate ``result_df`` is ``None``.

Raises:

- `ValueError` — coded errors (``AMBIGUOUS_ACTION``, ``SEARCH_SPACE_LIMIT``,
``RESOURCE_LIMIT``, ``INVALID_DOMAIN`` ...).

## Class `WhatIfInput`

Input schema for WhatIfTool

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `scenario_description` | `str` |  |  |
| `df_name` | `Optional[str]` | `None` |  |
| `objectives` | `List[WhatIfObjective]` |  |  |
| `constraints` | `List[WhatIfConstraint]` |  |  |
| `possible_actions` | `List[WhatIfAction]` |  |  |
| `derived_metrics` | `List[DerivedMetric]` |  | Calculated metrics from existing columns |
| `max_actions` | `int` | `5` |  |
| `algorithm` | `str` | `'greedy'` |  |

## Class `WhatIfObjective`

Objective for scenario optimization

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `str` |  | Type: minimize, maximize, or target |
| `metric` | `str` |  | Column/metric name (can be derived) |
| `target_value` | `Optional[float]` | `None` |  |
| `weight` | `float` | `1.0` |  |

## Class `WhatIfTool`

What-If Analysis Tool with support for derived metrics and optimization.

Allows LLM to execute hypothetical scenarios on DataFrames,
optimize metrics under constraints, and compare results.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `args_schema` | `Type[BaseModel]` |  |
| `scenarios_cache` | `Dict[str, ScenarioResult]` | Solved scenarios the toolkit still retains for the current scope.  The tool object is shared across sessions, so it keeps no results itself: this is a fresh view over the toolkit state and therefore follows its scope isolation, quotas, TTL and cleanup. |

### Method `WhatIfTool.set_parent_agent`

Set reference to parent PandasAgent

`set_parent_agent(agent)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` |  |  |  |

### Method `WhatIfTool.get_input_schema`

`get_input_schema() -> type[BaseModel]`

Returns: `type[BaseModel]`

## Function `integrate_whatif_tool`

Integrate WhatIfTool into an existing PandasAgent.

`integrate_whatif_tool(agent) -> WhatIfTool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` |  |  | Instance of PandasAgent |

Returns: `WhatIfTool` — The WhatIfTool instance (for reference)

## Attribute `logger`

## Alias `project_scenario`

Re-exported from [`parrot_tools.whatif_temporal.project_scenario`](API-Reference-parrot_tools.whatif_temporal).

## Function `validate_dict_or_json`

Validate that value is a dict, or parse it from JSON string

`validate_dict_or_json(v: Any) -> Dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `Any` |  |  |

Returns: `Dict`
