# parrot.auth.dataplane_guard

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/auth/dataplane_guard.py)

DataPlanePolicyGuard for FEAT-228 Data-Plane Authorization.

A sibling of :class:`~parrot.auth.dataset_guard.DatasetPolicyGuard` that
evaluates **physical-resource** PBAC policies: ``driver:connect``,
``table:read``, and ``source:read`` actions against the shared
``PolicyEvaluator``.

Architecture mirrors ``DatasetPolicyGuard`` exactly:
- Same lazy-import pattern for ``navigator-auth`` types (fail-open on
  ``ImportError``).
- Same ``to_eval_context`` bridge from ``PermissionContext`` to
  ``EvalContext``.
- Same WARNING-on-deny log format for operator visibility.
- Fail-open when no ``PermissionContext`` is available (FEAT-151 parity).
- Fail-closed on evaluator errors for guarded resources.

Resource naming (Spec §2):
    ``driver:<driver>``                  action: ``driver:connect``
    ``table:<driver>:<schema>.<table>``  action: ``table:read``
    ``source:<type>:<identifier>``       action: ``source:read``

Usage::

    guard = DataPlanePolicyGuard(
        evaluator=evaluator,
        rls_registry=registry,
        sensitive_drivers=frozenset({"bigquery_finance"}),
    )
    await guard.authorize_source(ctx, resources)  # raises AuthorizationRequired on denial

## Alias `AuthorizationRequired`

Re-exported from [`parrot.auth.exceptions.AuthorizationRequired`](API-Reference-parrot.auth.exceptions).

## Class `DataPlanePolicyGuard`

Data-plane authorization guard for driver / table / source resources.

Sibling of :class:`~parrot.auth.dataset_guard.DatasetPolicyGuard`.
Evaluates three resource dimensions:
- ``driver`` → action ``driver:connect``
- ``table``  → action ``table:read``
- ``source`` → action ``source:read``

Failure semantics:
- ``ctx is None`` → fail-open (no enforcement; FEAT-151 parity).
- ``ImportError`` for ``navigator-auth`` → fail-open.
- Any other evaluator exception → fail-closed (DENY) + WARNING log.
- ``sensitive_drivers`` pre-check rejects non-slug sources before
  any PBAC evaluation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `evaluator` | `'PolicyEvaluator'` |  | Shared ``PolicyEvaluator`` instance (same as ``DatasetPolicyGuard``). |
| `rls_registry` | `'RlsRegistry'` |  | :class:`~parrot.auth.rls_registry.RlsRegistry` for RLS predicate lookup. |
| `sensitive_drivers` | `frozenset[str]` | `frozenset()` | Set of driver names that require ``QuerySlugSource`` (slug-only enforcement mode). |
| `logger` | `Optional[logging.Logger]` | `None` | Optional logger; defaults to module-level logger. |

### Method `DataPlanePolicyGuard.is_sensitive_driver`

Return True if this driver is classed as 'sensitive' (slug-only).

`is_sensitive_driver(driver: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `str` |  | Canonical driver name. |

Returns: `bool` — True when the driver requires ``QuerySlugSource`` access.

### Method `DataPlanePolicyGuard.can_connect_driver`

Check whether the subject may connect to the given driver.

Evaluates ``driver:connect`` on resource ``driver:<driver>``.

`can_connect_driver(ctx: PermissionContext, driver: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `PermissionContext` |  | Current :class:`~parrot.auth.permission.PermissionContext`. |
| `driver` | `str` |  | Canonical driver name. |

Returns: `bool` — True if allowed, False if denied.  Returns True (fail-open) when ``navigator-auth`` is not installed.

### Method `DataPlanePolicyGuard.filter_tables`

Return the subset of tables the subject may read.

Evaluates ``table:read`` on each ``table:<driver>:<table>`` resource
using a batch ``filter_resources`` call.

`filter_tables(ctx: PermissionContext, driver: str, tables: list[str]) -> set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `PermissionContext` |  | Current permission context. |
| `driver` | `str` |  | Canonical driver name (for resource prefixing). |
| `tables` | `list[str]` |  | List of table resource strings (``"driver:schema.table"`` form, as produced by the resolver). |

Returns: `set[str]` — Set of allowed table resource strings.

### Method `DataPlanePolicyGuard.authorize_source`

Run the full authorization chain for a physical resource set.

Chain (Spec §2 enforcement chain, steps 1–4):
1. ``ctx is None`` → fail-open (return without checking).
2. Gate ``driver:connect`` on ``resources.driver``.
3. Gate ``table:read`` on each table in ``resources.tables``.
   OR gate ``source:read`` on ``resources.source_type/source_id``.
4. Raise :class:`~parrot.auth.exceptions.AuthorizationRequired` if
   any gate denies.

`authorize_source(ctx: Optional[PermissionContext], resources: 'PhysicalResources') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Optional[PermissionContext]` |  | Current permission context.  ``None`` → fail-open. |
| `resources` | `'PhysicalResources'` |  | Resolved physical resources from the resolver. |

Raises:

- `AuthorizationRequired` — When any resource gate denies the request.

### Method `DataPlanePolicyGuard.rls_predicates`

Collect RLS predicates for the given resources from the registry.

Looks up matching :class:`~parrot.auth.rls_registry.RlsRule` objects
from the :class:`~parrot.auth.rls_registry.RlsRegistry` and renders
them with the subject's attributes.

`rls_predicates(ctx: PermissionContext, resources: 'PhysicalResources') -> 'list[RlsPredicate]'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `PermissionContext` |  | Current permission context. |
| `resources` | `'PhysicalResources'` |  | Resolved physical resources (driver + tables). |

Returns: `'list[RlsPredicate]'` — List of rendered :class:`~parrot.auth.rls_registry.RlsPredicate` objects ready for injection.  Empty list when no rules match.

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `PhysicalResources`

Re-exported from [`parrot.tools.dataset_manager.sources.resolver.PhysicalResources`](API-Reference-parrot.tools.dataset_manager.sources.resolver).

## Alias `RlsPredicate`

Re-exported from [`parrot.auth.rls_registry.RlsPredicate`](API-Reference-parrot.auth.rls_registry).

## Alias `RlsRegistry`

Re-exported from [`parrot.auth.rls_registry.RlsRegistry`](API-Reference-parrot.auth.rls_registry).

## Alias `to_eval_context`

Re-exported from [`parrot.auth.permission.to_eval_context`](API-Reference-parrot.auth.permission).
