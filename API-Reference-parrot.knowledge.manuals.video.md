# parrot.knowledge.manuals.video

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/manuals/video.py)

Video segment alignment: whisper blocks to steps (FEAT-601 M7).

## Class `AlignmentJudgement`

A model judgement for an unaligned step.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `step_id` | `str` |  |  |
| `block_ids` | `list[int]` |  |  |
| `confidence` | `float` |  |  |
| `model` | `str` | `''` |  |
| `judged_at` | `datetime` |  |  |

## Class `AlignmentReport`

Summary of one video alignment run.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `str` |  |  |
| `steps` | `int` |  |  |
| `aligned` | `int` |  |  |
| `judged` | `int` |  |  |
| `coverage` | `float` |  |  |
| `overview_only` | `bool` |  |  |
| `warnings` | `list[str]` |  |  |

## Attribute `DEFAULT_THRESHOLD`

## Class `JudgementDraft`

Structured-output schema of the single judged-tail call.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `judgements` | `list[AlignmentJudgement]` |  |  |

## Class `JudgementLog`

JSON-file log of judged ``(uri, step_id)`` pairs.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |

### Method `JudgementLog.judged`

Return step IDs already judged for a video URI.

`judged(uri: str) -> set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `str` |  |  |

Returns: `set[str]`

### Method `JudgementLog.record`

Merge judgements for a URI without discarding previous entries.

`record(uri: str, judgements: Sequence[AlignmentJudgement]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `str` |  |  |
| `judgements` | `Sequence[AlignmentJudgement]` |  |  |

### Method `JudgementLog.reset`

Discard all previous judgements for a URI.

`reset(uri: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `str` |  |  |

## Alias `ManualCard`

Re-exported from [`parrot.knowledge.manuals.models.ManualCard`](API-Reference-parrot.knowledge.manuals.models).

## Alias `MediaLink`

Re-exported from [`parrot.knowledge.manuals.models.MediaLink`](API-Reference-parrot.knowledge.manuals.models).

## Alias `MediaRef`

Re-exported from [`parrot.knowledge.manuals.models.MediaRef`](API-Reference-parrot.knowledge.manuals.models).

## Attribute `OVERVIEW_COVERAGE_THRESHOLD`

## Class `SegmentAlignment`

One aligned step-to-transcript time range.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `step_id` | `str` |  |  |
| `block_ids` | `list[int]` |  |  |
| `t_start` | `float` |  |  |
| `t_end` | `float` |  |  |
| `score` | `float` |  |  |
| `method` | `Literal['bm25', 'ordinal', 'judged']` |  |  |

## Alias `Step`

Re-exported from [`parrot.knowledge.manuals.models.Step`](API-Reference-parrot.knowledge.manuals.models).

## Class `TranscriptBlock`

A timestamped Whisper transcript block.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `int` |  |  |
| `start_seconds` | `float` |  |  |
| `end_seconds` | `float` |  |  |
| `text` | `str` |  |  |

## Function `align_deterministic`

Align steps using BM25 while preserving transcript order.

`align_deterministic(steps: Sequence[Step], blocks: Sequence[TranscriptBlock], *, threshold: float = DEFAULT_THRESHOLD) -> tuple[list[SegmentAlignment], list[Step]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `steps` | `Sequence[Step]` |  | Steps in their display order. |
| `blocks` | `Sequence[TranscriptBlock]` |  | Timestamped transcript blocks. |
| `threshold` | `float` | `DEFAULT_THRESHOLD` | Per-step normalized BM25 score required for an alignment. |

Returns: `tuple[list[SegmentAlignment], list[Step]]` — A pair of ordered alignments and steps that did not receive a segment.

## Function `align_video`

Align a video transcript to all card procedures.

`align_video(card: ManualCard, *, uri: str, transcript: Mapping[str, Any], adapter: Any | None, judgement_log: JudgementLog, force: bool = False) -> tuple[list[MediaRef], list[MediaLink], AlignmentReport]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ManualCard` |  | Manual card whose procedure steps are alignment candidates. |
| `uri` | `str` |  | Original video URI. |
| `transcript` | `Mapping[str, Any]` |  | Whisper-style transcript mapping. |
| `adapter` | `Any \| None` |  | Optional structured-output adapter for the judged tail. |
| `judgement_log` | `JudgementLog` |  | Persistent URI/step judgement bookkeeping. |
| `force` | `bool` | `False` | Whether to reset prior judgement bookkeeping before judging. |

Returns: `tuple[list[MediaRef], list[MediaLink], AlignmentReport]` — Index-aligned media references and links plus an alignment report.

## Function `blocks_from_transcript`

Convert Whisper chunks into a common typed block representation.

`blocks_from_transcript(transcript: Mapping[str, Any]) -> list[TranscriptBlock]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `transcript` | `Mapping[str, Any]` |  | Whisper-style mapping containing a ``chunks`` sequence. |

Returns: `list[TranscriptBlock]` — Timestamped blocks, excluding chunks without complete timestamps.

## Function `judge_alignment`

Judge all unaligned candidates in one structured LLM call.

`judge_alignment(adapter: Any, steps: Sequence[Step], blocks: Sequence[TranscriptBlock], *, judged: set[str], model_name: str = '') -> list[AlignmentJudgement]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `adapter` | `Any` |  | Object exposing asynchronous ``ask_structured``. |
| `steps` | `Sequence[Step]` |  | Unaligned candidate steps. |
| `blocks` | `Sequence[TranscriptBlock]` |  | Candidate transcript blocks. |
| `judged` | `set[str]` |  | Step IDs already judged for this URI. |
| `model_name` | `str` | `''` | Model name retained in returned log entries when absent. |

Returns: `list[AlignmentJudgement]` — Only judgements that reference provided step and block IDs.

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).

## Attribute `logger`
