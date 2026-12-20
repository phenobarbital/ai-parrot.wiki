# parrot.flows.dev_loop.test_scope.green_cache

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/green_cache.py)

Content-addressed green cache across merges within one feature (FEAT-699, spec §3 Module 4).

Stdlib-only. Stored in the per-worktree git dir next to the FEAT-604 escalation ledger. Every unknown or
unresolvable input is a cache MISS — the cache may only ever skip work it can prove unchanged.

## Attribute `CACHE_FILENAME`

Type: `str`

## Attribute `CACHE_SCHEMA`

Type: `int`

## Alias `GreenCacheEntry`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.GreenCacheEntry`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Alias `ImportIndex`

Re-exported from [`parrot.flows.dev_loop.test_scope.impact.ImportIndex`](API-Reference-parrot.flows.dev_loop.test_scope.impact).

## Attribute `SELECTOR_VERSION`

Type: `str`

## Alias `ScopePlan`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.ScopePlan`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Alias `ScopePolicy`

Re-exported from [`parrot.flows.dev_loop.test_scope.policy.ScopePolicy`](API-Reference-parrot.flows.dev_loop.test_scope.policy).

## Alias `TestContract`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.TestContract`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Alias `TestTarget`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.TestTarget`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Alias `build_plan`

Re-exported from [`parrot.flows.dev_loop.test_scope.planner.build_plan`](API-Reference-parrot.flows.dev_loop.test_scope.planner).

## Function `cache_namespace`

Namespace for one feature/base/contract; any change invalidates the whole store.

`cache_namespace(*, feature_id: str, base_ref: str, contract_digest: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feature_id` | `str` |  |  |
| `base_ref` | `str` |  |  |
| `contract_digest` | `str` |  |  |

Returns: `str`

## Function `execution_manifest`

Inputs deciding ``target``'s outcome as ``{label: blob}``; None when any input is unresolvable.

`execution_manifest(worktree: Path, target: str, *, marker_expression: str, index: ImportIndex) -> dict[str, str] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |
| `target` | `str` |  |  |
| `marker_expression` | `str` |  |  |
| `index` | `ImportIndex` |  |  |

Returns: `dict[str, str] | None`

## Function `filter_cached`

Drop targets whose stored key equals their current key; rebuild the plan; report them in ``cached``.

`filter_cached(worktree: Path, plan: ScopePlan, *, namespace: str, contract: TestContract | None = None, policy: ScopePolicy | None = None, index: ImportIndex | None = None) -> ScopePlan`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |
| `plan` | `ScopePlan` |  |  |
| `namespace` | `str` |  |  |
| `contract` | `TestContract \| None` | `None` |  |
| `policy` | `ScopePolicy \| None` | `None` |  |
| `index` | `ImportIndex \| None` | `None` |  |

Returns: `ScopePlan`

## Function `invalidate`

Delete the store (no-op outside git or when absent).

`invalidate(worktree: Path) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |

## Attribute `logger`

## Function `namespace_for`

Return the one namespace every driver uses for this feature/base/contract.

`namespace_for(*, feature_id: str, base_ref: str, contract: TestContract | None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feature_id` | `str` |  | ``FEAT-<NNN>`` / ``BRIEF-<KEY>`` the cache belongs to. |
| `base_ref` | `str` |  | Baseline ref, e.g. ``origin/dev``. |
| `contract` | `TestContract \| None` |  | The feature's test contract, or ``None`` when it declares none. |

Returns: `str` — ``cache_namespace`` with ``contract.digest``, or ``""`` when there is no contract.

## Function `record_green`

Record green targets / remove re-red ones, under an exclusive file lock. Never raises.

`record_green(worktree: Path, *, namespace: str, plan: ScopePlan, nodes: Sequence[tuple[str, str]], unmapped: int = 0, baseline_reds: Collection[str] = (), index: ImportIndex | None = None, launched: Mapping[str, str] | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |
| `namespace` | `str` |  |  |
| `plan` | `ScopePlan` |  |  |
| `nodes` | `Sequence[tuple[str, str]]` |  |  |
| `unmapped` | `int` | `0` |  |
| `baseline_reds` | `Collection[str]` | `()` |  |
| `index` | `ImportIndex \| None` | `None` |  |
| `launched` | `Mapping[str, str] \| None` | `None` |  |

## Function `target_key`

sha256 of the sorted manifest.

`target_key(manifest: Mapping[str, str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manifest` | `Mapping[str, str]` |  |  |

Returns: `str`

## Function `target_keys`

Current key of every cacheable planned target. Take it before launching, for ``record_green``.

`target_keys(worktree: Path, plan: ScopePlan, *, index: ImportIndex | None = None) -> dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |
| `plan` | `ScopePlan` |  |  |
| `index` | `ImportIndex \| None` | `None` |  |

Returns: `dict[str, str]`

## Alias `worktree_git_dir`

Re-exported from [`parrot.flows.dev_loop.test_scope.context.worktree_git_dir`](API-Reference-parrot.flows.dev_loop.test_scope.context).
