# parrot.flows.dev_loop.test_scope.select

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/select.py)

Tier entry point for the test-scope kernel (FEAT-563).

## Alias `CoreHit`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.CoreHit`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Alias `ImportIndex`

Re-exported from [`parrot.flows.dev_loop.test_scope.impact.ImportIndex`](API-Reference-parrot.flows.dev_loop.test_scope.impact).

## Alias `RunnerRegistry`

Re-exported from [`parrot.flows.dev_loop.test_scope.runners.registry.RunnerRegistry`](API-Reference-parrot.flows.dev_loop.test_scope.runners.registry).

## Alias `ScopePlan`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.ScopePlan`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Alias `ScopePolicy`

Re-exported from [`parrot.flows.dev_loop.test_scope.policy.ScopePolicy`](API-Reference-parrot.flows.dev_loop.test_scope.policy).

## Alias `TIERS`

Re-exported from [`parrot.flows.dev_loop.test_scope.policy.TIERS`](API-Reference-parrot.flows.dev_loop.test_scope.policy).

## Alias `TestContract`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.TestContract`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Alias `TestTarget`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.TestTarget`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Alias `build_plan`

Re-exported from [`parrot.flows.dev_loop.test_scope.planner.build_plan`](API-Reference-parrot.flows.dev_loop.test_scope.planner).

## Function `changed_files`

`git diff --name-only --diff-filter=d <base>...HEAD` ∪ uncommitted/untracked paths; [] on git failure.

`changed_files(worktree: Path, base_ref: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |
| `base_ref` | `str` |  |  |

Returns: `list[str]`

## Alias `detect_core`

Re-exported from [`parrot.flows.dev_loop.test_scope.impact.detect_core`](API-Reference-parrot.flows.dev_loop.test_scope.impact).

## Alias `distribution_of`

Re-exported from [`parrot.flows.dev_loop.test_scope.mirror.distribution_of`](API-Reference-parrot.flows.dev_loop.test_scope.mirror).

## Alias `impacted_tests`

Re-exported from [`parrot.flows.dev_loop.test_scope.impact.impacted_tests`](API-Reference-parrot.flows.dev_loop.test_scope.impact).

## Alias `load_registry`

Re-exported from [`parrot.flows.dev_loop.test_scope.runners.registry.load_registry`](API-Reference-parrot.flows.dev_loop.test_scope.runners.registry).

## Alias `module_name_for`

Re-exported from [`parrot.flows.dev_loop.test_scope.impact.module_name_for`](API-Reference-parrot.flows.dev_loop.test_scope.impact).

## Function `plan_tests`

Plan bounded tests using either a declared contract or direct-import fallback.

`plan_tests(*, worktree: Path, changed_files: Sequence[str], tier: str, declared: Sequence[Sequence[str]] = (), contract: TestContract | None = None, policy: ScopePolicy | None = None, registry: RunnerRegistry | None = None) -> ScopePlan`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |
| `changed_files` | `Sequence[str]` |  |  |
| `tier` | `str` |  |  |
| `declared` | `Sequence[Sequence[str]]` | `()` |  |
| `contract` | `TestContract \| None` | `None` |  |
| `policy` | `ScopePolicy \| None` | `None` |  |
| `registry` | `RunnerRegistry \| None` | `None` |  |

Returns: `ScopePlan`
