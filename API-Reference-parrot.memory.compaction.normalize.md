# parrot.memory.compaction.normalize

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/memory/compaction/normalize.py)

Stage 0 normalization for conversation turns (FEAT-525).

All functions are pure, synchronous, and depend on stdlib + ``orjson``
only. They make stored bytes canonical so token counts are stable,
content ids are stable across writers, and tracebacks do not dominate a
turn.

``normalize_turn(normalize_turn(t)) == normalize_turn(t)`` is a tested
property (idempotence).

## Alias `ConversationTurn`

Re-exported from [`parrot.memory.abstract.ConversationTurn`](API-Reference-parrot.memory.abstract).

## Attribute `NORM_VERSION`

Type: `str`

## Alias `ToolInvocation`

Re-exported from [`parrot.memory.compaction.models.ToolInvocation`](API-Reference-parrot.memory.compaction.models).

## Function `canonical_json_text`

Rewrite ``text`` as canonical (key-sorted) JSON if it is a JSON object/array.

`canonical_json_text(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The candidate JSON text. |

Returns: `str` — The canonical JSON text when ``text.strip()`` parses to a ``dict`` or ``list``; otherwise ``text`` unchanged (scalars like ``"42"`` or ``"true"`` are left alone).

## Function `condense_traceback`

Condense a Python traceback to its header, last frames, and exception line.

`condense_traceback(text: str, *, keep_frames: int = 3) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The candidate traceback text. |
| `keep_frames` | `int` | `3` | Number of trailing ``File "..."`` frame blocks to keep. |

Returns: `str` — The condensed text when ``text`` contains a traceback header; otherwise ``text`` unchanged. The final exception line is always kept verbatim so errors stay searchable (spec C7).

## Function `normalize_invocation`

Return a new :class:`ToolInvocation` with normalized text fields.

`normalize_invocation(inv: ToolInvocation) -> ToolInvocation`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `inv` | `ToolInvocation` |  | The invocation to normalize. |

Returns: `ToolInvocation` — A new ``ToolInvocation``: ``input`` canonicalized (rule 4); ``output`` through :func:`normalize_text` then func:`canonical_json_text`; ``error`` through func:`normalize_text` then :func:`condense_traceback`. All other fields are copied unchanged.

## Function `normalize_text`

Apply normalization rules 1-3 to a string, in order.

`normalize_text(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The raw text to normalize. |

Returns: `str` — The normalized text.

## Function `normalize_turn`

Return a new, normalized :class:`ConversationTurn`.

Never mutates ``turn``. Idempotent:
``normalize_turn(normalize_turn(t)) == normalize_turn(t)``.

`normalize_turn(turn: ConversationTurn) -> ConversationTurn`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn` | `ConversationTurn` |  | The turn to normalize. |

Returns: `ConversationTurn` — A new turn with ``user_message``, ``assistant_response`` and ``context_used`` run through :func:`normalize_text`; ``error`` run through :func:`normalize_text` then func:`condense_traceback`; every invocation normalized via func:`normalize_invocation`; ``norm_version`` stamped to data:`NORM_VERSION`.
