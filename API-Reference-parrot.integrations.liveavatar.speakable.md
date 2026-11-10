# parrot.integrations.liveavatar.speakable

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-integrations/src/parrot/integrations/liveavatar/speakable.py)

Speakable-text flattener and sentence segmenter (FEAT-242 Phase A — Module 4).

Converts markdown chunks streamed from the agent into speakable plaintext and
segments them into complete sentences for per-sentence streaming TTS.

**Shared with Phase C (FEAT-243).**

No avatar or TTS imports — this is a pure text utility (stdlib only).

Flattening strips:
- Code fences (``` ... ```)
- Inline code (` ... `)
- Tables (| col | ... |)
- Markdown headings (#, ##, …)
- Emphasis markers (*, **, _, __)
- List bullets (-, *, +, 1.)
- Links — keeps link text, drops URL (``[text](url)`` → ``text``)
- HTML tags (basic strip)
- Horizontal rules (---, ***, ___)

Sentence segmentation:
- Accumulates chunks across ``feed()`` calls.
- Emits a sentence only when terminal punctuation (.!?) is seen followed by
  whitespace or the end of the buffer.
- ``flush()`` emits any remaining buffered content as a final sentence.

## Class `SpeakableFlattener`

Incremental markdown→speakable-text flattener with sentence segmentation.

Maintains an internal buffer that accumulates across ``feed()`` calls.
A sentence is only emitted once terminal punctuation is detected.

Example::

    f = SpeakableFlattener()
    sentences = f.feed("Hello wor") + f.feed("ld. How are you?")
    # sentences == ["Hello world.", "How are you?"]
    rest = f.flush()   # any trailing content

### Method `SpeakableFlattener.feed`

Accumulate ``chunk`` and return any newly completed sentences.

A sentence is considered complete when terminal punctuation (``.``,
``!``, ``?``) is followed by whitespace (or a quote/bracket + ws).
The terminal punctuation is included in the emitted sentence.

`feed(chunk: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `chunk` | `str` |  | Next partial text chunk from ``ask_stream()``. |

Returns: `List[str]` — A (possibly empty) list of complete speakable sentences.

### Method `SpeakableFlattener.flush`

Return all remaining buffered text as a final sentence.

Cleans and returns whatever is left in the buffer, regardless of
whether it ends with terminal punctuation.

`flush() -> List[str]`

Returns: `List[str]` — A list containing the cleaned trailing text if non-empty, otherwise an empty list.
