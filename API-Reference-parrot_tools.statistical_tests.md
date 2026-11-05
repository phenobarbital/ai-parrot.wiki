# parrot_tools.statistical_tests

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/statistical_tests.py)

StatisticalTestsTool — t-test, ANOVA, chi-square, normality.

Validates whether differences between groups or scenarios are
statistically significant.

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Class `StatisticalTestInput`

Input schema for StatisticalTestsTool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `df_name` | `str` |  | Name or alias of the dataset |
| `test_type` | `str` |  | Test type: 'ttest', 'anova', 'chi_square', 'mann_whitney', 'kruskal_wallis', 'normality' |
| `target_column` | `str` |  | Column to test |
| `group_column` | `Optional[str]` | `None` | Categorical column defining groups (required for ttest, anova, etc.) |
| `groups` | `Optional[List[str]]` | `None` | Specific group values to compare (default: all groups) |
| `alpha` | `float` | `0.05` | Significance level |
| `alternative` | `str` | `'two-sided'` | Alternative hypothesis: 'two-sided', 'less', 'greater' |

## Class `StatisticalTestsTool`

Run statistical hypothesis tests on dataset groups.

Supports t-test, ANOVA, chi-square, Mann-Whitney, Kruskal-Wallis,
and normality tests. Returns test statistic, p-value, effect size,
and plain-language interpretation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `args_schema` | `Type[BaseModel]` |  |

## Attribute `TEST_DISPATCH`

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).
