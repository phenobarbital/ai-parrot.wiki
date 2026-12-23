# parrot.sdd.scripts.task_complexity

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/sdd/scripts/task_complexity.py)

Report how many pending tasks of a per-spec index would route to a strong seat, and why (FEAT-1040).

## Function `assess_index`

Assess every pending task of a per-spec index with the default policy.

`assess_index(root: Path, index_path: Path) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |
| `index_path` | `Path` |  | Per-spec index, absolute or relative to `root`. |

Returns: `Dict[str, Any]` — `tasks`, `strong`, `measured` and `strong_pct`. A task that cannot be evaluated yet is `unmeasured` with its error and is left out of the percentage.

Raises:

- `ValueError` — The index or a task path is outside `root`, or the index is malformed.
- `OSError` — The index cannot be read.

## Function `main`

CLI entry point: 0 for a report (even above the limit), 2 for a missing or invalid index.

`main(argv: Optional[List[str]] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Optional[List[str]]` | `None` |  |

Returns: `int`
