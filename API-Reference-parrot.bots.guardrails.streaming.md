# parrot.bots.guardrails.streaming

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/bots/guardrails/streaming.py)

Streaming adapter contract for output guardrails.

A ``StreamingGuardrail`` lets a TRANSFORM-capable output guardrail run on
individual chunks emitted by ``ask_stream`` while still producing the same
result a non-streaming ``check()`` call would produce on the fully
concatenated content.

## Class `StreamingGuardrail`

Adapter contract for guardrails that operate on streamed chunks.

Implementations may buffer content across ``feed()`` calls (e.g. to
avoid splitting a secret or PII span across chunk boundaries) and must
release any withheld content in ``flush()`` once the stream ends.

Invariant: the concatenation of every non-empty ``feed()`` return value
plus the final ``flush()`` return value must equal what a non-streaming
``Guardrail.check()`` transform would produce on the fully concatenated
input.

### Method `StreamingGuardrail.feed`

Process one streamed chunk.

`feed(chunk: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chunk` | `str` |  | The next chunk of output text. |

Returns: `str` — The portion of (possibly transformed) text safe to emit now. Returns ``""`` while content is being withheld/buffered.

### Method `StreamingGuardrail.flush`

Release any content withheld by prior ``feed()`` calls.

`flush() -> str`

Returns: `str` — The remaining (possibly transformed) text to emit at stream end.
