# parrot_tools.shell_tool.engine

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/shell_tool/engine.py)

## Alias `ActionResult`

Re-exported from [`parrot_tools.shell_tool.models.ActionResult`](API-Reference-parrot_tools.shell_tool.models).

## Alias `BaseAction`

Re-exported from [`parrot_tools.shell_tool.models.BaseAction`](API-Reference-parrot_tools.shell_tool.models).

## Class `EvalAction`

Evaluate an expression using regex, jsonpath, or jq.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `eval_type` | `str` |  |  |
| `expr` | `str` |  |  |
| `group` | `Optional[Union[int, str]]` |  |  |
| `src_text_or_obj` | `Any` |  |  |
| `as_json` | `bool` |  |  |
| `work_dir` | `Optional[str]` | `None` |  |
| `ignore_errors` | `Optional[bool]` | `None` |  |

## Class `EvaluationEngine`

### Method `EvaluationEngine.eval_regex`

`eval_regex(text: str, expr: str, group: Optional[Union[int, str]] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `expr` | `str` |  |  |
| `group` | `Optional[Union[int, str]]` | `None` |  |

Returns: `str`

### Method `EvaluationEngine.eval_jsonpath`

`eval_jsonpath(src: Union[str, Any], expr: str, as_json: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `src` | `Union[str, Any]` |  |  |
| `expr` | `str` |  |  |
| `as_json` | `bool` | `False` |  |

Returns: `str`

### Method `EvaluationEngine.eval_jq`

`eval_jq(src: Union[str, Any], expr: str, as_json: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `src` | `Union[str, Any]` |  |  |
| `expr` | `str` |  |  |
| `as_json` | `bool` | `False` |  |

Returns: `str`
