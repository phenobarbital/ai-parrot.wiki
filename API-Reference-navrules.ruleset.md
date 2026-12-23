# navrules.ruleset

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/navrules/src/navrules/ruleset.py)

RuleSet: policy-driven evaluation over an ordered collection of rules.

## Alias `AbstractRule`

Re-exported from [`navrules.abstract.AbstractRule`](API-Reference-navrules.abstract).

## Attribute `Backend`

## Alias `ConditionRule`

Re-exported from [`navrules.abstract.ConditionRule`](API-Reference-navrules.abstract).

## Alias `Environment`

Re-exported from [`navrules.environment.Environment`](API-Reference-navrules.environment).

## Alias `EvalContext`

Re-exported from [`navrules.context.EvalContext`](API-Reference-navrules.context).

## Alias `HAS_RUST`

Re-exported from [`navrules._native.HAS_RUST`](API-Reference-navrules._native).

## Alias `Policy`

Re-exported from [`navrules.policies.Policy`](API-Reference-navrules.policies).

## Alias `RuleLoader`

Re-exported from [`navrules.loader.RuleLoader`](API-Reference-navrules.loader).

## Alias `RuleResult`

Re-exported from [`navrules.policies.RuleResult`](API-Reference-navrules.policies).

## Class `RuleSet`

An ordered, policy-driven set of rules.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rules` | `Sequence[Union[AbstractRule, dict, list, str]]` | `()` | Initial rules (instances or loadable specs). |
| `policy` | `Policy` | `Policy.ALL_MATCH` | How rules combine (ALL_MATCH / ANY_MATCH / FIRST_MATCH). |
| `default` | `Optional[T]` | `None` | Value returned when no rule matches (FIRST_MATCH) or the payload attached to an aggregate match (ALL/ANY). |
| `backend` | `Backend` | `'auto'` | "rust" forces the native matcher (raises if unavailable), "python" forces the fallback, "auto" picks Rust when available and every rule is declarative with builtin operators. |
| `loader` | `Optional[RuleLoader]` | `None` | RuleLoader used by :meth:`add_rule` for non-instance specs. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `rules` | `tuple[AbstractRule, ...]` |  |
| `is_declarative` | `bool` | True when every rule is a pure CPU-bound ConditionRule. |
| `is_rust_compilable` | `bool` |  |

### Method `RuleSet.add_rule`

Add a rule instance or a loadable spec (dict/list/str).

`add_rule(rule: Union[AbstractRule, dict, list, str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rule` | `Union[AbstractRule, dict, list, str]` |  |  |

### Method `RuleSet.compile`

Sort rules by priority (descending, stable) and prepare backends.

When the Rust backend is available and applicable, condition specs
are serialized once into a native CompiledRuleSet.

`compile() -> None`

### Method `RuleSet.evaluate_sync`

Synchronous evaluation; requires a fully declarative set.

This is the low-latency path (payrate clock-out): no event loop, no
I/O, optional GIL-released native matching.

`evaluate_sync(ctx: EvalContext, env: Environment) -> RuleSetResult[T]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `EvalContext` |  |  |
| `env` | `Environment` |  |  |

Returns: `RuleSetResult[T]`

### Method `RuleSet.evaluate_batch`

Evaluate many contexts against the same environment.

Declarative sets use the native batch path (rayon) when available.

`evaluate_batch(contexts: Sequence[EvalContext], env: Environment) -> list[RuleSetResult[T]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contexts` | `Sequence[EvalContext]` |  |  |
| `env` | `Environment` |  |  |

Returns: `list[RuleSetResult[T]]`

### Method `RuleSet.fits_all`

AND of every rule's fits() — the corrected rewards pre-filter.

`fits_all(ctx: EvalContext, env: Environment) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `EvalContext` |  |  |
| `env` | `Environment` |  |  |

Returns: `bool`

### Method `RuleSet.evaluate`

Evaluate under the configured policy.

ALL/ANY run rule evaluations concurrently (gather); FIRST_MATCH walks
rules sequentially in priority order and short-circuits.

`evaluate(ctx: EvalContext, env: Environment) -> RuleSetResult[T]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `EvalContext` |  |  |
| `env` | `Environment` |  |  |

Returns: `RuleSetResult[T]`

## Alias `RuleSetResult`

Re-exported from [`navrules.policies.RuleSetResult`](API-Reference-navrules.policies).

## Attribute `T`
