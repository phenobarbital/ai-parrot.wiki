# parrot_tools.calculator.operations

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/calculator/operations/__init__.py)

Calculator operations module.

Each operation should be a function that:
1. Has clear type hints
2. Includes a docstring
3. Is decorated with @operation (optional, for metadata)

## Function `operation`

Decorator to mark a function as a calculator operation.

`operation(name: str = None, description: str = None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `None` | Operation name (defaults to function name) |
| `description` | `str` | `None` | Operation description (defaults to docstring) |
