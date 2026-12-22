# parrot_tools.procedures.verifier

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/procedures/verifier.py)

Blocking completeness + evidence verification for procedure answers (FEAT-601 M10, R2).

Unlike the contracts ``CitationVerifier`` (which drops unsupported claims), a missing required step,
an unsupported critical field or an unresolvable citation BLOCKS release: ``answer_kind="incomplete"``.

## Alias `AssembledProcedure`

Re-exported from [`parrot_tools.procedures.assembly.AssembledProcedure`](API-Reference-parrot_tools.procedures.assembly).

## Class `EvidenceReader`

Reads one archived section of a manual revision (satisfied by ``ManualLibrary``, TASK-3713).

### Method `EvidenceReader.load_section`

`load_section(manual_id: str, version_n: int, node_id: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |
| `version_n` | `int` |  |  |
| `node_id` | `str` |  |  |

Returns: `Optional[str]`

## Class `ProcedureVerifier`

Verify an assembled procedure against the archived revision; block on any gap.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `catalog` | `Any` |  | The tenant-bound manual catalog (kept for parity with contracts; card lookups only). |
| `evidence` | `Any` |  | An :class:`EvidenceReader` (e.g. ``ManualLibrary``) over the archived revisions. |
| `allowed_revision` | `ManualVersion` |  | The only revision citations may come from. |

### Method `ProcedureVerifier.verify`

Return a released answer or an ``incomplete`` one with no steps.

`verify(assembled: AssembledProcedure, *, draft_prose: str, kind: ProcedureAnswerKind, pattern: str | None) -> VerificationOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `assembled` | `AssembledProcedure` |  |  |
| `draft_prose` | `str` |  |  |
| `kind` | `ProcedureAnswerKind` |  |  |
| `pattern` | `str \| None` |  |  |

Returns: `VerificationOutcome`

Raises:

- `ValueError` — When ``kind`` is not one this gate handles (procedure/step/prerequisites).

## Class `RejectedCitation`

One citation that did not resolve, and why.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |
| `node_id` | `str` |  |  |
| `reason` | `str` |  |  |

## Class `VerificationOutcome`

The answer that may be released, plus everything that blocked or was dropped.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `answer` | `ProcedureAnswer` |  |  |
| `rejected` | `list[RejectedCitation]` |  |  |
| `blocked_reason` | `str \| None` | `None` |  |
| `dropped_claims` | `list[str]` |  |  |

## Attribute `logger`
