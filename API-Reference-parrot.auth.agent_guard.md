# parrot.auth.agent_guard

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/auth/agent_guard.py)

Agent-level PBAC guard for bot resolution.

This module provides the building blocks for enforcing PBAC policies at the
bot-resolution entry points (``BotManager.get_bot`` and
``AgentRegistry.get_instance``).

## Class `AgentAccessDenied`

Raised by ``enforce_agent_access`` when PBAC denies bot resolution.

Example::

    try:
        await enforce_agent_access(evaluator, "finance_bot", request)
    except AgentAccessDenied as exc:
        # 403 response
        return web.Response(status=403, text=str(exc))

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot_name` | `str` |  | Name of the bot whose resolution was denied. |
| `user_id` | `Optional[str]` | `None` | Subject identifier from the request session. |
| `matched_policy` | `Optional[str]` | `None` | Policy name that triggered the denial, if any. |
| `reason` | `Optional[str]` | `None` | Human-readable denial reason, if any. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `bot_name` |  | Name of the bot that was denied. |
| `user_id` |  | User/subject identifier extracted from the request session. |
| `matched_policy` |  | Name of the policy rule that triggered the denial (may be ``None`` if the evaluator did not report one). |
| `reason` |  | Human-readable denial reason from the evaluator (may be ``None``). |

## Alias `PolicyRuleConfig`

Re-exported from [`parrot.auth.models.PolicyRuleConfig`](API-Reference-parrot.auth.models).

## Function `enforce_agent_access`

Raise ``AgentAccessDenied`` if the request's subject cannot resolve ``bot_name``.

Allow-paths (no exception raised):
  - ``evaluator is None`` — PBAC not initialized; backwards-compatible allow.
  - ``request is None`` — programmatic Python invocation (script, CLI, internal
    crew composition, tests). PBAC enforcement is HTTP-scoped: no request,
    no check. (Resolved §8 Q1.)
  - No policies are registered for ``agent:<bot_name>`` — bot is public.
  - ``PolicyEvaluator.check_access(...)`` returns ``allowed=True``.

Deny-path (``AgentAccessDenied`` raised):
  - ``request is not None`` AND policies are registered AND
    ``PolicyEvaluator.check_access(...)`` returns ``allowed=False``.

Logs a WARNING on denials, mirroring the ``PBACPermissionResolver`` pattern.

Example::

    await enforce_agent_access(self.registry._evaluator, name, request)

`enforce_agent_access(evaluator: object | None, bot_name: str, request: Optional[web.Request]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `evaluator` | `object \| None` |  | Shared ``PolicyEvaluator`` instance (from ``AgentRegistry._evaluator``), or ``None`` when PBAC is disabled. |
| `bot_name` | `str` |  | Base name of the bot being resolved (used as ``resource_name``). |
| `request` | `Optional[web.Request]` |  | The incoming aiohttp request, or ``None`` for programmatic calls. |

Raises:

- `AgentAccessDenied` — When the evaluator denies the request's subject.

## Attribute `logger`

## Function `parse_bot_permissions`

Validate and parse the JSONB shape stored in ``ai_bots.permissions``.

Accepted shapes (all treated as **public** — any authenticated user allowed):
  - ``None``
  - ``{}``
  - ``{"permissions": []}``

Accepted shape (deny-by-default with explicit rules):
  - ``{"permissions": [<PolicyRuleConfig dict>, ...]}``

Forgiving fallback (bare list coerced to canonical shape):
  - ``[<rule dict>, ...]``

Any other shape raises ``ValueError`` so that malformed rows fail loudly
at load time rather than being silently treated as public.

Examples::

    >>> parse_bot_permissions(None)
    []
    >>> parse_bot_permissions({})
    []
    >>> parse_bot_permissions({"permissions": []})
    []
    >>> rules = parse_bot_permissions(
    ...     {"permissions": [{"action": "agent:resolve", "effect": "allow",
    ...                       "groups": ["engineering"]}]}
    ... )
    >>> len(rules)
    1

`parse_bot_permissions(value: dict | list | None) -> list[PolicyRuleConfig]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `dict \| list \| None` |  | Raw value read from ``navigator.ai_bots.permissions``. |

Returns: `list[PolicyRuleConfig]` — List of ``PolicyRuleConfig`` instances. Empty list means public.

Raises:

- `ValueError` — When ``value`` has an unrecognised shape or contains
invalid rule dicts (e.g., missing required ``action`` field).
