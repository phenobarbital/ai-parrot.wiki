# parrot.flows.dev_loop.sdd_coder.effort

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/effort.py)

Per-seat reasoning-effort resolution for sdd-coder attempts (pure, leaf module).

## Attribute `EFFORT_FIELD_BY_BACKEND`

Type: `Dict[str, str]`

## Attribute `EffortSource`

## Attribute `NATIVE_AGENT_EFFORTS`

Type: `Tuple[str, ...]`

## Alias `RosterSeat`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.models.RosterSeat`](API-Reference-parrot.flows.dev_loop.sdd_coder.models).

## Alias `StrongModelIdentity`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.complexity_models.StrongModelIdentity`](API-Reference-parrot.flows.dev_loop.sdd_coder.complexity_models).

## Function `apply_effort_to_profile`

Write ``effort`` into the backend-specific field of a dispatch profile.

``model_copy`` does not validate, so the value is checked against the field annotation here.

`apply_effort_to_profile(profile: BaseModel, backend: str, effort: Optional[str], *, seat_label: str, logger: logging.Logger) -> BaseModel`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `profile` | `BaseModel` |  | The dispatch profile built for the backend. |
| `backend` | `str` |  | The seat backend name. |
| `effort` | `Optional[str]` |  | Effort to apply, or ``None`` for no change. |
| `seat_label` | `str` |  | Seat label, for log messages. |
| `logger` | `logging.Logger` |  | Logger used for skip warnings. |

Returns: `BaseModel` — The same profile when nothing is applied, otherwise an updated copy.

## Function `resolve_native_effort`

Resolve the `Agent` tool effort for a native seat's attempt.

Same precedence as :func:`resolve_seat_effort`; a value the `Agent` tool does not accept
(``none``, ``minimal``) is skipped with a WARNING instead of being handed to the orchestrator.

`resolve_native_effort(seat: RosterSeat, classification: Optional[str], strong_models: Sequence[StrongModelIdentity], *, logger: logging.Logger) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `seat` | `RosterSeat` |  | The native roster seat running the attempt. |
| `classification` | `Optional[str]` |  | Complexity classification of the task, if assessed. |
| `strong_models` | `Sequence[StrongModelIdentity]` |  | Strong-model identities of the complexity policy. |
| `logger` | `logging.Logger` |  | Logger used for the skip warning. |

Returns: `Optional[str]` — The effort to pass to the `Agent` tool, or ``None`` to leave the session default.

## Function `resolve_seat_effort`

Resolve the effort for one attempt.

Precedence: a matching strong model's effort (complex/unknown tasks only), then the
seat's own effort, then ``None``.

`resolve_seat_effort(seat: RosterSeat, classification: Optional[str], strong_models: Sequence[StrongModelIdentity]) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `seat` | `RosterSeat` |  | The roster seat running the attempt. |
| `classification` | `Optional[str]` |  | Complexity classification of the task, if assessed. |
| `strong_models` | `Sequence[StrongModelIdentity]` |  | Strong-model identities of the complexity policy. |

Returns: `Optional[str]` — The effort value or ``None``.

## Function `resolve_seat_effort_with_source`

Resolve the effort for one attempt and where it came from.

`resolve_seat_effort_with_source(seat: RosterSeat, classification: Optional[str], strong_models: Sequence[StrongModelIdentity]) -> Tuple[Optional[str], Optional[EffortSource]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `seat` | `RosterSeat` |  | The roster seat running the attempt. |
| `classification` | `Optional[str]` |  | Complexity classification of the task, if assessed. |
| `strong_models` | `Sequence[StrongModelIdentity]` |  | Strong-model identities of the complexity policy. |

Returns: `Tuple[Optional[str], Optional[EffortSource]]` — ``(effort, source)``; ``(None, None)`` when nothing is configured.
