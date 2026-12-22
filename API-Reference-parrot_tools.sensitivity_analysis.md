# parrot_tools.sensitivity_analysis

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/sensitivity_analysis.py)

SensitivityAnalysisTool — One-at-a-time sensitivity analysis.

Determines which input variables have the greatest impact on a target metric.
Generates tornado-style rankings and elasticity coefficients.

## Alias `AnalysisDataTool`

Re-exported from [`parrot_tools._analysis_data.AnalysisDataTool`](API-Reference-parrot_tools._analysis_data).

## Alias `DerivedMetric`

Re-exported from [`parrot_tools.whatif.DerivedMetric`](API-Reference-parrot_tools.whatif).

## Alias `MetricsCalculator`

Re-exported from [`parrot_tools.whatif.MetricsCalculator`](API-Reference-parrot_tools.whatif).

## Class `SensitivityAnalysisInput`

Input schema for SensitivityAnalysisTool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `df_name` | `str` |  | Name or alias of the dataset |
| `target_metric` | `str` |  | Target column or derived metric to analyze |
| `input_variables` | `Optional[List[str]]` | `None` | Columns to vary. If None, uses all numeric columns except target |
| `variation_range` | `float` | `20.0` | Percentage variation to test (e.g., 20 means +/-20%) |
| `derived_metrics` | `List[DerivedMetric]` |  | Formulas for computed metrics |
| `method` | `str` | `'one_at_a_time'` | Method: 'one_at_a_time' (tornado) or 'all_at_once' (spider) |
| `variations` | `Optional[Dict[str, List[float]]]` | `None` | Explicit per-variable variations; percentages by default |
| `variation_mode` | `Literal['percent', 'absolute']` | `'percent'` | Interpret explicit variations as percentages or absolute total deltas |

## Class `SensitivityAnalysisTool`

Analyze which variables have the greatest impact on a target metric.

Performs one-at-a-time sensitivity analysis: varies each input variable
by +/-N% while holding others constant, measures impact on the target
metric, and ranks variables by absolute impact.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `args_schema` | `Type[BaseModel]` |  |

## Alias `ToolResult`

Re-exported from `parrot_tools.abstract.ToolResult`.
