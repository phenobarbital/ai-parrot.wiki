# parrot.flows.dev_loop.sdd_coder.phase_boundary

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/phase_boundary.py)

Portable compaction policy; actual host adapters require M0 evidence.

Spec `sdd/specs/sdd-execution-optimization.spec.md` (FEAT-584), module M5
(R6 "Compactación Jev en la frontera"). Python cannot itself prove a host
is idle between turns or that a driver's `compact()` call reached the real
runtime -- this module only expresses POLICY: at most one compaction
attempt per (`checkpoint_id`, `context_id`) (spec: "No hacer más de un
intento por checkpoint_id+context_id"), an honest observable outcome even
when unsupported/off/failed, and no blind retry of an unresolved
(`in_progress`) attempt after a crash or timeout.

`compaction_status` (`packages/ai-parrot/src/parrot/knowledge/wiki/
claude_code/compaction.py:317`) reports whether the `fast-jev-compaction`
plugin/API key/function-hooks flag are *installed* -- spec R6 is explicit
that this is "diagnóstico de instalación, no handshake de capacidades", so
it is never consulted here to decide `driver.supports()`. A driver capable
enough to answer that question honestly is exactly the API contract M0
must homologate first (spec Q1) -- this module never invents one.

Concrete host adapters (the actual `PhaseBoundaryDriver` implementation
that talks to a real Claude Code session) are out of this task's scope by
design ("No implementar adaptador Claude ni instalar plugin"): only the
Protocol and the portable coordination policy around it live here. A real
producer of `ReviewCheckpoint.context_id` (the addressable context to
compact) is itself gated on the same M0 spike, so `prepare_review_boundary`
refuses to guess one -- see its `ValueError` below.

## Alias `CompactionReceipt`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.optimization_models.CompactionReceipt`](API-Reference-parrot.flows.dev_loop.sdd_coder.optimization_models).

## Alias `ExecutionEvidenceStore`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.evidence.ExecutionEvidenceStore`](API-Reference-parrot.flows.dev_loop.sdd_coder.evidence).

## Class `PhaseBoundaryDriver`

Verified target context, safe between-turn boundary and observable receipt.

### Method `PhaseBoundaryDriver.supports`

Return false when context, host or version is not homologated.

`supports(context_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context_id` | `str` |  |  |

Returns: `bool`

### Method `PhaseBoundaryDriver.compact`

Request one compaction in the checkpoint's actual context.

`compact(checkpoint: ReviewCheckpoint) -> CompactionReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `checkpoint` | `ReviewCheckpoint` |  |  |

Returns: `CompactionReceipt`

## Class `PhaseBoundaryError`

Base class for every domain error this module raises.

## Class `PhaseBoundaryStaleHandoffError`

Driver answered for a different checkpoint/context than requested.

Spec R5/R6: an outcome scoped to the wrong identity must never be
accepted as this attempt's continuation -- reviewing over the wrong
context/evidence is exactly what a "stale handoff" would cause, so
this blocks continuation instead of trusting the driver's own claim.

## Alias `ReviewCheckpoint`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.optimization_models.ReviewCheckpoint`](API-Reference-parrot.flows.dev_loop.sdd_coder.optimization_models).

## Attribute `logger`

## Function `prepare_review_boundary`

Persist intent, enforce one request and return an honest continuation receipt.

Sequence (spec R6): persist intent under the durable
`checkpoint_id`+`context_id` key BEFORE calling the driver (so a
concurrent/replayed call never triggers a second request) -> policy
`off` short-circuits to `skipped` -> `driver.supports()` false short-
circuits to `unsupported` -> `driver.compact()` runs exactly once ->
the returned receipt is revalidated against the requested
checkpoint/context identity (a mismatch is a stale handoff, rejected
rather than trusted) -> the final outcome is persisted and returned.

`prepare_review_boundary(checkpoint: ReviewCheckpoint, *, driver: PhaseBoundaryDriver, policy: Literal['auto', 'off'], store: ExecutionEvidenceStore) -> CompactionReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `checkpoint` | `ReviewCheckpoint` |  | The neutral continuation identity/evidence to compact around. `checkpoint.context_id` must already be set by the caller to the addressable host context -- this function never invents one. |
| `driver` | `PhaseBoundaryDriver` |  | The host-specific capability under test; this module never assumes it can reach a real runtime on its own. |
| `policy` | `Literal['auto', 'off']` |  | `'auto'` requests a compaction when the driver reports support; `'off'` always records `skipped` without ever calling the driver. |
| `store` | `ExecutionEvidenceStore` |  | Durable evidence store; only its `root` is used to locate this execution's `compaction/` directory, the same convention `checkpoint.py` uses for its own keyed `review/` manifests (rather than the content-addressed `put_artifact`, which cannot be looked up by idempotency key before its content is known). |

Returns: `CompactionReceipt` — The durable `CompactionReceipt` for this `checkpoint_id`+ `context_id` -- `completed`/`skipped`/`unsupported`/`failed`, or a still-unresolved `in_progress` record inherited from a prior crash/timeout that this call refused to retry.

Raises:

- `ValueError` — *policy* is neither `'auto'` nor `'off'`, or
*checkpoint* carries no `context_id` to address.
- `PhaseBoundaryError` — the durable per-key record is corrupted.
- `PhaseBoundaryStaleHandoffError` — the driver answered for a
different checkpoint/context than requested.
- `Exception` — whatever `driver.compact()` itself raises propagates
unchanged -- a crash/timeout leaves the durable record
`in_progress` for the NEXT call to reconcile, never a blind
retry (spec M5).
