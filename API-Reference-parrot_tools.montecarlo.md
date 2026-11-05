# parrot_tools.montecarlo

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/montecarlo.py)

MonteCarloSimulationTool — Stochastic simulation with distributions.

Runs N simulations to provide probability distributions of outcomes
instead of single-point estimates.

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Alias `DerivedMetric`

Re-exported from [`parrot_tools.whatif.DerivedMetric`](ref:parrot_tools.whatif).

## Attribute `MAX_SIMULATIONS`

## Attribute `MIN_SIMULATIONS`

## Alias `MetricsCalculator`

Re-exported from [`parrot_tools.whatif.MetricsCalculator`](ref:parrot_tools.whatif).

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

## Class `MonteCarloSimulationTool`

Run Monte Carlo simulations to provide probability distributions of outcomes.

Answers questions like 'what is the range of possible EBITDA values if
kiosks vary between 800-1200?' with confidence intervals.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `args_schema` | `Type[BaseModel]` |  |

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).

## Class `VariableDistribution`

Distribution specification for a variable.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `column` | `str` |  | Column name to vary |
| `distribution` | `str` | `'normal'` | Distribution: 'normal', 'uniform', 'triangular', 'lognormal' |
| `params` | `Dict[str, float]` |  | Distribution params: normal={mean_pct, std_pct}, uniform={min_pct, max_pct}, triangular={min_pct, mode_pct, max_pct}, lognormal={mean_pct, std_pct} |
