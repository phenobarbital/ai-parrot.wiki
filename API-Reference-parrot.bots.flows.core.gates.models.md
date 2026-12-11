# parrot.bots.flows.core.gates.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/bots/flows/core/gates/models.py)

Generic gate data model (FEAT-890 M1). Must not import parrot.flows.dev_loop.

## Class `GateError`

Typed gate failure carrying a GateErrorCode.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `GateErrorCode` |  |  |
| `message` | `str` |  |  |

## Class `GateErrorCode`

Stable error codes emitted by the generic gate host.

## Class `GateEvent`

Lifecycle event emitted by GateHost.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['opened', 'resolved', 'expired']` |  |  |
| `record` | `GateRecord` |  |  |

## Class `GateRecord`

Persisted gate state.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gate_id` | `str` |  |  |
| `kind` | `str` |  |  |
| `owner` | `str` |  |  |
| `status` | `GateStatusValue` | `'pending'` |  |
| `spec` | `GateSpec` |  |  |
| `payload_ref` | `str` | `''` |  |
| `opened_at` | `float` |  |  |
| `expires_at` | `float \| None` | `None` |  |
| `resolved_by` | `str` | `''` |  |
| `resolved_at` | `float \| None` | `None` |  |
| `comment` | `str` | `''` |  |
| `answers` | `dict[str, str]` |  |  |
| `pre_review` | `PreReviewVerdict \| None` | `None` |  |

## Class `GateSpec`

What to gate on; kind must be registered (kinds.py).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  |  |
| `title` | `str` |  |  |
| `instructions` | `str` | `''` |  |
| `questions` | `list[str]` |  |  |
| `ttl_seconds` | `int \| None` | `None` |  |
| `on_expiry` | `Literal['fail', 'approve']` | `'fail'` |  |
| `pre_review` | `str \| None` | `None` |  |

## Attribute `GateStatusValue`

## Class `GateStore`

Persistence for gate records (Redis, SQLite; HelixDB deferred — spec §8 Q1).

### Method `GateStore.put`

Persist a gate record.

`put(record: GateRecord) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `GateRecord` |  |  |

### Method `GateStore.get`

Return a gate record by identifier, if it exists.

`get(gate_id: str) -> GateRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `gate_id` | `str` |  |  |

Returns: `GateRecord | None`

### Method `GateStore.pending`

Return pending records, optionally filtered by owner.

`pending(owner: str | None = None) -> list[GateRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `owner` | `str \| None` | `None` |  |

Returns: `list[GateRecord]`

### Method `GateStore.compare_and_put`

Atomically persist ``record`` iff the stored record with its gate_id has ``expected_status``.

The status check and the write are one store operation, so two concurrent transitions of the same gate
cannot both succeed.

`compare_and_put(record: GateRecord, *, expected_status: GateStatusValue) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `GateRecord` |  | The new state of the gate. |
| `expected_status` | `GateStatusValue` |  | Status the stored record must currently have. |

Returns: `bool` — True when the record was written; False when it is missing or its stored status differs.

## Class `PreReviewVerdict`

Advisory output of a pre_review expert — never resolves a gate (AC4).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `expert` | `str` |  |  |
| `recommendation` | `Literal['approve', 'reject', 'unsure']` |  |  |
| `summary` | `str` |  |  |
| `error` | `str` | `''` |  |
