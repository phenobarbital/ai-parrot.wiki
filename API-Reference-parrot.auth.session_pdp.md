# parrot.auth.session_pdp

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/auth/session_pdp.py)

Fresh and assurance-aware PDP decisions for ``AbstractBot.session()`` (FEAT-1005).

navigator-auth's ``PolicyEvaluator`` caches decisions under a key that has no roles and no
assurance, and its Rust engine ignores ``conditions.context``. These helpers take a decision that
is never read from or left in that cache, and report the assurance conditions (``mfa``, ``amr``,
``auth_method``) of the winning policy that the request does not satisfy.

navigator-auth's ``EvalContext`` has no ``amr`` attribute and stores ``bool(userinfo["mfa"])``, so
``amr`` falls back to the session userinfo and ``mfa`` is checked against the raw userinfo value.

Duck-typed on purpose: no navigator-auth import, so this module loads without it.

## Attribute `ASSURANCE_CONDITION_KEYS`

Type: `tuple[str, ...]`

## Function `check_access_fresh`

Evaluate one decision that is neither read from nor left in the evaluator's cache.

Invalidates the user's entries (``evaluator_cache_user``) immediately before ``check_access``
and, in ``finally``, immediately after; an empty user component clears the whole cache
instead. No await between the calls.

`check_access_fresh(evaluator: Any, eval_ctx: Any, resource_type: Any, resource_name: str, action: str, *, org_id: int, client_id: int) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `evaluator` | `Any` |  | The navigator-auth ``PolicyEvaluator``. |
| `eval_ctx` | `Any` |  | The ``EvalContext`` to evaluate. |
| `resource_type` | `Any` |  | The navigator-auth ``ResourceType`` member. |
| `resource_name` | `str` |  | The resource name (e.g. the bot name). |
| `action` | `str` |  | The action (e.g. ``"agent:chat"``). |
| `org_id` | `int` |  | Tenant organization id forwarded to ``check_access``. |
| `client_id` | `int` |  | Tenant client id forwarded to ``check_access``. |

Returns: `Any` — The evaluator's result, unchanged.

Raises:

- `Exception` — Whatever ``check_access`` or ``invalidate_cache`` raised, after the cleanup.

## Function `evaluator_cache_user`

User component navigator-auth's PolicyEvaluator puts in its cache key for ``eval_ctx``.

Mirrors ``PolicyEvaluator.check_access``: ``userinfo["username"]``, else ``userinfo["user_id"]``,
else ``"anonymous"`` (also for a missing/empty userinfo or an AttributeError/TypeError, including
one raised while building the set of groups), as ``str``.

`evaluator_cache_user(eval_ctx: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `eval_ctx` | `Any` |  | The navigator-auth ``EvalContext`` about to be evaluated. |

Returns: `str` — The cache-key user component, ``str``-ed exactly as navigator-auth does.

## Attribute `logger`

## Function `unmet_assurance_conditions`

Assurance keys of the policy that allowed ``result`` that ``eval_ctx`` does not satisfy.

The request's values come from ``_context_value``: the context attribute, with ``amr`` falling
back to the session userinfo and ``mfa`` checked against the raw userinfo value.

`unmet_assurance_conditions(evaluator: Any, result: Any, eval_ctx: Any) -> tuple[str, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `evaluator` | `Any` |  | The navigator-auth ``PolicyEvaluator`` that produced ``result``. |
| `result` | `Any` |  | Its ``EvaluationResult``. |
| `eval_ctx` | `Any` |  | The ``EvalContext`` that was evaluated. |

Returns: `tuple[str, ...]` — ``()`` when ``result.allowed`` is falsy or ``result.matched_policy`` is not a non-empty ``str``; otherwise the unmet keys of every policy named ``matched_policy``, in ``ASSURANCE_CONDITION_KEYS`` order, without duplicates.

Raises:

- `AttributeError` — ``evaluator`` has no ``_index`` (navigator-auth API drift).
