# parrot.e2e.errors

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-server/src/parrot/e2e/errors.py)

Typed errors and exit-code mapping for the deterministic E2E gate (FEAT-581, M2).

Every raised error maps to exactly one CLI exit code defined by spec §2
"New Public Interfaces" (``sdd/specs/agentic-e2e-testing.spec.md``):

| Exit | Meaning for run/verify |
|---|---|
| 0 | Valid successful evidence / satisfied required coverage, or explicit policy ``none`` with no execution |
| 1 | Executed assertion, target, budget, teardown or coverage failure |
| 2 | Invalid plan, unsupported config/model, unsafe path or malformed evidence |
| 3 | Required prerequisite absent, or no codified scenario executed; BLOCKED |
| 4 | Missing/stale/revision-mismatched evidence, or source changed during execution |
| 130 / 143 | Interrupted by SIGINT / SIGTERM, after bounded cleanup and incomplete evidence |

This module has no target/provider imports and no side effects — it only
defines exception types and the exit-code constants other ``parrot.e2e``
modules (``runner.py``, ``cli.py``, out of this task's scope) translate
these into.

## Class `E2EBudgetError`

Live provider request/byte/output/deadline budget exhausted.

Maps to exit code 1. Non-retryable: no fallback executes after this
error, and no further network call may be attempted for the exhausted
budget scope.

## Class `E2EConfigError`

Invalid plan, unsupported config/model, unsafe path or malformed evidence.

Maps to exit code 2. Raised before any target startup — e.g. by
``load_plan()`` for duplicate/missing nodes, path traversal, spec/plan
policy mismatch or an arbitrary shell command in a target config.

## Class `E2EError`

Base class for every typed ``parrot.e2e`` error.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  | Human-readable description of the failure. |
| `reason_code` | `Optional[str]` | `None` | Optional machine-readable reason code. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `exit_code` | `int` | The CLI process exit code this error class maps to (spec §2). |
| `reason_code` |  | Optional machine-readable reason code recorded in evidence (e.g. persisted onto :class:`parrot.e2e.models.ScenarioResult.reason_code` or :class:`parrot.e2e.models.VerificationResult.reason_codes`). |

## Class `E2EEvidenceError`

Missing/stale/revision-mismatched evidence, or source changed during execution.

Maps to exit code 4. Raised by ``verify_evidence()`` for an unknown or
malformed schema, a source manifest mutation, or a spec/plan/environment
hash mismatch between the run's recorded evidence and the current
implementation identity.

## Class `E2EPrerequisiteError`

Required prerequisite absent, or no codified scenario executed.

Maps to exit code 3 (BLOCKED). Raised for a missing service, a missing
installed extra, or a required scenario that never ran.

## Class `E2EScreencastError`

Operational screencast recording failed (FEAT-762).

Maps to exit code 1. Never gate evidence: raised for a closed page, an
unsupported/failed CDP capture, a missing encoder extra
(``ai-parrot-server[screencast]``), a frame-buffer overflow, or an
empty/invalid output file. ``reason_code`` carries a short slug such as
``page_closed``, ``capture_failed``, ``encoder_unavailable``,
``frame_overflow``, ``invalid_output`` or ``output_exists``.

## Class `E2ETargetError`

Executed assertion, target or teardown failure.

Maps to exit code 1. Raised for a target that failed to become ready,
an executed assertion regression, or a target/runner cleanup failure —
including when the underlying test assertions otherwise passed.

## Attribute `EXIT_BLOCKED`

## Attribute `EXIT_CONFIG`

## Attribute `EXIT_EVIDENCE`

## Attribute `EXIT_FAILURE`

## Attribute `EXIT_SIGINT`

## Attribute `EXIT_SIGTERM`

## Attribute `EXIT_SUCCESS`
