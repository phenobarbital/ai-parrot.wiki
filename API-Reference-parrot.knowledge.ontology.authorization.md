# parrot.knowledge.ontology.authorization

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/ontology/authorization.py)

Intent-level authorization checker for the ontology pipeline (FEAT-158).

``AuthorizationChecker`` evaluates ``AuthorizationSpec`` rules **after** entity
resolution and **before** graph traversal. Rules are OR-combined: the first
matching rule grants access. When no rule matches and ``spec.default_deny=True``
(the default), access is denied with a human-readable reason.

**Default-deny is explicit and load-bearing.** Every ``AuthorizationSpec``
without a matching rule will deny unless explicitly overridden with
``default_deny=False``. This is documented here because pattern authors must
be aware: an empty ``rules: []`` spec with ``default_deny=True`` (the default)
will ALWAYS deny. That is the intended behavior for the paranoid default.

Supported rules (five declarative types):
- ``always``: unconditionally allow.
- ``target_is_self``: allow if the requesting user equals any resolved entity.
- ``target_in_management_chain``: typed traversal (depth ≤ 10) along
  ``reports_to`` edges from the requesting user. Allow if any resolved entity
  is found within depth 10.
- ``has_role``: allow if ``rule.role`` is in ``user_context["roles"]``.
- ``same_department``: allow if the requesting user's department equals the
  resolved entity's department (fetched via a graph lookup).

Usage::

    checker = AuthorizationChecker(graph_store=graph_store)
    allowed, reason = await checker.check(
        spec=pattern.authorization,
        user_context={"user_id": "Emp/42", "roles": ["hr_manager"]},
        resolved_entities={"target_employee": "Emp/55"},
        tenant_id="acme",
    )

## Class `AuthorizationChecker`

Evaluates declarative authorization rules against resolved entities.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `graph_store` | `OntologyTraversalStore` |  | Typed traversal store used for management-chain and same-department lookups. |
| `reports_to_collection` | `str` | `'reports_to'` | Edge collection name for the ``reports_to`` relation. Defaults to ``"reports_to"``. |

### Method `AuthorizationChecker.check`

Evaluate ``spec.rules`` in order, returning on first match.

OR semantics: iterates rules in declaration order; the first rule that
grants access short-circuits the rest and returns ``(True, None)``.

Default-deny: if no rule matches and ``spec.default_deny`` is True,
returns ``(False, "no authorization rule matched")``. If
``default_deny=False``, returns ``(True, None)`` (intentional bypass
for fully-trusted patterns such as internal service calls).

Missing ``user_id`` in ``user_context`` causes all rules except
``always`` to deny immediately with a specific reason.

`check(spec: AuthorizationSpec, user_context: dict[str, Any], resolved_entities: dict[str, str], tenant_id: str) -> tuple[bool, str | None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `AuthorizationSpec` |  | Declarative authorization spec from the matched pattern. |
| `user_context` | `dict[str, Any]` |  | Session data. Must contain ``user_id`` for all non-``always`` rules. |
| `resolved_entities` | `dict[str, str]` |  | Mapping from rule_name → graph ``_id`` produced by the entity resolver. |
| `tenant_id` | `str` |  | Tenant identifier for scoping graph traversals. |

Returns: `tuple[bool, str | None]` — ``(True, None)`` if access is granted. ``(False, denial_reason)`` if access is denied.

## Alias `AuthorizationRule`

Re-exported from [`parrot.knowledge.ontology.schema.AuthorizationRule`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `AuthorizationSpec`

Re-exported from [`parrot.knowledge.ontology.schema.AuthorizationSpec`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `MergedOntology`

Re-exported from [`parrot.knowledge.ontology.schema.MergedOntology`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `OntologyTraversalStore`

Re-exported from [`parrot.knowledge.ontology.contracts.OntologyTraversalStore`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).
