# parrot.flows.dev_loop.test_scope.runners.parrot_e2e

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/runners/parrot_e2e.py)

parrot-e2e runner adapter: reads e2e-verdict.json, never imports parrot.e2e (FEAT-709 M4). Stdlib only.

## Attribute `ADAPTER`

## Alias `Invocation`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.Invocation`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Class `ParrotE2EAdapter`

Adapter for ``parrot e2e run`` reading ``e2e-verdict.json`` from disk.

### Method `ParrotE2EAdapter.matches`

Return True for ``parrot e2e run|verify`` argv.

`matches(argv: Sequence[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |

Returns: `bool`

### Method `ParrotE2EAdapter.operands`

Return the declared plan as the single operand of a matching argv, None otherwise.

A ``parrot e2e run --plan <path>`` Validation Command plans that path (issue:3ae0b2ae0ef4);
a matching argv without ``--plan`` has no operand and the selector reports it as dropped.

`operands(argv: Sequence[str]) -> list[str] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |

Returns: `list[str] | None`

### Method `ParrotE2EAdapter.is_broad`

E2E runs are never classed as broad.

`is_broad(argv: Sequence[str], *, worktree: Path | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |
| `worktree` | `Path \| None` |  |  |

Returns: `bool`

### Method `ParrotE2EAdapter.mirror_targets`

E2E has no mirror targets.

`mirror_targets(changed: Sequence[str], *, worktree: Path, settings: Mapping[str, str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `changed` | `Sequence[str]` |  |  |
| `worktree` | `Path` |  |  |
| `settings` | `Mapping[str, str]` |  |  |

Returns: `list[str]`

### Method `ParrotE2EAdapter.distribution_of`

Name the distribution after the plan's parent directory (the target when given, else the setting).

`distribution_of(target: str, *, settings: Mapping[str, str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  |  |
| `settings` | `Mapping[str, str]` |  |  |

Returns: `str`

### Method `ParrotE2EAdapter.invocation`

Build the ``parrot e2e run`` invocation.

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

### Method `ParrotE2EAdapter.parse_report`

Parse the verdict, falling back to the ``latest.json`` pointer when the file is absent.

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

### Method `ParrotE2EAdapter.validate_settings`

Return diagnostics: ``plan`` required and existing; the task tier is forbidden.

`validate_settings(settings: Mapping[str, str], *, worktree: Path) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `settings` | `Mapping[str, str]` |  |  |
| `worktree` | `Path` |  |  |

Returns: `list[str]`

## Alias `RunReport`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.RunReport`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Alias `ScopePolicy`

Re-exported from [`parrot.flows.dev_loop.test_scope.policy.ScopePolicy`](API-Reference-parrot.flows.dev_loop.test_scope.policy).

## Alias `TestTarget`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.TestTarget`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Function `parse_e2e_verdict`

Parse an ``e2e-verdict.json`` into a RunReport.

`parse_e2e_verdict(path: Path | None, *, exit_code: int, suite: str, duration_s: float, timed_out: bool) -> RunReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path \| None` |  | Verdict file, or None when none could be located. |
| `exit_code` | `int` |  | Exit code of the runner process. |
| `suite` | `str` |  | Suite name recorded on the report. |
| `duration_s` | `float` |  | Wall-clock duration of the run. |
| `timed_out` | `bool` |  | Whether the run hit its timeout. |

Returns: `RunReport` — The normalized report; a missing/unreadable file yields status ``no_report`` (or ``timed_out``), which callers treat as red.
