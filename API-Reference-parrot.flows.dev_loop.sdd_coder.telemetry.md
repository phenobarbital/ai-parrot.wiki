# parrot.flows.dev_loop.sdd_coder.telemetry

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/telemetry.py)

Durable per-attempt token telemetry for sdd-coder (FEAT-554).

Two append-only JSONL line kinds per attempt, joined on `attempt_uid`:
an `attempt` row written when the attempt returns, and one or more `outcome`
rows written as the attempt's fate is decided. Rows carry counters, ids and
timings ONLY — never prompt text, tool arguments or exception messages
(spec §10 R5).

## Alias `AttemptRecord`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.AttemptRecord`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Class `AttemptUsageRow`

The `attempt` JSONL line. See spec §2 Data Models for the field list.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['attempt']` | `'attempt'` |  |
| `ts` | `str` |  |  |
| `attempt_uid` | `str` |  |  |
| `job_id` | `str` |  |  |
| `feature_id` | `str` |  |  |
| `task_id` | `str` |  |  |
| `attempt` | `int` |  |  |
| `seat_label` | `str` |  |  |
| `backend` | `str` |  |  |
| `configured_model` | `str` |  |  |
| `resolved_model` | `str` |  |  |
| `duration_s` | `Optional[float]` | `None` |  |
| `turns` | `int` | `0` |  |
| `terminal` | `str` |  |  |
| `error_class` | `str` |  |  |
| `declared_files` | `Optional[int]` | `None` |  |
| `declared_files_known` | `bool` | `False` |  |
| `provider_input_tokens` | `Optional[int]` | `None` |  |
| `provider_output_tokens` | `Optional[int]` | `None` |  |
| `ledger_input_tokens` | `Optional[int]` | `None` |  |
| `ledger_output_tokens` | `Optional[int]` | `None` |  |
| `ledger_settled_estimate_input_tokens` | `Optional[int]` | `None` |  |
| `ledger_released_estimate_tokens` | `Optional[int]` | `None` |  |
| `ledger_uncertain_tokens` | `Optional[int]` | `None` |  |
| `ledger_overrun_tokens` | `Optional[int]` | `None` |  |
| `ledger_counting_methods` | `List[str]` |  |  |
| `ledger_accounting_complete` | `Optional[bool]` | `None` |  |
| `enforcement` | `str` |  |  |
| `turns_with_unknown_usage` | `int` | `0` |  |
| `calibration_eligible` | `bool` | `False` |  |
| `turn_series` | `List[Tuple[int, Optional[int], Optional[int]]]` |  |  |
| `execution_id` | `str` |  | FEAT-559: the execution this attempt ran under. Empty for historical records. |
| `total_cost_usd` | `Optional[float]` | `None` |  |
| `cost_source` | `str` |  |  |
| `cost_coverage` | `str` |  |  |
| `routing_band` | `Literal['trivial', 'cheap_eligible', 'plain_only'] \| None` | `None` |  |
| `classification` | `Literal['standard', 'complex', 'unknown'] \| None` | `None` |  |
| `total_points` | `int \| None` | `None` |  |
| `component_points` | `dict[str, Annotated[int, Field(ge=0, le=2)]] \| None` | `None` |  |
| `seat_tier` | `Literal['cheap', 'plain', 'strong'] \| None` | `None` |  |
| `dispatch_ordinal` | `int \| None` | `None` |  |
| `escalated_from` | `str` |  |  |

## Class `CoderTelemetrySink`

One append-only JSONL file per feature under a validated root.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `str \| Path` |  |  |
| `enabled` | `bool` | `True` |  |

### Method `CoderTelemetrySink.write_attempt`

Append one `attempt` row. Never raises.

`write_attempt(row: AttemptUsageRow) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `row` | `AttemptUsageRow` |  |  |

### Method `CoderTelemetrySink.write_outcome`

Append one `outcome` row. Never raises.

`write_outcome(row: OutcomeRow) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `row` | `OutcomeRow` |  |  |

## Attribute `MAX_LINE_BYTES`

Upper bound for one serialized row, checked at write time.

Measured worst case with every string field at `max_length` and a full
101-turn series: ~3.6 KB (probe, 2026-09-12 —
artifacts/logs/feat554-row-size-probe-20260912.md). NOT a PIPE_BUF
requirement: 4096 governs pipes, not regular files, and POSIX makes an
`O_APPEND` write to a regular file atomic against other appenders at any
size. The budget keeps each row one bounded syscall and fails loudly if a
row ever grows unexpectedly.

Type: `int`

## Class `OutcomeRow`

The `outcome` JSONL line. Several per `attempt_uid` are expected.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['outcome']` | `'outcome'` |  |
| `ts` | `str` |  |  |
| `attempt_uid` | `str` |  |  |
| `job_id` | `str` |  |  |
| `feature_id` | `str` |  |  |
| `task_id` | `str` |  |  |
| `attempt` | `int` |  |  |
| `event_seq` | `int` |  |  |
| `outcome` | `str` |  |  |
| `conflict_file_count` | `int` | `0` |  |
| `unexpected_file_count` | `int` | `0` |  |
| `execution_id` | `str` |  | FEAT-559: the execution this outcome belongs to. Empty for historical records. |

## Alias `UsageRecord`

Re-exported from [`parrot.observability.recorders.models.UsageRecord`](API-Reference-parrot.observability.recorders.models).

## Function `build_attempt_row`

Project an AttemptRecord onto a row by EXPLICIT ALLOWLIST.

`task_id` is a required parameter, not sourced from `record` — unlike
`feature_id`/`job_id`, `AttemptRecord` has no `task_id` field, and
`AttemptUsageRow.task_id` is a required (non-defaulted) key field used
for per-task correlation in the analysis. The caller (the engine, which
always has the owning `PlannedTask` in scope) must supply it explicitly.

Never a `model_dump()`: `AttemptRecord.error` holds the full exception
string (verified: engine.py:583) and a field added to that model later must
not leak into the dataset by default (spec §10 R5, AC-7). Only
`error_class` crosses over.

Sets `calibration_eligible` = ledger accounting complete AND no turn
reported unknown usage — the one place that rule lives.

`build_attempt_row(record: AttemptRecord, *, feature_id: str, job_id: str, task_id: str, declared_files: Optional[int], spec_rows: 'Optional[List[UsageRecord]]' = None) -> AttemptUsageRow`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `AttemptRecord` |  |  |
| `feature_id` | `str` |  |  |
| `job_id` | `str` |  |  |
| `task_id` | `str` |  |  |
| `declared_files` | `Optional[int]` |  |  |
| `spec_rows` | `'Optional[List[UsageRecord]]'` | `None` |  |

Returns: `AttemptUsageRow`

## Function `feature_file_name`

Return `<feature_id>.jsonl`, or raise ValueError on an unsafe id.

`feature_id` comes from a per-spec index header with no filename validator,
so it is untrusted input to a path join (design research S6).

`feature_file_name(feature_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feature_id` | `str` |  |  |

Returns: `str`

## Attribute `logger`

## Function `measurement_projection`

Map one attempt row onto the report vocabulary (FEAT-966 G4).

Keys: wall_clock_s, input_tokens, output_tokens, cost_usd, cost_source, cost_coverage, backend,
configured_model, resolved_model, turns, outcome. Absent values stay ``None``; nothing becomes ``0``.

`measurement_projection(row: AttemptUsageRow) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `row` | `AttemptUsageRow` |  | The persisted attempt row. |

Returns: `Dict[str, Any]` — A JSON-serialisable dict for the MCP and live reports.

## Function `read_attempt_usage`

Read one unambiguous typed attempt row from a feature telemetry file.

The caller runs this blocking, streaming lookup through ``asyncio.to_thread``.
Duplicate identical rows are tolerated. A bad row (torn, oversized, invalid,
conflicting or of another feature) fails closed only when it concerns
*attempt_uid*; unrelated damage does not disable the lookup.

`read_attempt_usage(root: str | Path, feature_id: str, attempt_uid: str) -> AttemptUsageRow | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `str \| Path` |  | Durable telemetry root. |
| `feature_id` | `str` |  | Feature whose telemetry file is read. |
| `attempt_uid` | `str` |  | Attempt to look up. |

Returns: `AttemptUsageRow | None` — The matching row, or ``None`` when the file or the attempt is absent.

Raises:

- `ValueError` — *attempt_uid* is invalid, or a row concerning it cannot be trusted.

## Function `resolve_durable_root`

Resolve and validate the telemetry root, or raise ValueError.

An explicit absolute *configured* path wins. Otherwise the main checkout is
derived from `git rev-parse --path-format=absolute --git-common-dir`, which
points at the MAIN repository's `.git` even when called inside a linked
worktree. A root that resolves under *worktree_base_path* is REFUSED: the
dataset must outlive `git worktree remove`, and `conf.BASE_DIR` cannot be
trusted to avoid it (spec §10 R7).

`resolve_durable_root(configured: Optional[str], *, worktree_base_path: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `configured` | `Optional[str]` |  |  |
| `worktree_base_path` | `str` |  |  |

Returns: `Path`

## Function `resolve_main_checkout`

Return the main checkout root, also when the caller sits inside a linked worktree.

Git is asked from *worktree_base_path* first, NOT only from the process cwd: importing
navconfig does `os.chdir(BASE_DIR)`, so an MCP server launched from another repo's venv
(querysource served by ai-parrot's `parrot`) has its cwd moved to the venv's project and
would resolve that repo's files under the wrong checkout -- where FEAT ids collide.

`resolve_main_checkout(worktree_base_path: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree_base_path` | `str` |  |  |

Returns: `Path`

Raises:

- `ValueError` — neither anchor is inside a git checkout.
