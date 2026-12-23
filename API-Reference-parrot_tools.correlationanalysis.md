# parrot_tools.correlationanalysis

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/correlationanalysis.py)

Correlation Analysis Tool - Analyze correlations between a key column and other columns.

FEAT-423: matplotlib/seaborn replaced with altair. Heatmap and bar chart
outputs are Vega-Lite JSON specs the frontend renders natively, instead of
base64-encoded PNG images.

## Alias `AnalysisDataTool`

Re-exported from [`parrot_tools._analysis_data.AnalysisDataTool`](API-Reference-parrot_tools._analysis_data).

## Class `CorrelationAnalysisArgs`

Arguments schema for Correlation Analysis.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dataframe` | `Any` |  | Name or alias (df1, df2, ...) of a loaded dataset; Python callers may also pass a DataFrame |
| `key_column` | `str` |  | Column name to use as the key for correlation comparison |
| `comparison_columns` | `Optional[List[str]]` | `None` | List of column names to compare with key column. If None, uses all numeric columns except key column |
| `correlation_method` | `CorrelationMethod` | `CorrelationMethod.PEARSON` | Correlation method to use: pearson, spearman, or kendall |
| `output_format` | `OutputFormat` | `OutputFormat.ALL` | Output format: json, dataframe, heatmap, or all |
| `min_correlation_threshold` | `float` | `0.0` | Minimum absolute correlation value to include in results |
| `sort_by_correlation` | `bool` | `True` | Sort results by absolute correlation value (descending) |
| `exclude_self_correlation` | `bool` | `True` | Exclude the key column from correlation with itself |
| `filename` | `Optional[str]` | `None` | Optional filename to save the heatmap Vega-Lite spec as JSON (without extension) |
| `heatmap_style` | `str` | `'coolwarm'` | Vega-Lite color scheme for the heatmap: coolwarm (mapped to 'redblue'), viridis, plasma, turbo, etc. — see https://vega.github.io/vega/docs/schemes/ |
| `figure_size` | `tuple` | `(10` | Figure size for heatmap (width, height) |

## Class `CorrelationAnalysisTool`

Analyze correlations between a key column and other columns in a named dataset or DataFrame.

Returns pairwise sample counts and reasons for undefined coefficients. Names and aliases
resolve against the current request's catalog.

This tool helps identify relationships between a target variable and potential
predictor variables, useful for business analytics, feature selection, and
exploratory data analysis.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `return_direct` | `bool` |  |

## Class `CorrelationMethod`

Available correlation methods.

## Class `OutputFormat`

Available output formats.
