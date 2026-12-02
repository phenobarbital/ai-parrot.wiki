# parrot.knowledge.wiki.ledger.coder_suspensions

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/coder_suspensions.py)

Durable, execution-scoped coder-model suspension history (FEAT-559 M1).

This is an operational-history plane, distinct from `coder_feedback.py`
(reviewer-confirmed code lessons) and `coder_reviews.py` (review/exposure
metrics). It records *why a model stopped being dispatched* -- dispatch
timeouts, provider/CLI failures, invalid deliveries, fidelity violations,
critical reviewed defects and failed smoke probes -- so a later worker
execution can exclude a recently-failed model before paying for another
known failure. Lint findings, engine autofixes, cancellations, host Git
failures and merge conflicts never enter this plane.

Deliberately independent of `parrot.flows.dev_loop.sdd_coder` imports: this
module is a ledger-side primitive that the execution-pool runtime (M2, a
separate task) builds on, not the other way around -- importing the pool
here would create a models/ledger import cycle.

## Attribute `CODER_SUSPENSION_CATEGORY`

## Class `CoderSuspensionStore`

Shared-repository operational history, separate from reviewed code feedback.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `log` | `LedgerLog` |  |  |

### Method `CoderSuspensionStore.from_root`

Resolve the same canonical ledger as `LedgerService`/`CoderFeedbackStore`.

`from_root(root: Path) -> 'CoderSuspensionStore'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `'CoderSuspensionStore'`

### Method `CoderSuspensionStore.record`

Append one durable, bounded incident; reject payloads that cannot fit.

Idempotent replay/retry of the *same* incident (same `suspension_id`)
is a caller-level (pool) concern via its own in-memory reservation --
this method always appends, and `recent()`/`for_execution()` dedupe by
keeping the first-observed occurrence for a given `suspension_id`.

`record(suspension: SuspensionRecord) -> SuspensionReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `suspension` | `SuspensionRecord` |  |  |

Returns: `SuspensionReceipt`

### Method `CoderSuspensionStore.recent`

Return all matching unexpired incidents, or raise if history is untrustworthy.

Never returns a partial/best-effort result on corruption: callers must
not treat a failed read as a clean history.

`recent(keys: list[ModelKey], now: datetime) -> list[SuspensionRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `keys` | `list[ModelKey]` |  |  |
| `now` | `datetime` |  |  |

Returns: `list[SuspensionRecord]`

### Method `CoderSuspensionStore.for_execution`

Return that execution's own incidents, regardless of cooldown expiry.

`for_execution(execution_id: str) -> list[SuspensionRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `execution_id` | `str` |  |  |

Returns: `list[SuspensionRecord]`

## Attribute `EvidenceRef`

## Attribute `Explanation`

## Alias `InsightRecordedPayload`

Re-exported from [`parrot.knowledge.wiki.ledger.events.InsightRecordedPayload`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `LedgerEvent`

Re-exported from [`parrot.knowledge.wiki.ledger.events.LedgerEvent`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `LedgerLog`

Re-exported from [`parrot.knowledge.wiki.ledger.log.LedgerLog`](API-Reference-parrot.knowledge.wiki.ledger.log).

## Alias `LedgerService`

Re-exported from [`parrot.knowledge.wiki.ledger.service.LedgerService`](API-Reference-parrot.knowledge.wiki.ledger.service).

## Class `ModelKey`

Exact, frozen model identity used for suspension matching.

Seat labels are display aliases; only `(backend, model)` identity is
ever compared. `backend="native"` identifies the native Haiku agent.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `str` |  |  |
| `model` | `str` |  |  |

## Class `SuspensionHistoryError`

Raised when suspension history cannot be trusted for an admission decision.

Distinct from an *empty* history: callers must never treat this as "no
suspensions" -- the spec requires refusing to probe under an invented
empty history when the durable log cannot be read strictly.

## Class `SuspensionPolicy`

Tunable cooldown/summary-budget policy; applies to future incidents only.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cooldown_seconds` | `int` | `1800` |  |
| `history_max_tokens` | `int` | `1200` |  |

## Attribute `SuspensionReason`

Why a model seat was suspended.

``dirty_delivery`` is RETIRED and must not be removed. FEAT-587 deleted its only
producer: ``.git`` is read-only to a sandboxed coder seat by design, so an
uncommitted-but-declared delivery is correct behaviour that the engine extracts
and commits itself (``_commit_declared_changes``, ed267c217) rather than charging
against the model.

The member stays because :meth:`CoderSuspensionStore._replay` is strict and
fail-closed: one stored record whose ``reason`` is absent from this Literal raises
:class:`SuspensionHistoryError` for the ENTIRE history, not just that row, and
callers must not treat a failed read as a clean history. The incident log is
append-only -- expiry filters records, it never deletes them -- and is gitignored,
so it is per-machine and cannot be migrated centrally. Historical
``dirty_delivery`` rows therefore cannot be waited out; dropping the member would
brick suspension history on every machine that ran a coder seat before ed267c217.

## Class `SuspensionReceipt`

Acknowledgement returned once a suspension is durably appended.

`pool_generation` defaults to 0 here: it is enriched by the execution
pool runtime (M2) with its own generation counter, never read as global
state by this ledger-only module.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `suspension_id` | `str` |  |  |
| `execution_id` | `str` |  |  |
| `blocked_keys` | `list[ModelKey]` |  |  |
| `persisted` | `bool` |  |  |
| `expires_at` | `datetime` |  |  |
| `pool_generation` | `int` | `0` |  |

## Class `SuspensionRecord`

One durable, execution-scoped suspension incident.

Identity is deterministic over `(execution_id, source, attempt_or_probe_uid,
reason)` -- a duplicate append/replay of the same incident is one occurrence,
never a new one and never a refreshed expiry. `occurred_at` is the moment
the terminal failure/suspension was *observed*, not when the attempt
started; `expires_at` is computed from that observation, immutable once
recorded.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_version` | `Literal[1]` | `1` |  |
| `suspension_id` | `str` | `''` |  |
| `execution_id` | `str` |  |  |
| `feature_id` | `str` |  |  |
| `task_id` | `str \| None` | `None` |  |
| `attempt_uid` | `str \| None` | `None` |  |
| `job_id` | `str \| None` | `None` |  |
| `probe_uid` | `str \| None` | `None` |  |
| `source` | `SuspensionSource` |  |  |
| `seat_label` | `str` |  |  |
| `backend` | `str` |  |  |
| `configured_model` | `str` |  |  |
| `resolved_model` | `str \| None` | `None` |  |
| `blocked_keys` | `list[ModelKey]` |  |  |
| `reason` | `SuspensionReason` |  |  |
| `occurred_at` | `datetime` |  |  |
| `expires_at` | `datetime` |  |  |
| `duration_s` | `float` |  |  |
| `exception_class` | `str` | `''` |  |
| `evidence_ref` | `EvidenceRef` | `''` |  |
| `explanation` | `Explanation` |  |  |

### Method `SuspensionRecord.is_recent`

A record is no longer recent exactly when `now == expires_at`.

`is_recent(now: datetime) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `now` | `datetime` |  |  |

Returns: `bool`

## Attribute `SuspensionSource`

## Alias `append_durably`

Re-exported from [`parrot.knowledge.wiki.ledger.log.append_durably`](API-Reference-parrot.knowledge.wiki.ledger.log).

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Function `iter_events_strict`

Strictly replay a ledger log's events, off the event loop's caller thread.

Unlike `LedgerLog.iter_events` (which warns and silently skips any
malformed line -- adequate for best-effort UI, not for an admission
decision), this distinguishes:

- a genuine **partial tail**: the *last* line fails to decode/parse as
  JSON, consistent with a process/OS crash mid-`write()` before the
  next `fsync()` -- benign, silently completed (a truncated write can
  never have been reported to a caller as durably persisted);
- **mid-file corruption**: any non-last line that fails to decode/parse,
  or *any* line (including the last) that parses as JSON but fails the
  `LedgerEvent` envelope schema -- always raised, never swallowed.

Reusable across categories (e.g. a future `coder_execution` begin/close
replay) -- this module only interprets the `coder_suspension` category
itself.

`iter_events_strict(log: LedgerLog) -> Iterator[LedgerEvent]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `log` | `LedgerLog` |  |  |

Returns: `Iterator[LedgerEvent]`

Raises:

- `SuspensionHistoryError` — on any non-partial-tail corruption.

## Attribute `logger`

## Function `render_suspension_history`

Render a bounded, human-readable summary of already-selected suspensions.

This is display-only: truncating the rendered text can never silently
drop an exclusion from a caller's own structured `records` -- selection
must always use the full structured list, independent of this budget.

`render_suspension_history(records: Sequence[SuspensionRecord], now: datetime, max_tokens: int = 1200) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `records` | `Sequence[SuspensionRecord]` |  |  |
| `now` | `datetime` |  |  |
| `max_tokens` | `int` | `1200` |  |

Returns: `str`
