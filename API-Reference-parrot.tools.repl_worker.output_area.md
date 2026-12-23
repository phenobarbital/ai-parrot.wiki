# parrot.tools.repl_worker.output_area

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/tools/repl_worker/output_area.py)

Private, per-worker report directories under ``static_dir/reports/repl_sessions`` (FEAT-1066).

Both the turn-scope tool (one directory per instance) and the agent-scope registry (one directory per pool
generation) create their areas here, so the location, the permissions and the exclusivity stay the same.

## Function `create_output_area`

Create the exclusive, owner-only output area ``name`` under ``static_dir``.

`create_output_area(static_dir: Path, name: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `static_dir` | `Path` |  | The served static root. |
| `name` | `str` |  | A single path component, unique per owner. |

Returns: `Path` — The newly created, resolved directory.

Raises:

- `ValueError` — The area would leave ``static_dir``.
- `OSError` — The directory cannot be created, or already exists.

## Attribute `logger`

## Function `output_parent`

Return the resolved parent of every private output area under ``static_dir``.

`output_parent(static_dir: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `static_dir` | `Path` |  |  |

Returns: `Path`

## Function `sweep_expired_areas`

Delete tool-instance areas not used for ``retention_days``, together with the reports inside them.

An area's age is its directory modification time, which its owner refreshes on every worker use.
Symlinks and directories that do not carry a tool-instance name are left alone.

`sweep_expired_areas(static_dir: Path, retention_days: int) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `static_dir` | `Path` |  | The served static root. |
| `retention_days` | `int` |  | Age in days after which an area expires; ``0`` or less keeps everything. |

Returns: `int` — The number of areas removed.
