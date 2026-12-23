# parrot.auth.dataset_guard

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/auth/dataset_guard.py)

PBAC enforcement helper for DatasetManager.

This module provides ``DatasetPolicyGuard``, a wrapper around
``navigator-auth``'s ``PolicyEvaluator`` that exposes three async methods
tailored to dataset-level and column-level access control.

Architecture
------------
``DatasetPolicyGuard`` mirrors ``PBACPermissionResolver``
(``parrot/auth/resolver.py:247``) in shape and discipline:

- Same lazy-import pattern for ``navigator-auth`` types (fail-open on
  ``ImportError``).
- Same ``to_eval_context`` bridge from ``PermissionContext`` to
  ``EvalContext``.
- Same WARNING-on-deny log format for operator visibility.
- Same fail-closed semantics on any non-``ImportError`` runtime error.

It is a **sibling** of ``PBACPermissionResolver``, NOT a subclass.  Both
wrap the same ``PolicyEvaluator`` instance but expose different interfaces:

- ``PBACPermissionResolver`` → ``ResourceType.TOOL``, action ``tool:execute``
- ``DatasetPolicyGuard``      → ``ResourceType.DATASET``, actions
  ``dataset:read`` / ``dataset:column:read``

Usage example (wired at app startup after ``setup_pbac``)::

    pdp, evaluator, guardian = setup_pbac(app, policy_dir="policies")
    if evaluator is not None:
        dataset_guard = DatasetPolicyGuard(evaluator=evaluator)
        dataset_manager = DatasetManager(policy_guard=dataset_guard)

Resource naming convention
--------------------------
``DatasetPolicyGuard`` passes resource names to ``PolicyEvaluator`` using the
``"dataset:<name>"`` prefix for dataset-level checks and
``"dataset:<dataset>:<column>"`` for column-level checks.  This matches the
resource key format declared in YAML policy files::

    resources:
      - "dataset:financial_data"        # dataset:read
      - "dataset:sales:profit_margin"   # dataset:column:read

## Class `DatasetPolicyGuard`

PBAC enforcement for DatasetManager.

Wraps a shared ``PolicyEvaluator`` (the same instance used by
``Guardian`` and ``PBACPermissionResolver``) with dataset-specific
resource type and actions.

Failure semantics (mirrors ``PBACPermissionResolver``):

- ``ImportError`` on ``navigator-auth`` → all methods return
  "all-allowed" (fail-open; preserves backwards compat when the SDK is
  absent).
- Any *other* exception inside a filter/check → log WARNING with
  ``user_id`` + resource name + reason; return DENY for the affected
  subset (fail-closed).
- ``PermissionContext.session`` is ``None`` or ``user_id`` is ``None``
  → DENY for every resource (fail-closed).

Backwards-compatible opt-in: ``DatasetManager`` instantiated without
a ``policy_guard`` argument performs no enforcement.  Datasets that
have no matching YAML policy remain visible to all users.

Example::

    guard = DatasetPolicyGuard(evaluator=evaluator)
    allowed = await guard.filter_datasets(ctx, ["sales", "finance"])
    # → {"sales"}  (if "finance" is denied for this user)

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `evaluator` | `'PolicyEvaluator'` |  | Shared ``PolicyEvaluator`` instance (injected by app bootstrap after ``setup_pbac()``). |
| `logger` | `Optional[logging.Logger]` | `None` | Optional logger; defaults to ``logging.getLogger(__name__)``. |

### Method `DatasetPolicyGuard.filter_datasets`

Return the subset of datasets the user is permitted to read.

Performs a single batch ``filter_resources`` call against the
``PolicyEvaluator`` using ``resource_type=ResourceType.DATASET`` and
``action="dataset:read"``.

Failure semantics:

- Empty input → returns empty set immediately (no evaluator call).
- Missing session / user_id → returns empty set (fail-closed).
- ``ImportError`` for ``navigator-auth`` → returns all names
  (fail-open; SDK absent → no enforcement).
- Any other exception → logs WARNING and returns empty set
  (fail-closed).

`filter_datasets(context: PermissionContext, dataset_names: list[str]) -> set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `PermissionContext` |  | Request-scoped permission context carrying user identity. |
| `dataset_names` | `list[str]` |  | Full list of candidate dataset names. |

Returns: `set[str]` — Subset of ``dataset_names`` that the policy allows this user to read.  Returns all names when ``navigator-auth`` is not installed.

### Method `DatasetPolicyGuard.filter_columns`

Return allowed columns in their original input order.

Calls ``filter_resources`` with composite resource names
``"<dataset_name>:<column>"`` and ``action="dataset:column:read"``.
The returned list preserves the original column order — it is a
filtered subsequence of ``columns``, not a reordering.

Drop-silent semantics: denied columns are simply absent from the
output.  The caller (``DatasetManager``) must NOT add any marker,
metadata field, or warning that exposes the redaction to the LLM.

Failure semantics mirror ``filter_datasets``.

`filter_columns(context: PermissionContext, dataset_name: str, columns: list[str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `PermissionContext` |  | Request-scoped permission context. |
| `dataset_name` | `str` |  | Name of the dataset owning these columns. |
| `columns` | `list[str]` |  | Full list of column names to evaluate. |

Returns: `list[str]` — Allowed columns in original input order.  Returns all columns when ``navigator-auth`` is not installed.

### Method `DatasetPolicyGuard.can_read_dataset`

Single-resource check — can the user read this dataset?

Used by ``DatasetManager._pre_execute`` as a Layer-2 defence-in-depth
check after the dataset has already been removed from the tool list by
``get_tools_filtered``.

Logs a WARNING on denial (same format as ``PBACPermissionResolver``
at ``resolver.py:331–337``) to provide an audit trail for callers
that bypass the Layer-1 filter.

Failure semantics:

- Missing session / user_id → returns ``False`` (fail-closed).
- ``ImportError`` for ``navigator-auth`` → returns ``True`` (fail-open).
- Any other exception → logs WARNING and returns ``False``
  (fail-closed).

`can_read_dataset(context: PermissionContext, dataset_name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `PermissionContext` |  | Request-scoped permission context. |
| `dataset_name` | `str` |  | Name of the dataset to check. |

Returns: `bool` — ``True`` when the policy allows this user to read the dataset, ``False`` otherwise.

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `to_eval_context`

Re-exported from [`parrot.auth.permission.to_eval_context`](API-Reference-parrot.auth.permission).
