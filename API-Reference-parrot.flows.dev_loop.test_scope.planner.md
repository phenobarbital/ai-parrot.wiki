# parrot.flows.dev_loop.test_scope.planner

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/planner.py)

Group selected targets into one pytest invocation per distribution (FEAT-563 M1).

## Alias `AGENT_FLAGS`

Re-exported from [`parrot.flows.dev_loop.test_scope.policy.AGENT_FLAGS`](ref:parrot.flows.dev_loop.test_scope.policy).

## Alias `CoreHit`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.CoreHit`](ref:parrot.flows.dev_loop.test_scope.datatypes).

## Alias `Invocation`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.Invocation`](ref:parrot.flows.dev_loop.test_scope.datatypes).

## Attribute `OVERRIDE_MARKER_EXPRESSION`

Type: `str`

## Attribute `PER_DIST_EXTRA_ARGS`

Type: `tuple[str, ...]`

## Alias `RunnerRegistry`

Re-exported from [`parrot.flows.dev_loop.test_scope.runners.registry.RunnerRegistry`](ref:parrot.flows.dev_loop.test_scope.runners.registry).

## Alias `ScopePlan`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.ScopePlan`](ref:parrot.flows.dev_loop.test_scope.datatypes).

## Alias `ScopePolicy`

Re-exported from [`parrot.flows.dev_loop.test_scope.policy.ScopePolicy`](ref:parrot.flows.dev_loop.test_scope.policy).

## Alias `TIERS`

Re-exported from [`parrot.flows.dev_loop.test_scope.policy.TIERS`](ref:parrot.flows.dev_loop.test_scope.policy).

## Alias `TestContract`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.TestContract`](ref:parrot.flows.dev_loop.test_scope.datatypes).

## Alias `TestTarget`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.TestTarget`](ref:parrot.flows.dev_loop.test_scope.datatypes).

## Function `build_plan`

Group targets by runner/distribution and construct runner-owned invocations.

`build_plan(targets: Sequence[TestTarget], *, tier: str, worktree: Path, policy: ScopePolicy, escalated: Sequence[str] = (), core_hits: Sequence[CoreHit] = (), skipped_escalations: Sequence[str] = (), cap_hits: Mapping[str, tuple[str, ...]] | None = None, cap_impacted: Mapping[str, str] | None = None, notes: Sequence[str] = (), contract: TestContract | None = None, mode: str = 'fallback', registry: RunnerRegistry | None = None) -> ScopePlan`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `targets` | `Sequence[TestTarget]` |  |  |
| `tier` | `str` |  |  |
| `worktree` | `Path` |  |  |
| `policy` | `ScopePolicy` |  |  |
| `escalated` | `Sequence[str]` | `()` |  |
| `core_hits` | `Sequence[CoreHit]` | `()` |  |
| `skipped_escalations` | `Sequence[str]` | `()` |  |
| `cap_hits` | `Mapping[str, tuple[str, ...]] \| None` | `None` |  |
| `cap_impacted` | `Mapping[str, str] \| None` | `None` |  |
| `notes` | `Sequence[str]` | `()` |  |
| `contract` | `TestContract \| None` | `None` |  |
| `mode` | `str` | `'fallback'` |  |
| `registry` | `RunnerRegistry \| None` | `None` |  |

Returns: `ScopePlan`

Raises:

- `ValueError` — when ``tier`` is not one of ``TIERS``.

## Alias `load_registry`

Re-exported from [`parrot.flows.dev_loop.test_scope.runners.registry.load_registry`](ref:parrot.flows.dev_loop.test_scope.runners.registry).

## Function `marker_expression_for`

Return the permissive marker expression for an all-contract invocation.

`marker_expression_for(targets: Sequence[TestTarget], *, contract: TestContract | None, policy: ScopePolicy) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `targets` | `Sequence[TestTarget]` |  |  |
| `contract` | `TestContract \| None` |  |  |
| `policy` | `ScopePolicy` |  |  |

Returns: `str`

## Alias `prune_nested`

Re-exported from [`parrot.flows.dev_loop.test_scope.mirror.prune_nested`](ref:parrot.flows.dev_loop.test_scope.mirror).
