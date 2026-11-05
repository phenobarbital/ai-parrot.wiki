# parrot_tools.sensitivity_analysis

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/sensitivity_analysis.py)

SensitivityAnalysisTool — One-at-a-time sensitivity analysis.

Determines which input variables have the greatest impact on a target metric.
Generates tornado-style rankings and elasticity coefficients.

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Alias `DerivedMetric`

Re-exported from [`parrot_tools.whatif.DerivedMetric`](ref:parrot_tools.whatif).

## Alias `MetricsCalculator`

Re-exported from [`parrot_tools.whatif.MetricsCalculator`](ref:parrot_tools.whatif).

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

## Class `SensitivityAnalysisTool`

Analyze which variables have the greatest impact on a target metric.

Performs one-at-a-time sensitivity analysis: varies each input variable
by +/-N% while holding others constant, measures impact on the target
metric, and ranks variables by absolute impact.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `args_schema` | `Type[BaseModel]` |  |

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).
