# parrot_formdesigner.services.submission_pipeline

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/parrot-formdesigner/src/parrot_formdesigner/services/submission_pipeline.py)

Shared submission pipeline for HTTP, A2UI and audio (FEAT-649 Module 9).

Behaviour-preserving extraction of ``FormAPIHandler.submit_data``'s tail
(validate → plausibility → persist → forward → cleanup → events), so every channel reaches
the same sinks, lifecycle events and forwarder.

## Class `ImplausibleSubmission`

Gate refusal (422 class): answers flagged under a non-``annotate`` policy.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `Literal['review', 'reject']` |  |  |
| `fields` | `list[str]` |  |  |
| `report` | `PlausibilityReport` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `errors` | `dict[str, list[str]]` |  |
| `code` | `str` | Return the client-facing refusal code for the enforcement policy. |

## Alias `PlausibilityBlocked`

Re-exported from [`parrot_formdesigner.services.plausibility.PlausibilityBlocked`](API-Reference-parrot_formdesigner.services.plausibility).

## Class `PlausibilityRateLimited`

The LLM quota denied a plausibility check that the policy cannot skip (429 class).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `retry_after_s` | `int` |  |  |

## Class `SubmissionPipeline`

Validate → plausibility → persist → forward → cleanup → events, for every channel.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `validator` | `FormValidator` |  |  |
| `submission_storage` | `'FormSubmissionStorage \| None'` |  |  |
| `forwarder` | `'SubmissionForwarder \| None'` |  |  |
| `partial_store` | `'PartialSaveStore \| None'` |  |  |
| `plausibility` | `AnswerPlausibilityChecker \| None` |  |  |
| `sink_factory` | `'SinkFactory \| None'` | `None` |  |
| `tenant_scoped_submissions` | `bool` | `False` |  |
| `logger` | `logging.Logger \| None` | `None` |  |
| `dispatch_fn` | `Any` | `None` |  |

### Method `SubmissionPipeline.gate_for`

Return the pure enforcement decision for one plausibility report.

`gate_for(form: FormSchema, report: PlausibilityReport | None, *, ack: bool = False) -> ImplausibleSubmission | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  | The form whose ``llm_validation.on_implausible`` decides. |
| `report` | `PlausibilityReport \| None` |  | The plausibility outcome, or ``None`` when no check ran. |
| `ack` | `bool` | `False` | The client reconfirmed these answers (``review`` only). |

Returns: `ImplausibleSubmission | None` — The gate exception to raise, or ``None`` when submission may proceed.

### Method `SubmissionPipeline.validate`

Prepare step: deterministic validation, then plausibility only when valid and requested.

`validate(form: FormSchema, data: dict[str, Any], *, locale: str, auth_context: AuthContext | None, llm_validation: bool = False, visit_context: dict[str, Any] | None = None, quota_check: 'QuotaCheck | None' = None) -> tuple[ValidationResult, PlausibilityReport | None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  |  |
| `data` | `dict[str, Any]` |  |  |
| `locale` | `str` |  |  |
| `auth_context` | `AuthContext \| None` |  |  |
| `llm_validation` | `bool` | `False` |  |
| `visit_context` | `dict[str, Any] \| None` | `None` |  |
| `quota_check` | `'QuotaCheck \| None'` | `None` |  |

Returns: `tuple[ValidationResult, PlausibilityReport | None]`

### Method `SubmissionPipeline.submit`

Commit step. Raises ValidationFailed, SubmitSinkError, PlausibilityBlocked or FormEventAbort.

`submit(form: FormSchema, data: dict[str, Any], *, tenant: str | None, user_id: str | None, locale: str, context: dict[str, Any] | None, extra_data: dict[str, Any] | None, auth_context: AuthContext | None, merge_session_id: str | None, plausibility: PlausibilityReport | None = None, plausibility_ack: bool = False, request: 'web.Request | None' = None, visit_context: dict[str, Any] | None = None, submission_id: str | None = None, quota_check: 'QuotaCheck | None' = None) -> SubmitOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  |  |
| `data` | `dict[str, Any]` |  |  |
| `tenant` | `str \| None` |  |  |
| `user_id` | `str \| None` |  |  |
| `locale` | `str` |  |  |
| `context` | `dict[str, Any] \| None` |  |  |
| `extra_data` | `dict[str, Any] \| None` |  |  |
| `auth_context` | `AuthContext \| None` |  |  |
| `merge_session_id` | `str \| None` |  |  |
| `plausibility` | `PlausibilityReport \| None` | `None` |  |
| `plausibility_ack` | `bool` | `False` |  |
| `request` | `'web.Request \| None'` | `None` |  |
| `visit_context` | `dict[str, Any] \| None` | `None` |  |
| `submission_id` | `str \| None` | `None` |  |
| `quota_check` | `'QuotaCheck \| None'` | `None` |  |

Returns: `SubmitOutcome`

### Method `SubmissionPipeline.attach_verdicts`

Public (audio client-submit mode): copy each verdict into its spoken envelope (``VoiceEvidenceEnvelope.plausibility``); scalars untouched.

`attach_verdicts(data: dict[str, Any], report: PlausibilityReport | None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `dict[str, Any]` |  |  |
| `report` | `PlausibilityReport \| None` |  |  |

Returns: `dict[str, Any]`

## Class `SubmissionRejected`

Response-policy refusal (HTTP 409, FEAT-730). Controlled flow — never dispatched to onError.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reason` | `RejectionReason` |  |  |
| `message` | `str` |  |  |
| `field_id` | `str \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `reason` | `RejectionReason` |  |

## Class `SubmitOutcome`

Composite result of a committed submission.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `submission_id` | `str` |  |  |
| `stored_in` | `Literal['sink', 'generic', 'none']` |  |  |
| `forwarded` | `bool` | `False` |  |
| `forward_status` | `int \| None` | `None` |  |
| `forward_error` | `str \| None` | `None` |  |
| `plausibility` | `PlausibilityReport \| None` | `None` |  |
| `validation` | `ValidationResult` |  |  |
| `created_at` | `datetime \| None` | `None` |  |

## Class `SubmitSinkError`

Sink failure already reported via onError; carries today's HTTP mapping.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  |  |
| `status` | `int` |  |  |
| `headers` | `dict[str, str] \| None` | `None` |  |

## Class `ValidationFailed`

Deterministic rejection (422 class). ``errors`` is the exact dict submit_data returns today.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `errors` | `dict[str, Any]` |  |  |
