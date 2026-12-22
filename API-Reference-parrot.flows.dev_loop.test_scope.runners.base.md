# parrot.flows.dev_loop.test_scope.runners.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/runners/base.py)

Runner adapter protocol and launcher normalisation (FEAT-709 M1). Stdlib only.

## Attribute `DEFAULT_TIMEOUTS`

Type: `Mapping[str, int]`

## Attribute `EXCERPT_MAX_LINES`

Type: `int`

## Alias `Invocation`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.Invocation`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Attribute `LAUNCHER_PREFIXES`

Type: `tuple[tuple[str, ...], ...]`

## Alias `RunReport`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.RunReport`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Class `RunnerAdapter`

One test runner. Implementations are stateless; settings arrive per call.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `str` |  |
| `binaries` | `tuple[str, ...]` |  |
| `default_tiers` | `frozenset[str]` |  |
| `report_format` | `str` |  |

### Method `RunnerAdapter.matches`

`matches(argv: Sequence[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |

Returns: `bool`

### Method `RunnerAdapter.operands`

`operands(argv: Sequence[str]) -> list[str] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |

Returns: `list[str] | None`

### Method `RunnerAdapter.is_broad`

`is_broad(argv: Sequence[str], *, worktree: Path | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |
| `worktree` | `Path \| None` |  |  |

Returns: `bool`

### Method `RunnerAdapter.mirror_targets`

`mirror_targets(changed: Sequence[str], *, worktree: Path, settings: Mapping[str, str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `changed` | `Sequence[str]` |  |  |
| `worktree` | `Path` |  |  |
| `settings` | `Mapping[str, str]` |  |  |

Returns: `list[str]`

### Method `RunnerAdapter.distribution_of`

`distribution_of(target: str, *, settings: Mapping[str, str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  |  |
| `settings` | `Mapping[str, str]` |  |  |

Returns: `str`

### Method `RunnerAdapter.invocation`

`invocation(targets: Sequence[TestTarget], *, distribution: str, worktree: Path, settings: Mapping[str, str], policy: ScopePolicy, report_path: str) -> Invocation`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `targets` | `Sequence[TestTarget]` |  |  |
| `distribution` | `str` |  |  |
| `worktree` | `Path` |  |  |
| `settings` | `Mapping[str, str]` |  |  |
| `policy` | `ScopePolicy` |  |  |
| `report_path` | `str` |  |  |

Returns: `Invocation`

### Method `RunnerAdapter.parse_report`

`parse_report(*, report_path: Path | None, exit_code: int, stdout: str, stderr: str, duration_s: float, timed_out: bool, suite: str) -> RunReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report_path` | `Path \| None` |  |  |
| `exit_code` | `int` |  |  |
| `stdout` | `str` |  |  |
| `stderr` | `str` |  |  |
| `duration_s` | `float` |  |  |
| `timed_out` | `bool` |  |  |
| `suite` | `str` |  |  |

Returns: `RunReport`

### Method `RunnerAdapter.validate_settings`

`validate_settings(settings: Mapping[str, str], *, worktree: Path) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `settings` | `Mapping[str, str]` |  |  |
| `worktree` | `Path` |  |  |

Returns: `list[str]`

## Alias `ScopePolicy`

Re-exported from [`parrot.flows.dev_loop.test_scope.policy.ScopePolicy`](API-Reference-parrot.flows.dev_loop.test_scope.policy).

## Alias `TestTarget`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.TestTarget`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Function `normalize_launcher_argv`

Strip env assignments and known launcher chains; return the runner-headed argv.

`pnpm test` / `pnpm run test` — and the `npm` / `yarn` equivalents — map to `vitest run` only when
``pnpm_test_is_vitest`` (the vitest runner's ``test_script`` setting).
An unknown or ambiguous chain is returned unchanged (callers then match nothing).

`normalize_launcher_argv(argv: Sequence[str], *, pnpm_test_is_vitest: bool = True) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |
| `pnpm_test_is_vitest` | `bool` | `True` |  |

Returns: `list[str]`

## Alias `strip_env_prefix`

Re-exported from [`parrot.flows.dev_loop.test_scope.contract.strip_env_prefix`](API-Reference-parrot.flows.dev_loop.test_scope.contract).
