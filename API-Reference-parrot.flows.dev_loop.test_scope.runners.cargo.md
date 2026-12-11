# parrot.flows.dev_loop.test_scope.runners.cargo

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/runners/cargo.py)

Cargo runner adapter: stable libtest text output (FEAT-709 M4). Stdlib only.

## Attribute `ADAPTER`

## Class `CargoAdapter`

Runner adapter for ``cargo test`` with stable libtest text output.

### Method `CargoAdapter.matches`

Return True for ``cargo test ...`` argv.

`matches(argv: Sequence[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |

Returns: `bool`

### Method `CargoAdapter.operands`

Positional filters after ``test`` and before ``--``, skipping ``-p/--package <crate>``.

`operands(argv: Sequence[str]) -> list[str] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |

Returns: `list[str] | None`

### Method `CargoAdapter.is_broad`

A crate is the unit; never broad.

`is_broad(argv: Sequence[str], *, worktree: Path | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |
| `worktree` | `Path \| None` |  |  |

Returns: `bool`

### Method `CargoAdapter.mirror_targets`

No file mapping for Rust in v1.

`mirror_targets(changed: Sequence[str], *, worktree: Path, settings: Mapping[str, str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `changed` | `Sequence[str]` |  |  |
| `worktree` | `Path` |  |  |
| `settings` | `Mapping[str, str]` |  |  |

Returns: `list[str]`

### Method `CargoAdapter.distribution_of`

The configured crate owns every target.

`distribution_of(target: str, *, settings: Mapping[str, str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  |  |
| `settings` | `Mapping[str, str]` |  |  |

Returns: `str`

### Method `CargoAdapter.invocation`

Build the ``cargo test -p <crate> [filters] -- --test-threads=1`` invocation.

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

### Method `CargoAdapter.parse_report`

Parse stdout libtest text.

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

### Method `CargoAdapter.validate_settings`

``crate`` is required; a path-like crate must contain a ``Cargo.toml``.

`validate_settings(settings: Mapping[str, str], *, worktree: Path) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `settings` | `Mapping[str, str]` |  |  |
| `worktree` | `Path` |  |  |

Returns: `list[str]`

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

## Function `parse_libtest`

libtest text ⇒ RunReport. Non-zero exit with no result lines ⇒ status "unavailable".

`parse_libtest(stdout: str, *, crate: str, exit_code: int, suite: str, duration_s: float, timed_out: bool) -> RunReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `stdout` | `str` |  | Captured ``cargo test`` stdout. |
| `crate` | `str` |  | Crate name used in node ids (``cargo:<crate>::<name>``). |
| `exit_code` | `int` |  | Process exit code. |
| `suite` | `str` |  | Suite label for the report. |
| `duration_s` | `float` |  | Wall-clock duration. |
| `timed_out` | `bool` |  | Whether the run hit its timeout. |

Returns: `RunReport` — The normalized RunReport.
