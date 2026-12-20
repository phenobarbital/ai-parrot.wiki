# parrot_tools.montecarlo

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/montecarlo.py)

MonteCarloSimulationTool — Stochastic simulation with distributions.

Runs N simulations to provide probability distributions of outcomes
instead of single-point estimates.

## Alias `AnalysisDataTool`

Re-exported from [`parrot_tools._analysis_data.AnalysisDataTool`](API-Reference-parrot_tools._analysis_data).

## Alias `DerivedMetric`

Re-exported from [`parrot_tools.whatif.DerivedMetric`](API-Reference-parrot_tools.whatif).

## Attribute `MAX_SIMULATIONS`

## Attribute `MIN_SIMULATIONS`

## Alias `MetricsCalculator`

Re-exported from [`parrot_tools.whatif.MetricsCalculator`](API-Reference-parrot_tools.whatif).

## Class `MonteCarloInput`

Input schema for MonteCarloSimulationTool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `df_name` | `str` |  | Name or alias of the dataset |
| `target_metrics` | `List[str]` |  | Metrics to measure (columns or derived) |
| `variables` | `List[VariableDistribution]` |  | Variables to randomize |
| `n_simulations` | `int` | `10000` | Number of simulations (1000-100000) |
| `derived_metrics` | `List[DerivedMetric]` |  |  |
| `confidence_levels` | `List[float]` | `[0.05` | Percentiles to report |
| `seed` | `Optional[int]` | `None` | Reproducible random seed |
| `constraint_limits` | `Dict[str, float]` |  | Optional maximum value per target metric for empirical violation probabilities |

## Class `MonteCarloSimulationTool`

Run Monte Carlo simulations to provide probability distributions of outcomes.

Answers questions like 'what is the range of possible EBITDA values if
kiosks vary between 800-1200?' with confidence intervals.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `args_schema` | `Type[BaseModel]` |  |

## Alias `ToolResult`

Re-exported from `parrot_tools.abstract.ToolResult`.

## Class `VariableDistribution`

Distribution specification for a variable.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `column` | `Optional[str]` | `None` | Column name to vary |
| `variable_id` | `Optional[str]` | `None` | Scenario binding variable; mutually exclusive with a dataframe column |
| `distribution` | `str` | `'normal'` | Distribution: 'normal', 'uniform', 'triangular', 'lognormal' |
| `params` | `Dict[str, float]` |  | Distribution params: normal={mean_pct, std_pct}, uniform={min_pct, max_pct}, triangular={min_pct, mode_pct, max_pct}, lognormal={mean_pct, std_pct} |
| `sampling_mode` | `Literal['multiplier', 'value']` | `'multiplier'` | Sample a percentage multiplier (legacy) or an absolute value |
| `lower_bound` | `Optional[float]` | `None` | Optional inclusive domain lower bound |
| `upper_bound` | `Optional[float]` | `None` | Optional inclusive domain upper bound |
