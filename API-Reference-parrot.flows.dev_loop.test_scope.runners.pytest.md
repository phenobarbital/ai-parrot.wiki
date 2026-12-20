# parrot.flows.dev_loop.test_scope.runners.pytest

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/runners/pytest.py)

Pytest runner adapter (FEAT-709 M3). Stdlib only.

## Attribute `ADAPTER`

## Alias `EXCERPT_MAX_LINES`

Re-exported from [`parrot.flows.dev_loop.test_scope.runners.base.EXCERPT_MAX_LINES`](API-Reference-parrot.flows.dev_loop.test_scope.runners.base).

## Alias `Invocation`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.Invocation`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Attribute `PYTEST_NO_TESTS_EXIT`

Type: `int`

## Class `PytestAdapter`

Build and parse scoped pytest invocations using existing planner helpers.

### Method `PytestAdapter.matches`

Return whether normalized argv names pytest.

`matches(argv: Sequence[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |

Returns: `bool`

### Method `PytestAdapter.operands`

Return pytest path operands, if argv is a pytest command.

`operands(argv: Sequence[str]) -> list[str] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |

Returns: `list[str] | None`

### Method `PytestAdapter.is_broad`

Return whether pytest would run an unbounded test suite.

`is_broad(argv: Sequence[str], *, worktree: Path | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |
| `worktree` | `Path \| None` |  |  |

Returns: `bool`

### Method `PytestAdapter.mirror_targets`

Return pytest files mirrored from the changed paths.

`mirror_targets(changed: Sequence[str], *, worktree: Path, settings: Mapping[str, str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `changed` | `Sequence[str]` |  |  |
| `worktree` | `Path` |  |  |
| `settings` | `Mapping[str, str]` |  |  |

Returns: `list[str]`

### Method `PytestAdapter.distribution_of`

Return the distribution owning a pytest target.

`distribution_of(target: str, *, settings: Mapping[str, str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  |  |
| `settings` | `Mapping[str, str]` |  |  |

Returns: `str`

### Method `PytestAdapter.invocation`

Build a byte-identical pytest invocation with runner metadata.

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

### Method `PytestAdapter.parse_report`

Parse a pytest JUnit report or return a missing-report outcome.

pytest exits 5 when it collects nothing (typically every target was deselected by the
marker expression). That run carries no signal either way, so it is reported as
``status="no_tests"`` instead of ``failed`` (issue:8c423c5612c2); a run that did execute
tests keeps its normal status whatever the exit code.
A non-zero run without a failing node retains a bounded output excerpt in ``diagnostic``.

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

### Method `PytestAdapter.validate_settings`

Return diagnostics for settings pytest does not understand.

`validate_settings(settings: Mapping[str, str], *, worktree: Path) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `settings` | `Mapping[str, str]` |  |  |
| `worktree` | `Path` |  |  |

Returns: `list[str]`

## Attribute `RUNNER_OUTPUT_MAX_CHARS`

Type: `int`

## Attribute `RUNNER_OUTPUT_STDOUT_LINES`

Type: `int`

## Alias `RunReport`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.RunReport`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Alias `ScopePolicy`

Re-exported from [`parrot.flows.dev_loop.test_scope.policy.ScopePolicy`](API-Reference-parrot.flows.dev_loop.test_scope.policy).

## Alias `TIERS`

Re-exported from [`parrot.flows.dev_loop.test_scope.policy.TIERS`](API-Reference-parrot.flows.dev_loop.test_scope.policy).

## Alias `TestTarget`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.TestTarget`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Alias `distribution_of`

Re-exported from [`parrot.flows.dev_loop.test_scope.mirror.distribution_of`](API-Reference-parrot.flows.dev_loop.test_scope.mirror).

## Alias `is_broad_pytest`

Re-exported from [`parrot.flows.dev_loop.test_scope.contract.is_broad_pytest`](API-Reference-parrot.flows.dev_loop.test_scope.contract).

## Alias `parse_junit_report`

Re-exported from [`parrot.flows.dev_loop.test_scope.report.parse_junit_report`](API-Reference-parrot.flows.dev_loop.test_scope.report).

## Alias `pytest_file_targets`

Re-exported from [`parrot.flows.dev_loop.test_scope.mirror.pytest_file_targets`](API-Reference-parrot.flows.dev_loop.test_scope.mirror).

## Function `runner_output_excerpt`

Return a bounded excerpt of a runner's output: the stderr tail, then the stdout tail.

pytest prints ``INTERNALERROR>`` traces and its final summary line on stdout, and plugin or interpreter errors
on stderr, so both are kept. Empty streams are skipped.

`runner_output_excerpt(stdout: str, stderr: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `stdout` | `str` |  | The runner's standard output. |
| `stderr` | `str` |  | The runner's standard error. |

Returns: `str` — At most ``EXCERPT_MAX_LINES`` stderr lines plus ``RUNNER_OUTPUT_STDOUT_LINES`` stdout lines, capped at ``RUNNER_OUTPUT_MAX_CHARS`` characters; ``""`` when both streams are empty.
