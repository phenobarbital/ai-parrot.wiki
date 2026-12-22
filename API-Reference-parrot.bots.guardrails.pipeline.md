# parrot.bots.guardrails.pipeline

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/guardrails/pipeline.py)

Guardrail pipeline — priority-ordered execution engine.

``GuardrailPipeline`` runs the guardrails registered for a single stage
(INPUT, TOOL_OUTPUT, OUTPUT, OUTPUT_STREAM) in priority order, applying
BLOCK short-circuit, TRANSFORM chaining, FLAG accumulation, per-guardrail
error contracts, and telemetry recording. See
``sdd/specs/guardrails-infrastructure.spec.md`` §2/§3 Module 1 (FEAT-396).

Note on idempotency: earlier revisions of this module memoized outcomes in
a pipeline-level ``(stage, content)`` cache, generalizing the
``_already_scrubbed`` precedent (`security/redaction.py:122`) from "one
guardrail's own content-marker check" to "skip re-invoking every guardrail
for repeat input." That generalization was incorrect and has been removed
(FEAT-396 code review, post-TASK-2030): guardrails with side effects beyond
their return value — `PromptInjectionGuardrail`'s `SecurityEventLogger`
audit trail, `LegacyPipelineGuardrail`'s wrapped LLM call
(`bots/search.py`'s competitor-query pivot) — would silently stop firing on
the second occurrence of identical content, which is a correctness and
security regression, not an optimization. Per-guardrail idempotency (e.g.
`SecretsGuardrail` checking `_already_scrubbed` before re-scrubbing) is the
correct place for this concern — each guardrail knows whether its own
`check()` is safe to skip on already-processed content; the pipeline does
not.

Note on telemetry: this module never imports the FEAT-176 lifecycle-events
system directly (not part of this task's verified Codebase Contract, and
wiring a specific observer is bot-level concern, out of scope here). Instead
``GuardrailPipeline`` accepts an optional ``on_telemetry`` callback so a
caller (e.g. the bot-wiring task that constructs pipelines) can forward
each ``GuardrailTelemetryEntry`` to FEAT-176 observers, or anywhere else,
without this module depending on that subsystem.

## Alias `Guardrail`

Re-exported from [`parrot.bots.guardrails.base.Guardrail`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailAction`

Re-exported from [`parrot.bots.guardrails.base.GuardrailAction`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailContext`

Re-exported from [`parrot.bots.guardrails.base.GuardrailContext`](API-Reference-parrot.bots.guardrails.base).

## Class `GuardrailPipeline`

Priority-ordered execution engine for a single guardrail stage.

Guardrails are executed in ascending ``priority`` order (default bands:
sanitizers 0-99, transformers 100-199, observers 200+; see
``Guardrail`` docstring). A BLOCK verdict short-circuits the chain and
discards any TRANSFORMs already applied. FLAG reports accumulate under
each guardrail's name. Per-guardrail exceptions honor ``on_error``:
``fail_open`` logs a warning and treats the guardrail as PASS;
``fail_closed`` converts the exception into a BLOCK.

Empty pipelines (``not has_guardrails``) short-circuit ``run()`` with
zero overhead — no loop, no telemetry, content returned unchanged.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `on_telemetry` | `Callable[[GuardrailTelemetryEntry], None] \| None` | `None` | Optional callback invoked with each ``GuardrailTelemetryEntry`` as it is recorded. Exceptions raised by the callback are logged and swallowed — telemetry must never break a guardrail run. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `has_guardrails` | `bool` | Whether any guardrail is registered on this pipeline. |
| `guardrails` | `tuple[Guardrail, ...]` | The registered guardrails, in execution (priority) order.  Read-only view for callers that need Any-typed access a guardrail may expose beyond the string-only `check()` contract (e.g. a `scrub(value, tool_name)` escape hatch — see `tools/abstract.py`'s TOOL_OUTPUT hook, which needs this for non-string `ToolResult` fields that cannot be expressed as `Guardrail.check(content: str)`). |

### Method `GuardrailPipeline.add`

Register a guardrail, keeping the list sorted by priority.

`add(guardrail: Guardrail) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `guardrail` | `Guardrail` |  | The guardrail instance to add. |

### Method `GuardrailPipeline.run`

Execute all registered guardrails against ``content``.

`run(content: str, ctx: GuardrailContext) -> PipelineOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  | The text content to check. |
| `ctx` | `GuardrailContext` |  | Contextual information for this call (also carries the stage — must match the stage this pipeline is used for). |

Returns: `PipelineOutcome` — A ``PipelineOutcome`` describing the final content (or block).

## Alias `GuardrailStage`

Re-exported from [`parrot.bots.guardrails.base.GuardrailStage`](API-Reference-parrot.bots.guardrails.base).

## Class `GuardrailTelemetryEntry`

One guardrail's execution record for a single pipeline run.

Telemetry never carries content — only name/stage/action/duration, per
spec §2.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The guardrail's ``name``. |
| `stage` | `GuardrailStage` |  | The stage this run executed at. |
| `action` | `GuardrailAction` |  | The verdict produced (or the effective verdict after error handling, e.g. BLOCK for a `fail_closed` exception). |
| `duration_ms` | `float` |  | Wall-clock time spent in this guardrail's ``check()``. |

## Class `PipelineOutcome`

Result of running a ``GuardrailPipeline`` once.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str \| None` | `None` | The final (possibly transformed) content. ``None`` when ``blocked`` is True — BLOCK discards prior TRANSFORMs in favor of a canned response the caller constructs; the offending content is never carried in the outcome. |
| `blocked` | `bool` | `False` | Whether a guardrail issued (or errored into) a BLOCK. |
| `reason` | `str \| None` | `None` | The BLOCK category label, populated when ``blocked`` is True. Never the offending content. |
| `flag_reports` | `dict[str, dict[str, Any]]` |  | Reports keyed by guardrail name — from FLAG, and from any other action that attached one. |
| `telemetry` | `list[GuardrailTelemetryEntry]` |  | One entry per guardrail actually executed, in execution order. |
