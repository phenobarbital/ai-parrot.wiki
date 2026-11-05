# parrot.flows.dev_loop.test_scope.runners.vitest

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/runners/vitest.py)

Vitest runner adapter (FEAT-709 M4). Stdlib only.

## Attribute `ADAPTER`

## Alias `Invocation`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.Invocation`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Alias `RunReport`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.RunReport`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Alias `ScopePolicy`

Re-exported from [`parrot.flows.dev_loop.test_scope.policy.ScopePolicy`](API-Reference-parrot.flows.dev_loop.test_scope.policy).

## Alias `TIERS`

Re-exported from [`parrot.flows.dev_loop.test_scope.policy.TIERS`](API-Reference-parrot.flows.dev_loop.test_scope.policy).

## Alias `TestTarget`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.TestTarget`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Class `VitestAdapter`

Build scoped Vitest invocations and normalize their JUnit reports.

### Method `VitestAdapter.matches`

Return whether normalized ``argv`` names Vitest.

`matches(argv: Sequence[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |

Returns: `bool`

### Method `VitestAdapter.operands`

Return positional operands after the optional ``run`` command.

`operands(argv: Sequence[str]) -> list[str] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |

Returns: `list[str] | None`

### Method `VitestAdapter.is_broad`

Return whether a Vitest command has no file operand.

`is_broad(argv: Sequence[str], *, worktree: Path | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |
| `worktree` | `Path \| None` |  |  |

Returns: `bool`

### Method `VitestAdapter.mirror_targets`

Return existing sibling Vitest files for changed UI source files.

`mirror_targets(changed: Sequence[str], *, worktree: Path, settings: Mapping[str, str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `changed` | `Sequence[str]` |  |  |
| `worktree` | `Path` |  |  |
| `settings` | `Mapping[str, str]` |  |  |

Returns: `list[str]`

### Method `VitestAdapter.distribution_of`

Return the configured distribution name for a Vitest target.

`distribution_of(target: str, *, settings: Mapping[str, str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  |  |
| `settings` | `Mapping[str, str]` |  |  |

Returns: `str`

### Method `VitestAdapter.invocation`

Build the deterministic scoped Vitest invocation.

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

### Method `VitestAdapter.parse_report`

Parse a Vitest JUnit report, failing red when no report is available.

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

### Method `VitestAdapter.validate_settings`

Validate that the configured UI directory contains ``package.json``.

`validate_settings(settings: Mapping[str, str], *, worktree: Path) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `settings` | `Mapping[str, str]` |  |  |
| `worktree` | `Path` |  |  |

Returns: `list[str]`

## Alias `parse_junit_report`

Re-exported from [`parrot.flows.dev_loop.test_scope.report.parse_junit_report`](API-Reference-parrot.flows.dev_loop.test_scope.report).
