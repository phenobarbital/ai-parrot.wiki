# parrot.outputs.a2ui.catalog.basic.functions

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/basic/functions.py)

A2UI v1.0 Basic Catalog — renderer-side ``FunctionEvaluator`` (TASK-2537).

Implements the 14 official Basic Catalog functions
(``required``/``regex``/``length``/``numeric``/``email`` -> ``ValidationResult``;
``formatString``/``formatNumber``/``formatCurrency``/``formatDate``/``pluralize``
-> ``str``; ``and``/``or``/``not`` -> ``bool``; ``openUrl`` -> no-op agent-side,
marked ``requiresUserActivation``), plus a hand-rolled ``${...}`` tokenizer for
``format_string`` (JSON-Pointer paths, named-arg function calls, ``\${`` escape)
and the ``@index`` template-scope system function.

Deliberately contains NO ``eval``/``exec`` (``test_no_exec.py``) — every
expression is parsed with manual, balanced-delimiter scanning (no recursive
regex either).

One-way import rule (G8): this module MUST NEVER import from
``parrot.bots``, ``parrot.clients``, agents, or DatasetManager.

## Class `FunctionEvaluator`

Pure, deterministic evaluator for the Basic Catalog's 14 functions.

Stateless — safe to share a single instance. All methods are pure
functions of their arguments (no I/O, no ``eval``/``exec``).

### Method `FunctionEvaluator.evaluate`

Evaluate a :class:`FunctionCall` (renderer-side functions + ``@index``).

`evaluate(call: FunctionCall, *, data_model: dict[str, Any], scope_path: str = '', index: int | None = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `call` | `FunctionCall` |  | The function call to evaluate. ``call.args`` values may be literals, ``{"path": ...}`` (:class:`DataBinding`-shaped), or ``{"call": ...}`` (nested :class:`FunctionCall`-shaped) — all are resolved before dispatch. |
| `data_model` | `dict[str, Any]` |  | The surface data model. |
| `scope_path` | `str` | `''` | The JSON Pointer of the current template item (for resolving relative paths and ``@index``'s scope). |
| `index` | `int \| None` | `None` | The current 0-based template index, if evaluating inside a ``ChildTemplate`` expansion. ``None`` outside template scope. |

Returns: `Any` — class:`ValidationResult` (validators), ``str`` (format functions), ``bool`` (boolean functions), an ``int`` (``@index``), or ``None`` (``openUrl``).

Raises:

- `CatalogValidationError` — (code ``INVALID_FUNCTION_CALL``) for an
unknown function, or ``@index`` used outside template scope.

### Method `FunctionEvaluator.format_string`

Interpolate ``${...}`` expressions in ``template`` (spec §2 ``formatString``).

Supports JSON Pointer paths (``${/absolute/path}``, ``${relative/path}``,
resolved against ``scope_path``), named-arg function calls
(``${formatDate(value:${/d}, format:'MM-dd')}``), ``@index``, and the
``\${`` escape for a literal ``${``.

`format_string(template: str, *, data_model: dict[str, Any], scope_path: str = '', index: int | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `template` | `str` |  | The template string. |
| `data_model` | `dict[str, Any]` |  | The surface data model. |
| `scope_path` | `str` | `''` | The JSON Pointer of the current template item. |
| `index` | `int \| None` | `None` | The current 0-based template index, if any. |

Returns: `str` — The interpolated string.

### Method `FunctionEvaluator.check`

Evaluate a :class:`CheckRule` condition to a :class:`ValidationResult`.

`check(rule: CheckRule, *, data_model: dict[str, Any], scope_path: str = '', index: int | None = None) -> ValidationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rule` | `CheckRule` |  | The check rule (``condition`` is a ``FunctionCall`` or a ``DataBinding`` pointing at an already-computed result). |
| `data_model` | `dict[str, Any]` |  | The surface data model. |
| `scope_path` | `str` | `''` | The JSON Pointer of the current template item. |
| `index` | `int \| None` | `None` | The current 0-based template index, if any. |

Returns: `ValidationResult` — class:`ValidationResult`. If invalid and the result carries no ``message`` but ``rule.message`` is set, that fallback is used.
