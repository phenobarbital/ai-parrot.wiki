# navrules.policies

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/navrules/src/navrules/policies.py)

Evaluation policies and typed results.

## Alias `AbstractRule`

Re-exported from [`navrules.abstract.AbstractRule`](API-Reference-navrules.abstract).

## Class `Policy`

How a RuleSet combines its rules.

* ALL_MATCH — every rule must match (historic rewards semantics).
* ANY_MATCH — at least one rule must match.
* FIRST_MATCH — rules are scanned in priority order (descending, stable);
  the first matching rule short-circuits and provides the result value.

## Class `RuleResult`

Outcome of evaluating one rule.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `matched` | `bool` |  |  |
| `rule` | `Optional['AbstractRule']` | `None` |  |
| `value` | `Optional[T]` | `None` |  |
| `error` | `Optional[str]` | `None` |  |
| `meta` | `dict` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `matched` | `bool` |  | Whether the rule matched. |
| `rule` | `Optional['AbstractRule']` | `None` | The rule instance (None for synthetic results). |
| `value` | `Optional[T]` | `None` | The rule's declared result payload when matched. |
| `error` | `Optional[str]` | `None` | Exception message when the rule raised (treated as no-match). |
| `meta` | `dict` | `field(default_factory=dict)` | Free-form diagnostic data. |

## Class `RuleSetResult`

Outcome of evaluating a whole RuleSet.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `matched` | `bool` |  |  |
| `value` | `Optional[T]` |  |  |
| `results` | `tuple[RuleResult, ...]` |  |  |
| `policy` | `Policy` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `matched` | `bool` |  | Aggregate verdict under the policy. |
| `value` | `Optional[T]` |  | FIRST_MATCH: the winning rule's result (or the set default); ALL/ANY: the default payload when matched, else None. |
| `results` | `tuple[RuleResult, ...]` |  | Per-rule outcomes. Under FIRST_MATCH with short-circuit only the rules actually inspected are present. |
| `policy` | `Policy` |  | The policy that produced this result. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `rule` | `Optional['AbstractRule']` | The winning rule under FIRST_MATCH (None otherwise/no match). |

## Attribute `T`
