# parrot.knowledge.pageindex.framing

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/pageindex/framing.py)

Frame document text as quoted data before it enters a prompt (FEAT-840).

## Attribute `DATA_FRAMING_INSTRUCTION`

## Alias `SegmentRead`

Re-exported from [`parrot.knowledge.pageindex.segments.SegmentRead`](API-Reference-parrot.knowledge.pageindex.segments).

## Function `frame_segments`

Wrap ``reads`` in ``<document_text source=…>`` with one ``<segment …>`` per read.

`frame_segments(reads: Sequence[SegmentRead], *, source: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reads` | `Sequence[SegmentRead]` |  |  |
| `source` | `str` |  |  |

Returns: `str`

## Function `frame_text`

Same wrapper for unsegmented text (legacy bodies).

`frame_text(text: str, *, source: str, flagged: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `source` | `str` |  |  |
| `flagged` | `bool` | `False` |  |

Returns: `str`
