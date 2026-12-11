# parrot.auth.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/auth/models.py)

Policy Rule Configuration models for AI-Parrot PBAC.

This module provides the ``PolicyRuleConfig`` Pydantic model for declaring
access rules at the bot/agent level. Rules are converted to the policy dict
format consumed by ``PolicyLoader.load_from_dict()``. The resulting
``ResourcePolicy`` objects can then be passed to ``PolicyEvaluator.load_policies()``.

Typical usage::

    class MyBot(AbstractBot):
        policy_rules = [
            {"action": "agent:chat", "effect": "allow", "groups": ["engineering"]},
        ]

Or in BotConfig YAML::

    policies:
      - action: agent:chat
        effect: allow
        groups: [engineering, ops]
        priority: 10

## Class `PolicyRuleConfig`

Simple policy rule format for bot-level declaration.

Represents a single access-control rule that can be declared on an
AbstractBot subclass or in a BotConfig YAML ``policies:`` section.

Rules default to ``priority=10``, which is below operator YAML files
(``priority >= 20``) so that operators can always override code-declared rules.

Example::

    rule = PolicyRuleConfig(
        action="agent:chat",
        effect="allow",
        groups=["engineering"],
        priority=10,
    )
    policy_dict = rule.to_resource_policy("my_finance_bot")

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `action` | `str` |  | The action this rule controls, e.g. ``"agent:chat"``, ``"agent:configure"``, ``"agent:list"``, ``"tool:list"``. |
| `effect` | `Literal['allow', 'deny']` | `'allow'` | ``"allow"`` (default) or ``"deny"``. |
| `groups` | `Optional[list[str]]` | `None` | Subject groups this rule applies to. ``None`` means any group. |
| `roles` | `Optional[list[str]]` | `None` | Subject roles this rule applies to. ``None`` means any role. |
| `priority` | `int` | `10` | Evaluation priority — higher number evaluated first. Default is ``10`` (below operator YAML at ``>= 20``). |
| `description` | `Optional[str]` | `None` | Human-readable description of this rule. |
| `conditions` | `Optional[dict[str, Any]]` | `None` | Reserved for future extensibility (time windows, IP restrictions, etc.). Passed through to the policy dict if present. |
| `resource` | `Optional[str]` | `None` | Explicit non-agent resource identifier for this rule. When ``None``, the policy targets ``agent:<name>`` as before. |

### Method `PolicyRuleConfig.action_must_be_nonempty`

Validate that action is non-empty string.

`action_must_be_nonempty(v: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `str` |  | The action string to validate. |

Returns: `str` — The validated action string.

Raises:

- `ValueError` — If action is empty or whitespace.

### Method `PolicyRuleConfig.to_resource_policy`

Convert this rule to a navigator-auth policy dict.

Produces a policy entry for ``PolicyLoader.load_from_dict()``,
which mirrors the YAML policy schema used in ``policies/agents.yaml``.

Example::

    rule = PolicyRuleConfig(action="agent:chat", groups=["finance"])
    policy = rule.to_resource_policy("finance_bot")
    # {
    #     "name": "code_rule_finance_bot_agent:chat",
    #     "effect": "allow",
    #     "resources": ["agent:finance_bot"],
    #     "actions": ["agent:chat"],
    #     "subjects": {"groups": ["finance"]},
    #     "priority": 10,
    # }

`to_resource_policy(agent_name: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | The bot/agent name to embed in the resource identifier, e.g. ``"finance_bot"`` → resource ``"agent:finance_bot"``. |

Returns: `dict` — A policy dict with keys ``name``, ``effect``, ``resources``, ``actions``, ``subjects``, ``priority``, and optionally ``conditions`` and ``description``.
