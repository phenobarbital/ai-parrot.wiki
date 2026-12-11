# parrot_tools.calculator.operations.statistics

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/calculator/operations/statistics.py)

Statistical operations.

## Function `calculate_correlation`

Calculate Pearson correlation coefficient.
Expects values to be alternating [x1, y1, x2, y2, ...]

`calculate_correlation(values: List[float], **kwargs) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `values` | `List[float]` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `float`

## Function `calculate_mean`

Calculate the arithmetic mean of a list of values.

`calculate_mean(values: List[float], **kwargs) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `values` | `List[float]` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `float`

## Function `calculate_median`

Calculate median value.

`calculate_median(values: List[float], **kwargs) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `values` | `List[float]` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `float`

## Function `calculate_std`

Calculate standard deviation.

`calculate_std(values: List[float], sample: bool = True, **kwargs) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `values` | `List[float]` |  | List of numerical values |
| `sample` | `bool` | `True` | If True, use sample std (n-1), else population std (n) |
| `**kwargs` |  | `{}` |  |

Returns: `float`

## Alias `operation`

Re-exported from [`parrot_tools.calculator.operations.operation`](API-Reference-parrot_tools.calculator.operations).
