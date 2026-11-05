# parrot.e2e

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/e2e/__init__.py)

Deterministic E2E gate and agentic exploration package (FEAT-581).

``parrot.e2e`` ships from ``ai-parrot-server`` (spec §2 Option B) and is
registered lazily in the core CLI's ``LazyGroup``. This ``__init__`` stays
deliberately light: it only re-exports the M2 schema/error surface (pure
Pydantic + stdlib, no side effects). Target/provider/supervisor modules
(``plan``, ``evidence``, ``supervisor``, ``runner``, ``cli``, ``targets/``)
land in later tasks and must not be imported here.

## Alias `E2EBudgetError`

Re-exported from [`parrot.e2e.errors.E2EBudgetError`](ref:parrot.e2e.errors).

## Alias `E2EConfigError`

Re-exported from [`parrot.e2e.errors.E2EConfigError`](ref:parrot.e2e.errors).

## Alias `E2EError`

Re-exported from [`parrot.e2e.errors.E2EError`](ref:parrot.e2e.errors).

## Alias `E2EEvidenceError`

Re-exported from [`parrot.e2e.errors.E2EEvidenceError`](ref:parrot.e2e.errors).

## Alias `E2EPlan`

Re-exported from [`parrot.e2e.models.E2EPlan`](ref:parrot.e2e.models).

## Alias `E2EPrerequisiteError`

Re-exported from [`parrot.e2e.errors.E2EPrerequisiteError`](ref:parrot.e2e.errors).

## Alias `E2ETargetError`

Re-exported from [`parrot.e2e.errors.E2ETargetError`](ref:parrot.e2e.errors).

## Alias `E2EVerdict`

Re-exported from [`parrot.e2e.models.E2EVerdict`](ref:parrot.e2e.models).

## Alias `EXIT_BLOCKED`

Re-exported from [`parrot.e2e.errors.EXIT_BLOCKED`](ref:parrot.e2e.errors).

## Alias `EXIT_CONFIG`

Re-exported from [`parrot.e2e.errors.EXIT_CONFIG`](ref:parrot.e2e.errors).

## Alias `EXIT_EVIDENCE`

Re-exported from [`parrot.e2e.errors.EXIT_EVIDENCE`](ref:parrot.e2e.errors).

## Alias `EXIT_FAILURE`

Re-exported from [`parrot.e2e.errors.EXIT_FAILURE`](ref:parrot.e2e.errors).

## Alias `EXIT_SIGINT`

Re-exported from [`parrot.e2e.errors.EXIT_SIGINT`](ref:parrot.e2e.errors).

## Alias `EXIT_SIGTERM`

Re-exported from [`parrot.e2e.errors.EXIT_SIGTERM`](ref:parrot.e2e.errors).

## Alias `EXIT_SUCCESS`

Re-exported from [`parrot.e2e.errors.EXIT_SUCCESS`](ref:parrot.e2e.errors).

## Alias `LiveBudget`

Re-exported from [`parrot.e2e.models.LiveBudget`](ref:parrot.e2e.models).

## Alias `ProcessIdentity`

Re-exported from [`parrot.e2e.models.ProcessIdentity`](ref:parrot.e2e.models).

## Alias `RunState`

Re-exported from [`parrot.e2e.models.RunState`](ref:parrot.e2e.models).

## Alias `ScenarioResult`

Re-exported from [`parrot.e2e.models.ScenarioResult`](ref:parrot.e2e.models).

## Alias `ScenarioSpec`

Re-exported from [`parrot.e2e.models.ScenarioSpec`](ref:parrot.e2e.models).

## Alias `SourceIdentity`

Re-exported from [`parrot.e2e.models.SourceIdentity`](ref:parrot.e2e.models).

## Alias `TargetConfig`

Re-exported from [`parrot.e2e.models.TargetConfig`](ref:parrot.e2e.models).

## Alias `VerificationResult`

Re-exported from [`parrot.e2e.models.VerificationResult`](ref:parrot.e2e.models).
