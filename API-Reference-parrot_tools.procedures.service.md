# parrot_tools.procedures.service

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/procedures/service.py)

The single release path for procedure answers (FEAT-601 M10, U4).

authorize -> plan -> execute -> assemble -> (draft prose) -> verify (blocking) -> audit -> presign -> release.
Pattern -> answer kind: procedure_steps/procedure_in_force => procedure; step_detail => step;
procedure_prerequisites => prerequisites; anything else => lookup (served in full by the toolkit tools,
TASK-3724) and, here, folded into a "lookup"/"not_found" answer built from the PageIndex fallback search
or, when the graph itself returns rows for those patterns but no procedure can be assembled from them,
from :meth:`ProcedureRetrieval.fallback_lookup` directly.

Deviation from the task's Implementation Blueprint (documented, not silent): ``ProcedureAnswer.media`` is
projected as ``MediaView`` (no ``storage_key``/``uri`` -- G4 never lets a released answer carry a raw
storage key). Presigning therefore needs the *raw* ``MediaRef`` rows the manual card carries
(``ManualCard.figures``), looked up by ``media_id`` the same way ``assembly._media`` already does. ``_release``
and ``_presign_media`` accept an extra ``figures`` argument carrying that lookup; every other name and
signature the task fixes (``AnswerProducer``, ``ServiceUnavailable``, ``AnswerOutcome``, ``answer``,
``stream_answer``) is unchanged.

## Class `AnswerOutcome`

A released answer, its audit id and the per-answer media URLs.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `answer` | `ProcedureAnswer` |  |  |
| `audit_id` | `str` |  |  |
| `image_urls` | `list[str]` |  |  |
| `media_urls` | `list[str]` |  |  |

## Class `AnswerProducer`

Drafts optional intro prose -- the only model-authored text.

### Method `AnswerProducer.draft`

`draft(question: str, assembled: AssembledProcedure, *, context: RequestContext) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `assembled` | `AssembledProcedure` |  |  |
| `context` | `RequestContext` |  |  |

Returns: `str`

## Alias `AssembledProcedure`

Re-exported from [`parrot_tools.procedures.assembly.AssembledProcedure`](API-Reference-parrot_tools.procedures.assembly).

## Alias `AuthorizationDenied`

Re-exported from [`parrot_tools.procedures.retrieval.AuthorizationDenied`](API-Reference-parrot_tools.procedures.retrieval).

## Alias `Clarification`

Re-exported from [`parrot_tools.procedures.retrieval.Clarification`](API-Reference-parrot_tools.procedures.retrieval).

## Attribute `NOT_VERIFIED_LINE`

## Alias `ProcedureRetrieval`

Re-exported from [`parrot_tools.procedures.retrieval.ProcedureRetrieval`](API-Reference-parrot_tools.procedures.retrieval).

## Alias `ProcedureVerifier`

Re-exported from [`parrot_tools.procedures.verifier.ProcedureVerifier`](API-Reference-parrot_tools.procedures.verifier).

## Class `ProceduresAnswerService`

One authorization, verification and audit gate for every channel.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `retrieval` | `ProcedureRetrieval` |  |  |
| `verifier_factory` | `Callable[[ManualVersion], ProcedureVerifier]` |  |  |
| `catalog` | `ManualCatalogStore` |  |  |
| `file_manager` | `Any` |  |  |
| `presign_expiry` | `int` | `900` |  |
| `producer` | `Optional[AnswerProducer]` | `None` |  |

### Method `ProceduresAnswerService.answer`

Answer ``question`` or explain why not. Raw producer output never leaves this method.

`answer(question: str, *, request_context: RequestContext, producer: Optional[AnswerProducer] = None) -> AnswerOutcome | Clarification`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `request_context` | `RequestContext` |  |  |
| `producer` | `Optional[AnswerProducer]` | `None` |  |

Returns: `AnswerOutcome | Clarification`

Raises:

- `ServiceUnavailable` — When the outcome could not be audited (nothing is released).

### Method `ProceduresAnswerService.stream_answer`

Yield nothing until :meth:`answer` has released (contracts service.py:214-232).

`stream_answer(question: str, *, request_context: RequestContext, producer: Optional[AnswerProducer] = None) -> AsyncIterator[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `request_context` | `RequestContext` |  |  |
| `producer` | `Optional[AnswerProducer]` | `None` |  |

Returns: `AsyncIterator[str]`

## Alias `RequestContext`

Re-exported from [`parrot_tools.procedures.retrieval.RequestContext`](API-Reference-parrot_tools.procedures.retrieval).

## Alias `RetrievalResult`

Re-exported from [`parrot_tools.procedures.retrieval.RetrievalResult`](API-Reference-parrot_tools.procedures.retrieval).

## Class `ServiceUnavailable`

A dependency the release path requires (the audit store) failed; nothing was released.

## Alias `assemble_procedure`

Re-exported from [`parrot_tools.procedures.assembly.assemble_procedure`](API-Reference-parrot_tools.procedures.assembly).

## Attribute `logger`
