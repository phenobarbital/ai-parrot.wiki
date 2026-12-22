# parrot.observability.turn

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/observability/turn.py)

Per-turn performance summary (FEAT-1037).

One bounded recorder per logical turn, bound through a ContextVar. Records only numeric,
bounded fields — never prompts, payloads, identities or dataset names.

## Class `TurnPerformanceMetrics`

Validate the fixed fields in spec §2. Reject negative, nonfinite and unlisted values.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `boundary` | `Literal['direct', 'agent_talk']` |  |  |
| `streaming` | `bool` |  |  |
| `status` | `Literal['success', 'failed', 'paused', 'cancelled', 'closed']` |  |  |
| `coverage` | `Literal['complete', 'partial']` |  |  |
| `total_ms` | `float` |  |  |
| `scoped_setup_ms` | `float \| None` | `None` |  |
| `catalog_resolution_ms` | `float \| None` | `None` |  |
| `dataset_fetch_ms` | `float \| None` | `None` |  |
| `snapshot_wait_ms` | `float \| None` | `None` |  |
| `embedding_acquisition_ms` | `float \| None` | `None` |  |
| `llm_duration_ms` | `float \| None` | `None` |  |
| `tool_duration_ms` | `float \| None` | `None` |  |
| `first_chunk_ms` | `float \| None` | `None` |  |
| `llm_rounds` | `int \| None` | `None` |  |
| `tool_rounds` | `int \| None` | `None` |  |
| `provider_attempts` | `int \| None` | `None` |  |
| `retries` | `int \| None` | `None` |  |
| `auxiliary_calls` | `int \| None` | `None` |  |
| `repair_calls` | `int \| None` | `None` |  |
| `tool_dispatches` | `int \| None` | `None` |  |
| `tool_calls` | `int \| None` | `None` |  |
| `tool_failures` | `int \| None` | `None` |  |
| `dataset_cache_hits` | `int \| None` | `None` |  |
| `dataset_cache_misses` | `int \| None` | `None` |  |
| `embedding_model_reused` | `bool \| None` | `None` |  |

## Class `TurnPerformanceRecorder`

Aggregate only bounded labels and numeric values. Never store prompts, tool payloads or identity.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `boundary` | `str` |  |  |
| `streaming` | `bool` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `summary` | `TurnPerformanceMetrics \| None` |  |
| `finished` | `bool` | True once ``finish`` froze the summary. |

### Method `TurnPerformanceRecorder.mark_partial`

Flag lost or unknown observations (coverage becomes ``partial``).

`mark_partial() -> None`

### Method `TurnPerformanceRecorder.add`

Accept only known counters or milliseconds. Ignore late samples and flag invalid observations.

`add(field: str, value: int | float) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `field` | `str` |  |  |
| `value` | `int \| float` |  |  |

### Method `TurnPerformanceRecorder.mark_first_chunk`

Record the first nonempty user-visible output once, timed from this recorder's start.

``add`` keeps the first sample, so repeated calls are harmless no-ops and do not read the clock.

`mark_first_chunk() -> None`

### Method `TurnPerformanceRecorder.record_encoder`

Record a known acquisition once. Prefer a cold load over a hit if both occur.

`record_encoder(reused: bool | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reused` | `bool \| None` |  |  |

### Method `TurnPerformanceRecorder.finish`

Freeze once and return the same immutable terminal result on repeated close.

`finish(status: str) -> TurnPerformanceMetrics`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `str` |  |  |

Returns: `TurnPerformanceMetrics`

## Function `bind_turn_recorder`

Bind an existing recorder as current for the block, restoring the previous one in ``finally``.

Unlike :func:`capture_turn_performance`, this never creates or finishes a recorder. It is for
boundaries that already own a recorder (AgentTalk) but delegate work to code expecting to find
it through :func:`current_turn_recorder`.

`bind_turn_recorder(recorder: TurnPerformanceRecorder) -> Iterator[TurnPerformanceRecorder]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `recorder` | `TurnPerformanceRecorder` |  |  |

Returns: `Iterator[TurnPerformanceRecorder]`

## Function `capture_turn_performance`

Own or borrow the current measurement. Restore context on every exit and preserve the original error.

`capture_turn_performance(*, boundary: str = 'direct', streaming: bool = False) -> Iterator[TurnPerformanceRecorder]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `boundary` | `str` | `'direct'` |  |
| `streaming` | `bool` | `False` |  |

Returns: `Iterator[TurnPerformanceRecorder]`

## Function `current_turn_recorder`

Return the active, unfinished recorder or None (the disabled path costs one ContextVar read).

`current_turn_recorder() -> TurnPerformanceRecorder | None`

Returns: `TurnPerformanceRecorder | None`

## Attribute `logger`

## Function `server_timing_header`

Render measured, non-null durations as a Server-Timing value. Never include identifiers.

`server_timing_header(performance: TurnPerformanceMetrics) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `performance` | `TurnPerformanceMetrics` |  |  |

Returns: `str`
