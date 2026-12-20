# parrot_tools.regression_analysis

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/regression_analysis.py)

Linear, polynomial and log regression with explicit prediction inputs.

## Alias `AnalysisDataTool`

Re-exported from [`parrot_tools._analysis_data.AnalysisDataTool`](API-Reference-parrot_tools._analysis_data).

## Class `RegressionAnalysisTool`

Fit observational associations, with explicit controls and categorical reference levels.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `args_schema` | `type[BaseModel]` |  |

## Class `RegressionInput`

Input schema for RegressionAnalysisTool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `df_name` | `str` |  | Name or alias of the dataset |
| `target` | `str` |  | Dependent numeric variable (Y) to predict |
| `predictors` | `list[str]` |  | Predictors, including relevant confounders such as store size and prior-period sales |
| `model_type` | `Literal['linear', 'polynomial', 'log']` | `'linear'` | Linear, degree-2 numeric terms, or log of positive numeric predictors |
| `categorical_predictors` | `list[str]` |  | Additional columns to treat as categorical (e.g. numeric codes); text/categories are automatic |
| `predict_at` | `dict[str, float \| str \| bool] \| None` | `None` | Prediction values for EVERY predictor; use original categorical labels |
| `include_diagnostics` | `bool` | `True` | Include coefficient tests and confidence intervals |

## Alias `ToolResult`

Re-exported from `parrot_tools.abstract.ToolResult`.
