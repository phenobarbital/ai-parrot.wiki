# parrot.flows.dev_loop.test_scope.baseline

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/baseline.py)

Baseline-aware verdict: classify branch failures against origin/<base_branch> (FEAT-699, spec §3 M5).

Only failed node ids are re-run, inside a temporary private checkout of the base ref (no Git metadata written) with the compiled
extensions copied from the main checkout. Anything that cannot be proven is ``unknown`` — a failure.

## Attribute `BASELINE_MARKER`

## Class `BaselineUnavailable`

The base ref cannot be checked out into a runnable tree.

## Alias `BaselineVerdict`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.BaselineVerdict`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Alias `PythonLayout`

Re-exported from [`parrot.flows.dev_loop.test_scope.layout.PythonLayout`](API-Reference-parrot.flows.dev_loop.test_scope.layout).

## Function `classify_failures`

Run ONLY ``failed_nodeids`` on the baseline; one verdict per input node id, input order kept.

`classify_failures(*, worktree: Path, base_ref: str, failed_nodeids: Sequence[str], timeout_s: int, scratch: Path | None = None, runner_of: Mapping[str, str] | None = None) -> tuple[BaselineVerdict, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |
| `base_ref` | `str` |  |  |
| `failed_nodeids` | `Sequence[str]` |  |  |
| `timeout_s` | `int` |  |  |
| `scratch` | `Path \| None` | `None` |  |
| `runner_of` | `Mapping[str, str] \| None` | `None` |  |

Returns: `tuple[BaselineVerdict, ...]`

## Alias `distribution_of`

Re-exported from [`parrot.flows.dev_loop.test_scope.mirror.distribution_of`](API-Reference-parrot.flows.dev_loop.test_scope.mirror).

## Function `gate_failed`

True when any verdict is ``new_red`` or ``unknown``.

`gate_failed(verdicts: Sequence[BaselineVerdict]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `verdicts` | `Sequence[BaselineVerdict]` |  |  |

Returns: `bool`

## Attribute `logger`

## Alias `parse_junit`

Re-exported from [`parrot.flows.dev_loop.test_scope.report.parse_junit`](API-Reference-parrot.flows.dev_loop.test_scope.report).

## Function `prepare_baseline_checkout`

Runnable copy of ``base_ref`` + compiled ``.so`` copies. Raises BaselineUnavailable.

The directory is unique per call (``baseline-<sha12>-<random>``), so concurrent runs never share or
delete each other's checkout, and it records the resolved commit in ``BASELINE_MARKER``. No Git
administration data is written (see ``_materialize_commit``), so it works under both the native and
the legacy sandbox, and an interrupted run leaves no registration behind to prune.

`prepare_baseline_checkout(*, worktree: Path, base_ref: str, scratch: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |
| `base_ref` | `str` |  |  |
| `scratch` | `Path` |  |  |

Returns: `Path`

## Function `remove_baseline_checkout`

Best-effort removal of a checkout created by ``prepare_baseline_checkout``; never raises.

Only a directory carrying ``BASELINE_MARKER`` (or a legacy registered ``baseline-*`` worktree) is
removed, so a wrong path can never delete unrelated data.

`remove_baseline_checkout(worktree: Path, path: Path) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |
| `path` | `Path` |  |  |

## Function `summarize`

Count verdicts per status (only statuses that occur).

`summarize(verdicts: Sequence[BaselineVerdict]) -> dict[str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `verdicts` | `Sequence[BaselineVerdict]` |  |  |

Returns: `dict[str, int]`
