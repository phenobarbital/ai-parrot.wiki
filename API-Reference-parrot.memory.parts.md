# parrot.memory.parts

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/memory/parts.py)

Structured message parts and the one canonical text formatter (FEAT-886 M16).

Leaf module: stdlib only. ``compaction`` produces already-budgeted parts and the text derived from them with
:func:`render_parts_text`; ``render_history`` carries both. Phase 1 sends only the text to providers.

## Class `MessagePart`

One structured piece of a rendered message.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['text', 'tool_use', 'tool_result']` |  |  |
| `content` | `str` |  |  |
| `tool_name` | `Optional[str]` | `None` |  |
| `tool_call_id` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['text', 'tool_use', 'tool_result']` |  | ``"text"``, ``"tool_use"`` (an invocation header line) or ``"tool_result"`` (its body). |
| `content` | `str` |  | The rendered text of this part. |
| `tool_name` | `Optional[str]` | `None` | The tool a ``tool_use`` / ``tool_result`` part belongs to. |
| `tool_call_id` | `Optional[str]` | `None` | Always ``None`` in Phase 1 (``ToolInvocation`` has no call id). |

## Attribute `TOOL_ACTIVITY_CLOSE`

## Attribute `TOOL_ACTIVITY_OPEN`

## Function `render_parts_text`

The ONE canonical text rendering of tool parts.

For the same invocations it returns exactly the string ``assistant_suffix`` holds today.

`render_parts_text(parts: Sequence[MessagePart]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `parts` | `Sequence[MessagePart]` |  | Ordered parts of one turn's tool activity (``tool_use`` / ``tool_result`` / ``text``). |

Returns: `str` — ``""`` for no parts; otherwise the ``<tool-activity>`` block followed by any trailer text parts.
