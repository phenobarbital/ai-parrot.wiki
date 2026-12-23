# parrot.knowledge.wiki.ledger.coder_feedback

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/ledger/coder_feedback.py)

Reviewer-confirmed coder corrections persisted in the shared SDD ledger.

## Class `CoderFeedback`

One confirmed defect in one coder delivery, asserted by its reviewer.

Model identity is backend + actual model, never a seat label. Evidence and
verification are concise references/results, not unbounded test logs.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  |  |
| `attempt_uid` | `str` |  |  |
| `backend` | `str` |  |  |
| `model` | `str` |  |  |
| `source` | `Literal['review_fix_commit', 'code_review']` |  |  |
| `lesson_scope` | `Literal['model']` | `'model'` |  |
| `pattern` | `str` |  |  |
| `files` | `list[str]` |  |  |
| `defect` | `Text` |  |  |
| `evidence` | `Text` |  |  |
| `correction` | `Text` |  |  |
| `verification` | `Text` |  |  |
| `execution_id` | `str` |  | FEAT-559: the execution this feedback was recorded under. Empty for historical records. |

### Method `CoderFeedback.feedback_id`

Stable occurrence key: retries of the recording call are not recurrences.

`feedback_id() -> str`

Returns: `str`

## Class `CoderFeedbackReceipt`

Acknowledgement returned only after the feedback is durably appended.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `feedback_id` | `str` |  |  |

## Class `CoderFeedbackStore`

Reuse the ledger log's append/replay and shared-worktree resolution.

Feedback uses insight events so corrected bugs never become pending work
or merge blockers. Issue compaction does not rewrite the event log.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `log` | `LedgerLog` |  |  |

### Method `CoderFeedbackStore.from_root`

Resolve the same shared ledger as the other SDD tools.

`from_root(root: Path) -> CoderFeedbackStore`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `CoderFeedbackStore`

### Method `CoderFeedbackStore.record`

Append a reviewer-confirmed correction; reject oversized events.

`record(feedback: CoderFeedback) -> CoderFeedbackReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feedback` | `CoderFeedback` |  |  |

Returns: `CoderFeedbackReceipt`

### Method `CoderFeedbackStore.record_candidate`

Append a validated utility candidate once per execution and action ID.

The duplicate lookup and the append run under one lock per ledger file, so store instances
in the same process cannot both miss and both append. An identical retry returns the existing
receipt without a new event. A reused action ID with different content raises
``observation_conflict``; a failed read or append raises ``evidence_persistence_failed``.

`record_candidate(candidate: UtilityCandidate) -> CoderFeedbackReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidate` | `UtilityCandidate` |  | The validated candidate to record. |

Returns: `CoderFeedbackReceipt` — The receipt whose ``feedback_id`` is the candidate's occurrence subject.

Raises:

- `UtilityCandidateError` — On a conflicting reuse or a storage failure.

### Method `CoderFeedbackStore.start_utility_call`

Durably mark a scoped utility action as started before any provider invocation.

Only the caller that receives this receipt may invoke the provider. An action that already has a
started or terminal receipt, including after a restart, raises ``already_started`` and must not
spend. Concurrent writers in one process share a lock; across processes the first started receipt
in ledger order owns the action, and every other writer is refused after re-reading the ledger.

`start_utility_call(start: UtilityCallStart) -> CoderFeedbackReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `start` | `UtilityCallStart` |  | The validated started identity of one scoped action. |

Returns: `CoderFeedbackReceipt` — The receipt whose ``feedback_id`` is the distinct started subject.

Raises:

- `UtilityCallError` — ``already_started`` on any prior receipt or lost arbitration, or
``evidence_persistence_failed`` when the ledger cannot be read or appended.

### Method `CoderFeedbackStore.record_utility_call`

Persist the one terminal receipt of a scoped utility action, including preflight skips.

An identical retry returns the existing receipt without a new event. A different terminal for the
same execution and action ID raises ``observation_conflict``. A terminal written without a started
receipt is valid for skips that never reached a provider.

`record_utility_call(call: UtilityCall) -> CoderFeedbackReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `call` | `UtilityCall` |  | The validated terminal metadata of one scoped action. |

Returns: `CoderFeedbackReceipt` — The receipt whose ``feedback_id`` is the terminal occurrence subject.

Raises:

- `UtilityCallError` — ``observation_conflict`` or ``evidence_persistence_failed``.

### Method `CoderFeedbackStore.reserve_utility_exposure`

Debit one action's worst-case exposure against its feature's allowance before a paid attempt.

The allowance is the engine's trusted total of measured savings for the feature. Accepted
reservations are summed in ledger order, so writers in other processes cannot spend the same
savings twice: each re-reads after appending and proceeds only if its own reservation was accepted.

`reserve_utility_exposure(reservation: UtilityReservation) -> CoderFeedbackReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reservation` | `UtilityReservation` |  | The validated exposure and allowance of one scoped action. |

Returns: `CoderFeedbackReceipt` — The receipt whose ``feedback_id`` is the reservation subject.

Raises:

- `UtilityCallError` — ``already_started`` if the action already has a reservation or receipt,
``budget_unverified`` if the remaining allowance does not cover the exposure, or
``evidence_persistence_failed``.

### Method `CoderFeedbackStore.utility_call_state`

Replay whether a scoped action was never attempted, is started without a terminal, or is terminal.

An action reported as ``started`` has an unknown outcome after an interruption and must not be retried
as a new paid attempt.

`utility_call_state(execution_id: str, action_id: str) -> Literal['never_attempted', 'started', 'terminal']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `execution_id` | `str` |  | The execution UUID of the action. |
| `action_id` | `str` |  | The worker-generated action UUID. |

Returns: `Literal['never_attempted', 'started', 'terminal']` — The replayed state of the action.

Raises:

- `ValueError` — If either identifier is not a UUID.
- `UtilityCallError` — ``evidence_persistence_failed`` when the ledger cannot be read.

### Method `CoderFeedbackStore.retract`

Withdraw a recorded correction by appending an ``insight.superseded`` tombstone.

The event log is append-only, so a misattributed lesson is never rewritten
out; replay simply drops every recording of ``feedback_id`` made before the
tombstone. A later recording of the same occurrence counts again.

`retract(feedback_id: str, reason: str, actor: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `feedback_id` | `str` |  | The ``coder-feedback:<digest>`` subject to withdraw. |
| `reason` | `str` |  | Why the correction is wrong; kept for the audit trail. |
| `actor` | `str` |  | Who withdraws it, e.g. ``human:jesus``. |

Returns: `bool` — ``True`` when a live record was retracted; ``False`` (nothing appended) when ``feedback_id`` is unknown or already retracted.

### Method `CoderFeedbackStore.read_records`

Return every live ``(recorded_at, feedback)`` record of this plane (public form of the replay).

Duplicate recordings count once (the first wins) and a retraction drops the earlier record.

`read_records() -> list[tuple[str, CoderFeedback]]`

Returns: `list[tuple[str, CoderFeedback]]` — The live records, each with the ISO timestamp of its ledger event.

### Method `CoderFeedbackStore.retracted_feedback_ids`

Return IDs whose current replay state is a feedback retraction.

A later record for the same stable occurrence restores it, matching
the append-only replay semantics used by :meth:`_read`.

`retracted_feedback_ids() -> set[str]`

Returns: `set[str]`

### Method `CoderFeedbackStore.context`

Render prior corrections for this model, ranked by scope and recurrence.

Include model-wide lessons after matching files/components so a defect
can be prevented in newly created modules as well. Keep whole lessons
within the estimated budget; never truncate their verification step.

``max_age_days`` is deprecated: passing it warns (once per call site), and leaving it ``None`` filters with
the historical 90 days without a warning (issue:f36630fccd91 finding h).

`context(backend: str, model: str, files: list[str], max_tokens: int = 1800, max_age_days: int | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `str` |  |  |
| `model` | `str` |  |  |
| `files` | `list[str]` |  |  |
| `max_tokens` | `int` | `1800` |  |
| `max_age_days` | `int \| None` | `None` |  |

Returns: `str`

## Alias `InsightRecordedPayload`

Re-exported from [`parrot.knowledge.wiki.ledger.events.InsightRecordedPayload`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `LedgerEvent`

Re-exported from [`parrot.knowledge.wiki.ledger.events.LedgerEvent`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Alias `LedgerLog`

Re-exported from [`parrot.knowledge.wiki.ledger.log.LedgerLog`](API-Reference-parrot.knowledge.wiki.ledger.log).

## Alias `LedgerService`

Re-exported from [`parrot.knowledge.wiki.ledger.service.LedgerService`](API-Reference-parrot.knowledge.wiki.ledger.service).

## Attribute `Text`

## Attribute `UTILITY_CALL_CATEGORY`

## Attribute `UTILITY_CALL_STARTED_CATEGORY`

## Attribute `UTILITY_CANDIDATE_CATEGORY`

## Attribute `UTILITY_RESERVATION_CATEGORY`

## Class `UtilityCall`

Terminal metadata for one scoped utility action, including preflight skips.

Stores validated call metadata only. Unknown usage stays ``None``; tokens are never fabricated. Extra
fields and raw text are rejected.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `feature` | `str` |  |  |
| `execution_id` | `str` |  |  |
| `action_id` | `str` |  |  |
| `operation` | `Literal['condense_validation_log']` |  |  |
| `backend` | `str \| None` | `None` |  |
| `model` | `str \| None` | `None` |  |
| `input_tokens` | `int \| None` | `None` |  |
| `output_tokens` | `int \| None` | `None` |  |
| `outcome` | `Literal['ok', 'fallback']` |  |  |
| `reason` | `str \| None` | `None` |  |

### Method `UtilityCall.subject`

Stable terminal occurrence key over category, execution and action ID; the feature is excluded.

`subject() -> str`

Returns: `str`

## Class `UtilityCallError`

Scoped failure of a utility call start or terminal write.

``code`` is ``already_started`` (the action already has a started or terminal receipt, so no provider
call may be authorized), ``observation_conflict`` (a terminal receipt with different content exists) or
``evidence_persistence_failed`` (the ledger could not be read or appended). Messages never include a
stored payload.

## Class `UtilityCallStart`

Durable receipt written before a utility action may reach a provider.

A started receipt without a terminal ``UtilityCall`` means the outcome is unknown. It never authorizes
another paid attempt for the same execution and action ID. Extra fields are rejected.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `feature` | `str` |  |  |
| `execution_id` | `str` |  |  |
| `action_id` | `str` |  |  |
| `operation` | `Literal['condense_validation_log']` |  |  |

### Method `UtilityCallStart.subject`

Distinct durable subject of the started receipt for this scoped action.

`subject() -> str`

Returns: `str`

## Class `UtilityCandidate`

One non-code action the worker recorded for a utility seat, keyed by execution and action ID.

The action name describes the action only; it is never a description or a dispatch key.
UUIDs are canonicalized (lowercase, hyphenated) before any identity comparison.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `feature` | `str` |  |  |
| `execution_id` | `str` |  |  |
| `action_id` | `str` |  |  |
| `action` | `str` |  |  |
| `origin` | `Literal['self', 'fallback']` |  |  |

### Method `UtilityCandidate.subject`

Stable occurrence key over category, execution and action ID; the feature is not part of it.

`subject() -> str`

Returns: `str`

## Class `UtilityCandidateError`

Scoped failure of a utility candidate write or replay.

``code`` is one of ``observation_conflict`` (a reused action ID with different content) or
``evidence_persistence_failed`` (the ledger could not be read or appended). The message never
includes the stored payload.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  |  |
| `message` | `str` |  |  |

## Class `UtilityReservation`

Exposure debited against one feature's measured savings before a paid utility attempt.

Amounts are integer micro-USD. A reservation is never released: when billing is unknown the exposure
stays spent.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `feature` | `str` |  |  |
| `execution_id` | `str` |  |  |
| `action_id` | `str` |  |  |
| `exposure_microusd` | `int` |  |  |
| `allowance_microusd` | `int` |  |  |

### Method `UtilityReservation.subject`

Durable subject of this scoped action's reservation.

`subject() -> str`

Returns: `str`

## Alias `append_durably`

Re-exported from [`parrot.knowledge.wiki.ledger.log.append_durably`](API-Reference-parrot.knowledge.wiki.ledger.log).

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Attribute `logger`
