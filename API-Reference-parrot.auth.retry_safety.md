# parrot.auth.retry_safety

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/auth/retry_safety.py)

Turn-local evidence that no tool body began, for server-authored ``retry_safe`` (FEAT-777 M4).

## Class `TurnExecutionTracker`

Counts dispatches and how each one ended before/after the tool body.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dispatches` | `int` | `0` |  |
| `bodies_started` | `int` | `0` |  |
| `pre_body_auth_failures` | `int` | `0` |  |
| `incomplete_reasons` | `List[str]` | `list()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dispatches` | `int` | `0` |  |
| `bodies_started` | `int` | `0` |  |
| `pre_body_auth_failures` | `int` | `0` |  |
| `incomplete_reasons` | `List[str]` | `field(default_factory=list)` |  |

### Method `TurnExecutionTracker.mark_dispatch`

A ToolManager dispatch reached the execution boundary.

`mark_dispatch() -> None`

### Method `TurnExecutionTracker.mark_body_started`

A tool body (function, executor or ``_execute``) is about to run — permanently unsafe.

`mark_body_started() -> None`

### Method `TurnExecutionTracker.mark_pre_body_auth_failure`

The credential gate refused before the body ran.

`mark_pre_body_auth_failure() -> None`

### Method `TurnExecutionTracker.mark_incomplete`

Evidence is not trustworthy (cancellation, unknown path, delegation).

`mark_incomplete(reason: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reason` | `str` |  |  |

### Method `TurnExecutionTracker.retry_safe`

True only for one outstanding auth requirement with every dispatch explained as a pre-body auth failure.

`retry_safe(*, auth_requirements: int, reported_tool_calls: int) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `auth_requirements` | `int` |  |  |
| `reported_tool_calls` | `int` |  |  |

Returns: `bool`

## Function `current_turn_tracker`

Return the tracker bound to this turn, or ``None`` outside a tracked turn.

`current_turn_tracker() -> Optional[TurnExecutionTracker]`

Returns: `Optional[TurnExecutionTracker]`

## Function `track_turn`

Bind a fresh tracker for one chat turn; always reset.

`track_turn() -> Iterator[TurnExecutionTracker]`

Returns: `Iterator[TurnExecutionTracker]`
