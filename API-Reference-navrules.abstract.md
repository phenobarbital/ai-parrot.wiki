# navrules.abstract

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/navrules/src/navrules/abstract.py)

Rule base classes: the two-phase fits/evaluate contract.

``fits()`` is the cheap synchronous pre-filter; ``evaluate()`` is the real
(possibly I/O-bound) async evaluation. This is the exact contract nav-rewards
production rules already implement, extended with ``priority`` (FIRST_MATCH
ordering) and ``result`` (typed payload a matching rule yields, e.g. a
payrate).

## Class `AbstractRule`

Base class for all rules.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conditions` | `Optional[dict]` | `None` |  |
| `name` | `Optional[str]` | `None` |  |
| `priority` | `int` | `0` |  |
| `result` | `Any` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `is_declarative` | `bool` |  |
| `name` |  | Rule name (class name unless overridden). |
| `id` |  | Unique instance id. |
| `priority` |  | FIRST_MATCH ordering key — higher evaluates first. |
| `result` |  | Payload returned when this rule matches (e.g. a payrate dict). |
| `conditions` | `dict` | Declarative condition spec attached to the rule. |
| `attributes` |  | Every extra kwarg, also set as instance attributes. |

### Method `AbstractRule.fits`

Cheap synchronous pre-filter.

`fits(ctx: EvalContext, env: Environment) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `EvalContext` |  | Evaluation context (subject/session information). |
| `env` | `Environment` |  | Ambient/temporal environment. |

Returns: `bool` — True when this rule is applicable to the given context.

### Method `AbstractRule.evaluate`

Full (possibly I/O-bound) evaluation.

`evaluate(ctx: EvalContext, env: Environment) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `EvalContext` |  | Evaluation context (subject/session information). |
| `env` | `Environment` |  | Ambient/temporal environment. |

Returns: `bool` — True when the rule matches. Implementations may also return a ``RuleResult`` for richer payloads; plain ``True`` is normalized by the RuleSet to ``RuleResult(matched=True, value=self.result)``.

## Class `ComputedRule`

Pull-style rule: it finds its own candidate subjects.

Instead of answering "does this subject match?", a ComputedRule queries a
data source for the set of matching subjects (e.g. everyone whose
birthday is today). Port of the rewards pattern with the domain-specific
pieces injected:

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conditions` | `Optional[dict]` | `None` |  |
| `user_resolver` | `Optional[Callable]` | `None` | ``async (conn, **{key: id}) -> subject`` — turns a candidate row into a full subject object. |
| `context_factory` | `Optional[Callable[..., EvalContext]]` | `None` | ``(subject) -> EvalContext`` — builds the evaluation context for a resolved subject (defaults to ``EvalContext.from_user``). |
| `candidate_keys` | `tuple[str, ...]` | `('user_id', 'associate_id')` | Column names probed (in order) to identify a candidate row. |
| `**kwargs` | `Any` | `{}` |  |

### Method `ComputedRule.fits`

`fits(ctx: EvalContext, env: Environment) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `EvalContext` |  |  |
| `env` | `Environment` |  |  |

Returns: `bool`

### Method `ComputedRule.evaluate`

`evaluate(ctx: EvalContext, env: Environment) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `EvalContext` |  |  |
| `env` | `Environment` |  |  |

Returns: `bool`

### Method `ComputedRule.fits_computed`

Ambient pre-filter for the whole computed evaluation.

`fits_computed(env: Environment) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env` | `Environment` |  |  |

Returns: `bool`

### Method `ComputedRule.get_dataframe`

Convert an iterable of records to a pandas DataFrame.

Requires the ``navrules[pandas]`` extra; returns None on failure.

`get_dataframe(data: Iterable) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Iterable` |  |  |

Returns: `Any`

### Method `ComputedRule.evaluate_dataset`

Evaluate the rule against a dataset; return matching contexts.

`evaluate_dataset(env: Environment, dataset: Any = None) -> list[EvalContext]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env` | `Environment` |  |  |
| `dataset` | `Any` | `None` |  |

Returns: `list[EvalContext]`

## Class `ConditionRule`

Fully declarative rule: a condition spec evaluated CPU-bound.

This is the only rule family compilable to the Rust backend, and the one
payrate/first-match consumers should use::

    ConditionRule(
        name="ot_weekend", priority=100,
        conditions={"env.is_weekend": True, "ctx.worked_hours": {"gt": 8}},
        result={"payrate": 33.75, "code": "OT-WKND"},
    )

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conditions` | `Optional[dict]` | `None` |  |
| `operators` | `Optional[OperatorRegistry]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `ConditionRule.match`

Synchronous full evaluation (fits and evaluate are the same).

`match(ctx: EvalContext, env: Environment) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `EvalContext` |  |  |
| `env` | `Environment` |  |  |

Returns: `bool`

### Method `ConditionRule.match_flat`

Evaluate against a pre-flattened context (batch/Rust parity path).

`match_flat(flat: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flat` | `dict[str, Any]` |  |  |

Returns: `bool`

### Method `ConditionRule.fits`

`fits(ctx: EvalContext, env: Environment) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `EvalContext` |  |  |
| `env` | `Environment` |  |  |

Returns: `bool`

### Method `ConditionRule.evaluate`

`evaluate(ctx: EvalContext, env: Environment) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `EvalContext` |  |  |
| `env` | `Environment` |  |  |

Returns: `bool`

## Alias `ConditionSet`

Re-exported from [`navrules.conditions.ConditionSet`](API-Reference-navrules.conditions).

## Alias `Environment`

Re-exported from [`navrules.environment.Environment`](API-Reference-navrules.environment).

## Alias `EvalContext`

Re-exported from [`navrules.context.EvalContext`](API-Reference-navrules.context).

## Alias `OperatorRegistry`

Re-exported from [`navrules.operators.OperatorRegistry`](API-Reference-navrules.operators).

## Alias `make_resolver`

Re-exported from [`navrules.conditions.make_resolver`](API-Reference-navrules.conditions).
