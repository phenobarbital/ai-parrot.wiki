# navrules.conditions

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/navrules/src/navrules/conditions.py)

Declarative condition DSL: parsing and pure-Python matching.

Spec format (JSON-friendly, the same shape rewards stores in its DB):

    {
        "env.is_weekend": true,                      # scalar => eq
        "ctx.worked_hours": {"gt": 8},               # {operator: operand}
        "ctx.job_code": {"in": ["TECH1", "TECH2"]},  # list operand
        "quarter": "Q4"                              # bare key: ctx, then env
    }

Field resolution: ``ctx.``-prefixed keys look only at the context flat view;
``env.`` only at the environment; bare keys resolve ctx first, then env.
Missing values match only ``is_null`` (see navrules.operators).

This module is the reference implementation; the Rust backend must be
bit-for-bit equivalent (enforced by the parity test suite).

## Class `Condition`

A single (field, operator, operand) check.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `field` | `str` |  |  |
| `op` | `str` |  |  |
| `operand` | `Any` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `field` | `str` |  |  |
| `op` | `str` |  |  |
| `operand` | `Any` |  |  |

### Method `Condition.to_spec`

JSON-serializable form (consumed by the Rust compiler).

`to_spec() -> dict[str, Any]`

Returns: `dict[str, Any]`

## Class `ConditionError`

Raised when a condition spec cannot be parsed.

## Class `ConditionSet`

A compiled, immutable AND-set of conditions.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conditions` | `tuple[Condition, ...]` |  | The parsed conditions (all must match). |
| `operators` | `Optional[OperatorRegistry]` | `None` | Registry used for comparisons. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `is_rust_compilable` | `bool` | True when every operator is a builtin (Rust knows them all). |

### Method `ConditionSet.from_dict`

Parse a condition spec dict into a ConditionSet.

`from_dict(spec: Optional[dict[str, Any]], operators: Optional[OperatorRegistry] = None) -> 'ConditionSet'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `Optional[dict[str, Any]]` |  |  |
| `operators` | `Optional[OperatorRegistry]` | `None` |  |

Returns: `'ConditionSet'`

Raises:

- `ConditionError` — On unknown operators or malformed entries.

### Method `ConditionSet.match`

Evaluate all conditions (AND) against a value resolver.

`match(resolver: Resolver) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resolver` | `Resolver` |  |  |

Returns: `bool`

### Method `ConditionSet.match_flat`

Evaluate against a pre-flattened context dict.

`match_flat(flat: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flat` | `dict[str, Any]` |  |  |

Returns: `bool`

### Method `ConditionSet.to_spec`

JSON-serializable list form (fed to the Rust compiler).

`to_spec() -> list[dict[str, Any]]`

Returns: `list[dict[str, Any]]`

## Alias `MISSING`

Re-exported from [`navrules.operators.MISSING`](API-Reference-navrules.operators).

## Alias `OperatorRegistry`

Re-exported from [`navrules.operators.OperatorRegistry`](API-Reference-navrules.operators).

## Attribute `Resolver`

## Alias `default_operators`

Re-exported from [`navrules.operators.default_operators`](API-Reference-navrules.operators).

## Function `make_resolver`

Build a field resolver over (ctx, env) without pre-flattening.

Used by the pure-Python path when evaluating a single context, where
building the full flat dict would cost more than direct lookups.
Resolution mirrors ``EvalContext.flatten``: ``ctx.``/``env.`` prefixes are
explicit; bare keys try ctx (store, then user, then session), then env.

`make_resolver(ctx: Any, env: Any) -> Resolver`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `env` | `Any` |  |  |

Returns: `Resolver`
