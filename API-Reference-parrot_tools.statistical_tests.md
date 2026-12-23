# parrot_tools.statistical_tests

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/statistical_tests.py)

StatisticalTestsTool — t-test, ANOVA, chi-square, normality.

Validates whether differences between groups or scenarios are
statistically significant.

## Alias `AnalysisDataTool`

Re-exported from [`parrot_tools._analysis_data.AnalysisDataTool`](API-Reference-parrot_tools._analysis_data).

## Class `StatisticalTestInput`

Input schema for StatisticalTestsTool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `df_name` | `str` |  | Name or alias of the dataset |
| `test_type` | `str` |  | Test type: 'ttest', 'anova', 'chi_square', 'mann_whitney', 'kruskal_wallis', 'normality' |
| `target_column` | `str` |  | Column to test |
| `group_column` | `Optional[str]` | `None` | Categorical column defining groups (required for ttest, anova, etc.) |
| `groups` | `Optional[List[str \| float \| bool]]` | `None` | Specific group values to compare (default: all groups) |
| `alpha` | `float` | `0.05` | Family-wise significance level |
| `number_of_tests` | `int` | `1` | Total hypotheses in the analysis family (e.g. 18 questions), including other calls; Bonferroni correction is applied when greater than 1. Independent calls are not tracked. |
| `alternative` | `Literal['two-sided', 'less', 'greater']` | `'two-sided'` | Alternative hypothesis: 'two-sided', 'less', 'greater' |

## Class `StatisticalTestsTool`

Run statistical hypothesis tests on dataset groups.

Supports t-test, ANOVA, chi-square, Mann-Whitney, Kruskal-Wallis,
and normality tests. Returns test statistic, p-value, effect size,
and plain-language interpretation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `args_schema` | `Type[BaseModel]` |  |

## Attribute `TEST_DISPATCH`

## Alias `ToolResult`

Re-exported from `parrot_tools.abstract.ToolResult`.
