# parrot_tools.breakeven

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/breakeven.py)

BreakEvenAnalysisTool — threshold and root-finding analysis.

Finds the variable value where a target metric reaches a specified threshold.
Uses scipy.optimize.brentq for root finding.

## Alias `AnalysisDataTool`

Re-exported from [`parrot_tools._analysis_data.AnalysisDataTool`](API-Reference-parrot_tools._analysis_data).

## Class `BreakEvenAnalysisTool`

Find threshold values for target metrics.

Answers 'how many kiosks do we need to cover the cost of 4 new warehouses?'
using root-finding algorithms.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `args_schema` | `Type[BaseModel]` |  |

## Class `BreakEvenInput`

Input schema for BreakEvenAnalysisTool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `df_name` | `str` |  | Name or alias of the dataset |
| `target_metric` | `str` |  | Metric that must reach the threshold (e.g., 'ebitda') |
| `target_value` | `float` | `0.0` | Target value for break-even (default: 0 for true break-even) |
| `variable` | `str` |  | Variable to solve for (e.g., 'kiosks') |
| `variable_range` | `Optional[List[float]]` | `None` | Search range [min, max]. If None, uses 0 to 10x current value |
| `fixed_changes` | `Dict[str, float]` |  | Fixed changes to apply before solving (e.g., {'warehouses': 4}) |
| `derived_metrics` | `List[DerivedMetric]` |  |  |
| `domain` | `Literal['real', 'integer']` | `'real'` | Continuous root finding or exact bounded integer enumeration |
| `step` | `float` | `1.0` | Positive step for integer enumeration |

## Alias `DerivedMetric`

Re-exported from [`parrot_tools.whatif.DerivedMetric`](API-Reference-parrot_tools.whatif).

## Alias `MetricsCalculator`

Re-exported from [`parrot_tools.whatif.MetricsCalculator`](API-Reference-parrot_tools.whatif).

## Alias `ToolResult`

Re-exported from `parrot_tools.abstract.ToolResult`.
