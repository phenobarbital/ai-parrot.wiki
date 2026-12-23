# parrot_tools.whatif_toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/whatif_toolkit.py)

WhatIf Toolkit — scoped, versioned What-If scenario analysis.

10. analyze_scenario — run bounded statistical analysis on a scenario

State is scoped by the trusted host context ``(tenant, memory_key_id,
user_id, session_id)``, versioned by ``definition_revision`` with
compare-and-swap edits, and bounded by retention quotas (spec FEAT-1021 M5).

The CPU dispatch seam ``_dispatch_solve`` hands each run to the private
``ScenarioRuntime`` (``whatif_runtime``): one dedicated ``spawn`` process per
job, bounded queue, real cancellation/deadline and cleanup on ``_close``.

## Alias `AbstractToolkit`

Re-exported from `parrot_tools.toolkit.AbstractToolkit`.

## Class `AddActionsInput`

Input for add_actions tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `scenario_id` | `str` |  | Scenario ID from describe_scenario |
| `actions` | `List[WhatIfAction]` |  | Actions to add to the scenario |

## Class `CompareScenariosInput`

Input for compare_scenarios tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `scenario_ids` | `List[str]` |  | Two or more scenario IDs to compare side by side |

## Alias `CuratedTransformRegistration`

Re-exported from [`parrot_tools.whatif.CuratedTransformRegistration`](API-Reference-parrot_tools.whatif).

## Alias `DerivedMetric`

Re-exported from [`parrot_tools.whatif.DerivedMetric`](API-Reference-parrot_tools.whatif).

## Class `DescribeScenarioInput`

Input for describe_scenario tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `df_name` | `str` |  | Name or alias of the dataset to analyze |
| `scenario_description` | `str` |  | Natural language description of the scenario |
| `derived_metrics` | `List[DerivedMetric]` |  | Calculated metrics (e.g., ebitda = revenue - expenses) |

## Alias `ExecutionLimits`

Re-exported from [`parrot_tools.whatif_models.ExecutionLimits`](API-Reference-parrot_tools.whatif_models).

## Alias `MetricDelta`

Re-exported from [`parrot_tools.whatif_models.MetricDelta`](API-Reference-parrot_tools.whatif_models).

## Alias `MetricsCalculator`

Re-exported from [`parrot_tools.whatif.MetricsCalculator`](API-Reference-parrot_tools.whatif).

## Class `QuickImpactInput`

Input for quick_impact tool -- the simple fast-path.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `df_name` | `str` |  | Name or alias of the dataset |
| `action_description` | `str` |  | Natural language: 'remove Belkin', 'increase visits by 30%', 'close North region' |
| `action_type` | `str` |  | Type: exclude_values, scale_entity, adjust_metric, scale_proportional, close_region |
| `target` | `str` |  | Column or entity to act on |
| `parameters` | `Dict[str, Any]` |  | Action-specific parameters |

## Class `RetentionPolicy`

Host-configurable retention quotas (defaults from spec §3).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_scenarios` | `int` | `100` |  |
| `max_runs_per_scenario` | `int` | `20` |  |
| `max_bytes` | `int` | `256 * 1024 * 1024` |  |
| `ttl_s` | `float` | `3600.0` |  |

## Class `RunRecord`

One immutable execution of one definition revision (never overwritten).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  |  |
| `revision` | `int` |  |  |
| `definition_fingerprint` | `str` |  |  |
| `summary` | `Dict[str, Any]` |  |  |
| `result_name` | `Optional[str]` | `None` |  |
| `registered` | `bool` | `False` |  |
| `nbytes` | `int` | `0` |  |
| `created_at` | `datetime` |  |  |
| `result` | `Any` | `None` |  |
| `dm` | `Any` | `None` |  |
| `pandas_tool` | `Any` | `None` |  |

## Alias `ScenarioAction`

Re-exported from [`parrot_tools.whatif_models.ScenarioAction`](API-Reference-parrot_tools.whatif_models).

## Alias `ScenarioDefinition`

Re-exported from [`parrot_tools.whatif_models.ScenarioDefinition`](API-Reference-parrot_tools.whatif_models).

## Alias `ScenarioResult`

Re-exported from [`parrot_tools.whatif.ScenarioResult`](API-Reference-parrot_tools.whatif).

## Alias `ScenarioRuntime`

Re-exported from [`parrot_tools.whatif_runtime.ScenarioRuntime`](API-Reference-parrot_tools.whatif_runtime).

## Class `ScenarioState`

Internal state for a scenario being built incrementally.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `description` | `str` |  |  |
| `df_name` | `str` |  |  |
| `df` | `pd.DataFrame` |  |  |
| `derived_metrics` | `List[DerivedMetric]` |  |  |
| `actions` | `List[Any]` |  |  |
| `objectives` | `List[Any]` |  |  |
| `constraints` | `List[Any]` |  |  |
| `result` | `Optional[Any]` | `None` |  |
| `created_at` | `datetime` |  |  |
| `scope` | `Tuple[str, str, str, str]` | `('', '', '', '')` |  |
| `definition_revision` | `int` | `1` |  |
| `solved_revision` | `Optional[int]` | `None` |  |
| `base_fingerprint` | `str` | `''` |  |
| `definition_fingerprint` | `str` | `''` |  |
| `metadata` | `Dict[str, Any]` |  |  |
| `definition` | `Optional[ScenarioDefinition]` | `None` |  |
| `canonical_actions` | `List[ScenarioAction]` |  |  |
| `transforms` | `List[TransformProvenance]` |  |  |
| `runs` | `List[RunRecord]` |  |  |
| `revisions` | `Dict[int, Dict[str, Any]]` |  |  |
| `active_runs` | `int` | `0` |  |
| `origin_dm` | `Any` | `None` |  |
| `origin_pandas` | `Any` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `is_ready` | `bool` | Scenario has at least one action (or decision) defined. |
| `is_solved` | `bool` | The CURRENT definition revision has been simulated. |

## Alias `ScenarioSummary`

Re-exported from [`parrot_tools.whatif_models.ScenarioSummary`](API-Reference-parrot_tools.whatif_models).

## Attribute `Scope`

## Class `SetConstraintsInput`

Input for set_constraints tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `scenario_id` | `str` |  | Scenario ID from describe_scenario |
| `objectives` | `List[WhatIfObjective]` |  | Optimization objectives (minimize, maximize, target) |
| `constraints` | `List[WhatIfConstraint]` |  | Constraints to respect (max_change, min_value, max_value, ratio) |

## Class `SimulateInput`

Input for simulate tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `scenario_id` | `str` |  | Scenario ID from describe_scenario |
| `algorithm` | `str` | `'greedy'` | Algorithm: 'greedy' or 'genetic' |
| `max_actions` | `int` | `5` | Maximum actions to apply |

## Alias `TransformProvenance`

Re-exported from [`parrot_tools.whatif_models.TransformProvenance`](API-Reference-parrot_tools.whatif_models).

## Attribute `WHATIF_PROMPT_LAYER`

## Attribute `WHATIF_TOOLKIT_SYSTEM_PROMPT`

## Alias `WhatIfAction`

Re-exported from [`parrot_tools.whatif.WhatIfAction`](API-Reference-parrot_tools.whatif).

## Alias `WhatIfConstraint`

Re-exported from [`parrot_tools.whatif.WhatIfConstraint`](API-Reference-parrot_tools.whatif).

## Alias `WhatIfDSL`

Re-exported from [`parrot_tools.whatif.WhatIfDSL`](API-Reference-parrot_tools.whatif).

## Alias `WhatIfObjective`

Re-exported from [`parrot_tools.whatif.WhatIfObjective`](API-Reference-parrot_tools.whatif).

## Class `WhatIfToolkit`

What-If scenario analysis toolkit for simulating hypothetical changes on datasets.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset_manager` | `Optional[Any]` | `None` | Optional fixed catalog. |
| `pandas_tool` | `Optional[Any]` | `None` | Optional fixed pandas REPL tool. |
| `dataset_manager_provider` | `Optional[Callable[[], Any]]` | `None` | Resolved on EVERY call (live agent catalog). |
| `pandas_tool_provider` | `Optional[Callable[[], Any]]` | `None` | Resolved on EVERY call. |
| `scope_provider` | `Optional[Callable[[], Tuple[Any, Any, Any, Any]]]` | `None` | Returns ``(tenant, memory_key_id, user_id, session_id)``; defaults to the host ContextVars. Never a tool argument. |
| `transform_catalog_factory` | `Optional[Callable[[], Mapping[str, CuratedTransformRegistration]]]` | `None` | Importable module-level zero-argument function returning ``{name: CuratedTransformRegistration}``. |
| `allowed_transformers_provider` | `Optional[Callable[[], FrozenSet[str]]]` | `None` | Names enabled in the current scope; without it zero transformers are enabled. |
| `execution_limits` | `Optional[ExecutionLimits]` | `None` | Host execution limits forwarded to the solver. |
| `retention` | `Optional[RetentionPolicy]` | `None` | Quotas; defaults to 100 scenarios, 20 runs, 256 MiB, 3600 s. |
| `clock` | `Optional[Callable[[], float]]` | `None` | Monotonic clock (injectable for tests). |
| `**kwargs` | `Any` | `{}` |  |

### Method `WhatIfToolkit.cleanup`

Release every scenario and every dataset this toolkit registered.

`cleanup() -> None`

### Method `WhatIfToolkit.describe_scenario`

Create and validate a what-if scenario on a dataset.
Returns scenario ID, column inventory, derived metrics status, and suggested actions.
Use this as the first step of a multi-step what-if analysis.
Required: df_name (dataset name or alias) and scenario_description.
output_format is 'text' (default) or 'structured' (JSON dictionary).

`describe_scenario(df_name: str, scenario_description: str, derived_metrics: Optional[List[DerivedMetric]] = None, *, definition: Optional[ScenarioDefinition] = None, output_format: str = 'text') -> Union[str, Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df_name` | `str` |  |  |
| `scenario_description` | `str` |  |  |
| `derived_metrics` | `Optional[List[DerivedMetric]]` | `None` |  |
| `definition` | `Optional[ScenarioDefinition]` | `None` |  |
| `output_format` | `str` | `'text'` |  |

Returns: `Union[str, Dict[str, Any]]`

### Method `WhatIfToolkit.add_actions`

Add possible actions to an existing scenario.
Validates the ENTIRE batch atomically against the DataFrame schema: any invalid
action rejects the batch and leaves the scenario untouched. Accepts legacy
actions (type/target/parameters) and canonical ones (operation=..., including
python_transform). A canonical action with an existing id replaces it.
Pass expected_revision to guard against concurrent edits.

`add_actions(scenario_id: str, actions: List[WhatIfAction], *, expected_revision: Optional[int] = None, output_format: str = 'text') -> Union[str, Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scenario_id` | `str` |  |  |
| `actions` | `List[WhatIfAction]` |  |  |
| `expected_revision` | `Optional[int]` | `None` |  |
| `output_format` | `str` | `'text'` |  |

Returns: `Union[str, Dict[str, Any]]`

### Method `WhatIfToolkit.set_constraints`

Define optimization objectives and constraints for a scenario.
Validates metric names (and ratio references) against columns and derived
metrics for the whole batch atomically; any unknown metric rejects it.
Items are appended and the previous solution is invalidated (new revision).

`set_constraints(scenario_id: str, objectives: Optional[List[WhatIfObjective]] = None, constraints: Optional[List[WhatIfConstraint]] = None, *, expected_revision: Optional[int] = None, output_format: str = 'text') -> Union[str, Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scenario_id` | `str` |  |  |
| `objectives` | `Optional[List[WhatIfObjective]]` | `None` |  |
| `constraints` | `Optional[List[WhatIfConstraint]]` | `None` |  |
| `expected_revision` | `Optional[int]` | `None` |  |
| `output_format` | `str` | `'text'` |  |

Returns: `Union[str, Dict[str, Any]]`

### Method `WhatIfToolkit.simulate`

Execute a configured scenario using the WhatIfDSL optimization engine.
Registers the result DataFrame in the scenario's ORIGIN catalog under
whatif_<scenario>_r<revision>_<run>_result, only when the run is still current
(STALE_REVISION otherwise) and its curated transformers are still authorized.

`simulate(scenario_id: str, algorithm: str = 'greedy', max_actions: int = 5, *, mode: str = 'auto', expected_revision: Optional[int] = None, output_format: str = 'text') -> Union[str, Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scenario_id` | `str` |  |  |
| `algorithm` | `str` | `'greedy'` |  |
| `max_actions` | `int` | `5` |  |
| `mode` | `str` | `'auto'` |  |
| `expected_revision` | `Optional[int]` | `None` |  |
| `output_format` | `str` | `'text'` |  |

Returns: `Union[str, Dict[str, Any]]`

### Method `WhatIfToolkit.analyze_scenario`

Analyze an authorized scenario revision without publishing another dataset.

``source='base'`` varies the input and then replays the declared action
sequence exactly once per point/sample; it also permits explicit curated
``parameter_bindings``. Actions without a sampled binding keep their
declared parameters, and sensitivity impacts are measured against the
unvaried scenario.
``source='result'`` analyzes the already solved frame and forbids
bindings, so hiring or another row-changing action cannot compound.
Known analyses are ``sensitivity``, ``monte_carlo`` and ``threshold``.

`analyze_scenario(scenario_id: str, analysis: str, parameters: Dict[str, Any], *, source: str = 'result', output_format: str = 'text') -> Union[str, Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scenario_id` | `str` |  |  |
| `analysis` | `str` |  |  |
| `parameters` | `Dict[str, Any]` |  |  |
| `source` | `str` | `'result'` |  |
| `output_format` | `str` | `'text'` |  |

Returns: `Union[str, Dict[str, Any]]`

### Method `WhatIfToolkit.quick_impact`

Fast-path for simple what-if queries. Resolves dataset, applies a single action,
and returns before/after comparison -- all in one call.
Use for questions like 'what if we remove X?' or 'what if we increase Y by Z%?'.
It creates a queryable scenario and returns its scenario ID and run ID.

For adjust_metric, scale_entity and scale_proportional, parameters.scale=1.1
means +10%; alternatively pass min_pct=max_pct=10. Do not mix both forms.
Proportional effects require a metric named <affected_column>_per_<target>.
parameters.derived_metrics accepts explicit aggregation: for rates use
ratio_of_sums with numerator and denominator, rather than the default sum.

`quick_impact(df_name: str, action_description: str, action_type: str, target: str, parameters: Optional[Dict[str, Any]] = None, *, output_format: str = 'text') -> Union[str, Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `df_name` | `str` |  |  |
| `action_description` | `str` |  |  |
| `action_type` | `str` |  |  |
| `target` | `str` |  |  |
| `parameters` | `Optional[Dict[str, Any]]` | `None` |  |
| `output_format` | `str` | `'text'` |  |

Returns: `Union[str, Dict[str, Any]]`

### Method `WhatIfToolkit.compare_scenarios`

Compare two or more simulated scenarios side by side.
All scenarios must be in the caller's scope, built on the same base dataset and
solved at their CURRENT revision (is_solved=True). Returns a comparison matrix
that marks every tied winner per metric, ranking each metric by the objective
declared for it (via set_constraints). A metric missing from a scenario shows
n/a, never zero. Metrics with no declared objective are shown but left
unranked, because "better" is not defined for them.

`compare_scenarios(scenario_ids: List[str], *, output_format: str = 'text') -> Union[str, Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scenario_ids` | `List[str]` |  |  |
| `output_format` | `str` | `'text'` |  |

Returns: `Union[str, Dict[str, Any]]`

### Method `WhatIfToolkit.get_scenario`

Return the authorized definition, revision history entry and run summaries.
Never returns raw rows or scenarios of another scope. Pass revision to read an
earlier revision of the definition (histories stay readable without re-running code).

`get_scenario(scenario_id: str, revision: Optional[int] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scenario_id` | `str` |  |  |
| `revision` | `Optional[int]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `WhatIfToolkit.clone_scenario`

Clone a scenario's definition and immutable base into a NEW scenario ID.
The clone shares the same base fingerprint, starts at revision 1 and has no
solved result. Curated transforms are re-authorized for the current scope.

`clone_scenario(scenario_id: str, description: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scenario_id` | `str` |  |  |
| `description` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `WhatIfToolkit.list_transformers`

Discover the curated Python transformations authorized for this scope.
Returns name, version, digest, description, parameter schema, input aliases,
required/written columns, output types, row-change flag and optimizable
parameters. Never returns code, paths, models or callables; unauthorized names
are not listed and a scope without grants sees an empty list.

`list_transformers() -> List[Dict[str, Any]]`

Returns: `List[Dict[str, Any]]`

## Class `WhatIfToolkitError`

Coded toolkit failure: stable ``code``, offending ``field`` and explanation.

Text-mode tools raise it (it is a ``ValueError``); ``structured`` tools
return :meth:`as_dict` instead. Messages never carry data rows, code or
host paths.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  |  |
| `message` | `str` |  |  |
| `field` | `Optional[str]` | `None` |  |
| `stage` | `str` | `'validate'` |  |

### Method `WhatIfToolkitError.as_dict`

Return the structured error envelope.

`as_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Function `inject_whatif_system_prompt`

Put the toolkit's usage instructions into an agent's system prompt.

Without these instructions the model sees terse docstrings and no guidance
on how they chain, so it tends to fall back to whatever general-purpose
tool it already trusts.

Agents assemble their prompt in more than one way, and the mechanisms are
not interchangeable: bots driven by a ``PromptBuilder`` build from layers
and ignore ``system_prompt_template`` entirely, so appending to the latter
reaches nothing. Each mechanism is therefore tried in order of specificity
and the one that applied is reported back, so a caller can tell injection
apart from silent failure.

`inject_whatif_system_prompt(agent: Any, prompt: str = WHATIF_TOOLKIT_SYSTEM_PROMPT) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `Any` |  | The agent to inject into. |
| `prompt` | `str` | `WHATIF_TOOLKIT_SYSTEM_PROMPT` | The instructions to add. |

Returns: `Optional[str]` — The name of the mechanism used, or ``None`` if the agent exposes no way to extend its system prompt.

## Function `integrate_whatif_toolkit`

Integrate WhatIfToolkit into an agent (idempotent).

The agent's CURRENT dataset manager (``_dataset_manager``) and pandas tool
(``_get_python_pandas_tool()``) are resolved on every call through
providers, never captured at construction. Registers all tools and adds
the system prompt; integrating the same agent twice returns the same
toolkit and registers nothing again.

`integrate_whatif_toolkit(agent: Any, dataset_manager: Optional[Any] = None, pandas_tool: Optional[Any] = None, *, transform_catalog_factory: Optional[Callable[[], Mapping[str, CuratedTransformRegistration]]] = None, allowed_transformers_provider: Optional[Callable[[], FrozenSet[str]]] = None) -> WhatIfToolkit`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `Any` |  | The agent to integrate with. |
| `dataset_manager` | `Optional[Any]` | `None` | Optional fixed DatasetManager instance. |
| `pandas_tool` | `Optional[Any]` | `None` | Optional fixed PythonPandasTool instance. |
| `transform_catalog_factory` | `Optional[Callable[[], Mapping[str, CuratedTransformRegistration]]]` | `None` | Trusted host factory for curated transforms. |
| `allowed_transformers_provider` | `Optional[Callable[[], FrozenSet[str]]]` | `None` | Trusted per-call allowlist provider. |

Returns: `WhatIfToolkit` — The configured WhatIfToolkit instance.
