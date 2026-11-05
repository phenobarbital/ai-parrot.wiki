# navrules.operators

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/navrules/src/navrules/operators.py)

Single operator registry for condition evaluation.

Unifies the operator maps that were duplicated across nav-rewards
(``rules/achievement.py`` and ``rewards/workflow.py``) and extends them with
the operators the declarative condition DSL supports.

Comparison semantics (mirrored exactly by the Rust backend — keep in sync):

* A *missing* value (``MISSING`` sentinel or ``None``) only matches
  ``is_null``; every other operator returns ``False``, including ``ne``.
* ``int`` and ``float`` coerce to each other for every operator; ``bool``
  never coerces to a number (``True != 1`` here, unlike plain Python).
* Ordering operators (``gt``/``gte``/``lt``/``lte``/``between``) work on
  number pairs or ``str`` pairs; any other combination is a no-match.

## Attribute `MISSING`

## Class `Missing`

Sentinel for absent context values.

## Attribute `OperatorFunc`

## Class `OperatorRegistry`

Named comparison operators usable inside condition specs.

Registering a custom operator marks any RuleSet using it as
non-compilable to the Rust backend (it transparently falls back to the
pure-Python matcher).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `BUILTIN` | `dict[str, OperatorFunc]` |  |
| `has_custom` | `bool` |  |

### Method `OperatorRegistry.register`

Register a custom operator (disables Rust compilation).

`register(name: str, fn: OperatorFunc) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `fn` | `OperatorFunc` |  |  |

### Method `OperatorRegistry.is_builtin`

`is_builtin(name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `bool`

### Method `OperatorRegistry.compare`

Apply operator ``op`` to (value, operand).

Missing/None values only match ``is_null``; anything else is False.

`compare(op: str, value: Any, operand: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `op` | `str` |  |  |
| `value` | `Any` |  |  |
| `operand` | `Any` |  |  |

Returns: `bool`

## Attribute `default_operators`
