# navrules.loader

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/navrules/src/navrules/loader.py)

RuleLoader: turn JSON-friendly specs into rule instances.

Generalizes nav-rewards ``RewardObject._load_rule``/``_load_rule_from_dict``.
Accepted spec shapes (all coming from JSON or DB rows):

* ``"ClassName"``
* ``["ClassName"]`` / ``["ClassName", {kwargs}]``
* ``{"rule_type": "ClassName", **kwargs}`` (or ``"type"`` key)
* an already-built AbstractRule instance (passed through)

Unlike the original (which logged and returned None, letting None leak into
the rule list), malformed specs raise :class:`RuleLoadError`.

## Alias `AbstractRule`

Re-exported from [`navrules.abstract.AbstractRule`](API-Reference-navrules.abstract).

## Class `RuleLoadError`

Raised when a rule spec cannot be resolved or instantiated.

## Class `RuleLoader`

Resolves rule class names and instantiates rules from specs.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `modules` | `Sequence[str]` | `('navrules.abstract',)` | Module paths searched (in order) for rule classes by name. |
| `types` | `Optional[dict[str, type[AbstractRule]]]` | `None` | Explicit name -> class mapping, checked before modules. |
| `defaults_injector` | `Optional[Callable[[str, dict], dict]]` | `None` | ``(rule_name, kwargs) -> kwargs`` hook to inject per-consumer defaults (e.g. rewards injects current_reward_id for ComputedRule). |
| `conditions` | `Optional[dict]` | `None` | Base condition spec merged into every loaded rule (rewards passes the reward-level conditions here). |

### Method `RuleLoader.register`

Register an explicit rule class under a name.

`register(name: str, rule_class: type[AbstractRule]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `rule_class` | `type[AbstractRule]` |  |  |

### Method `RuleLoader.resolve_class`

Resolve a rule class by name from types, then modules.

`resolve_class(rule_name: str) -> type[AbstractRule]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rule_name` | `str` |  |  |

Returns: `type[AbstractRule]`

### Method `RuleLoader.load`

Instantiate a rule from any accepted spec shape.

`load(spec: Union[str, list, dict, AbstractRule]) -> AbstractRule`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `Union[str, list, dict, AbstractRule]` |  |  |

Returns: `AbstractRule`
