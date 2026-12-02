# parrot_tools.calculator.tool

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/calculator/tool.py)

## Class `CalculatorArgs`

Arguments for calculator operations.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `operation` | `str` |  | Operation to perform (e.g., 'mean', 'std', 'correlation', 'derivative') |
| `values` | `Optional[List[float]]` | `None` | List of numerical values for statistical operations |
| `x` | `Optional[float]` | `None` | First operand or x value |
| `y` | `Optional[float]` | `None` | Second operand or y value |
| `expression` | `Optional[str]` | `None` | Mathematical expression for evaluation |
| `params` | `Optional[Dict[str, Any]]` |  | Additional parameters for specific operations |

## Class `CalculatorTool`

Advanced calculator tool with dynamically loaded operations.

Supports mathematical, statistical, and scientific computations
by loading operation functions from the operations/ folder.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `operations` | `Dict[str, Callable]` |  |

### Method `CalculatorTool.list_operations`

List all available operations.

`list_operations() -> List[str]`

Returns: `List[str]`
