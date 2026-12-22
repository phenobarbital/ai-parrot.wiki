# parrot.memory.compaction.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/memory/compaction/models.py)

Data models for per-turn conversation compaction (FEAT-525).

This module is a **leaf module**: it imports stdlib, ``orjson`` and the stdlib-only
:mod:`parrot.memory.parts`. It
must NEVER import :mod:`parrot.memory.abstract` — the dependency runs the
other way (``abstract.py`` imports these models). All models except
:class:`ToolInvocation` are frozen dataclasses; ``ToolInvocation`` is mutated
in place by the write-time offload performed by
``ConversationMemory.add_turn`` (see spec Sec 2).

Pydantic is deliberately not used here: :class:`~parrot.memory.abstract.
ConversationTurn` and :class:`~parrot.memory.abstract.ConversationHistory`
are stdlib dataclasses with hand-written ``to_dict``/``from_dict``, and these
compaction models round-trip through the same ``orjson`` path without
introducing a second serializer.

## Attribute `CALIBRATION_MAX`

Type: `float`

## Attribute `CALIBRATION_MIN`

Type: `float`

## Class `CompactionCommit`

What the bot hands to ``save_conversation_turn`` after the round.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt_estimate` | `int` |  |  |
| `boundary_turn_id` | `Optional[str]` |  |  |
| `stage2_needed` | `bool` |  |  |
| `history_estimate` | `int` | `0` |  |
| `dropped_turns` | `int` | `0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt_estimate` | `int` |  | ``tokens(rendered history) + tokens(system_prompt) + tokens(prompt)``. |
| `boundary_turn_id` | `Optional[str]` |  | The new monotonic boundary. |
| `stage2_needed` | `bool` |  | Whether Stage 2 is needed for this session. |
| `history_estimate` | `int` | `0` | Telemetry only — the compacted history's total estimated size. Ignored by :func:`apply_commit`; populated by ``AbstractBot.save_conversation_turn`` to feed ``Stage2CompactionNeededEvent`` without a second channel. |
| `dropped_turns` | `int` | `0` | Telemetry only — count of turns dropped by the last compaction pass. Ignored by :func:`apply_commit`. |

## Class `CompactionResult`

Output of :func:`parrot.memory.compaction.compact.compact_history`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `views` | `Tuple[TurnView, ...]` |  |  |
| `omissions` | `Tuple[Omission, ...]` |  |  |
| `history_estimate` | `int` |  |  |
| `boundary_turn_id` | `Optional[str]` |  |  |
| `stage2_needed` | `bool` |  |  |
| `dropped_turn_ids` | `Tuple[str, ...]` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `views` | `Tuple[TurnView, ...]` |  |  |
| `omissions` | `Tuple[Omission, ...]` |  |  |
| `history_estimate` | `int` |  |  |
| `boundary_turn_id` | `Optional[str]` |  |  |
| `stage2_needed` | `bool` |  |  |
| `dropped_turn_ids` | `Tuple[str, ...]` |  |  |

## Class `CompactionState`

Persisted as ``history.metadata["compaction"]``.

This is the ONLY compaction state ever persisted; pruned forms are
never stored (spec G2/C2).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tokenizer` | `str` |  |  |
| `calibration` | `float` | `1.0` |  |
| `samples` | `int` | `0` |  |
| `boundary_turn_id` | `Optional[str]` | `None` |  |
| `stage2_needed` | `bool` | `False` |  |
| `updated_at` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tokenizer` | `str` |  |  |
| `calibration` | `float` | `1.0` |  |
| `samples` | `int` | `0` |  |
| `boundary_turn_id` | `Optional[str]` | `None` |  |
| `stage2_needed` | `bool` | `False` |  |
| `updated_at` | `Optional[str]` | `None` |  |

### Method `CompactionState.to_dict`

Serialize this state to a plain dict.

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `CompactionState.from_dict`

Deserialize a state from a dict, tolerant of missing keys.

`from_dict(data: Dict[str, Any]) -> 'CompactionState'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `'CompactionState'`

## Class `ContextBudget`

Token budget and retention configuration for one bot/agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `window` | `int` |  |  |
| `reserve_output` | `int` | `8192` |  |
| `reserve_fixed` | `int` | `4096` |  |
| `high_watermark` | `float` | `0.8` |  |
| `low_watermark` | `float` | `0.6` |  |
| `max_turns` | `int` | `30` |  |
| `verbatim_tokens` | `int` | `15000` |  |
| `min_verbatim_turns` | `int` | `2` |  |
| `oversize_tool_tokens` | `int` | `2000` |  |
| `tool_activity_limit` | `Limit` | `Limit()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `window` | `int` |  | The provider's context window, from ``MODEL_WINDOWS`` when the model is known, else :data:`FALLBACK_WINDOW`. |
| `reserve_output` | `int` | `8192` | Tokens reserved for the model's own output. |
| `reserve_fixed` | `int` | `4096` | Tokens reserved for the system prompt, tool schemas and provider framing allowance. |
| `high_watermark` | `float` | `0.8` | Fraction of ``available`` the pruned tier may fill. |
| `low_watermark` | `float` | `0.6` | Reserved for Stage 2 (target after summarization); unused by the deterministic three-tier walk. |
| `max_turns` | `int` | `30` | Unified safety ceiling on the number of turns considered (was ``AbstractBot`` 50 / ``Chatbot`` 5 before this feature). |
| `verbatim_tokens` | `int` | `15000` | Cumulative token budget for the verbatim (RAW) tier. |
| `min_verbatim_turns` | `int` | `2` | Minimum number of turns kept verbatim, regardless of size. |
| `oversize_tool_tokens` | `int` | `2000` | Any tool output above this size is pruned from every turn but the newest, even inside the verbatim tier. |
| `tool_activity_limit` | `Limit` | `field(default_factory=Limit)` | Bound applied when rendering the RAW ``<tool-activity>`` block. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `available` | `int` | Tokens available for history after reserves (never negative). |

## Attribute `EWMA_ALPHA`

Type: `float`

## Attribute `FALLBACK_WINDOW`

Type: `int`

## Class `Limit`

Bound on the RAW ``<tool-activity>`` block.

Keeps a chatty recent turn from blowing the whole budget by itself.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_invocations` | `int` | `12` |  |
| `max_input_chars` | `int` | `200` |  |
| `max_output_chars` | `int` | `400` |  |
| `max_block_tokens` | `int` | `1500` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_invocations` | `int` | `12` |  |
| `max_input_chars` | `int` | `200` |  |
| `max_output_chars` | `int` | `400` |  |
| `max_block_tokens` | `int` | `1500` |  |

## Alias `MessagePart`

Re-exported from [`parrot.memory.parts.MessagePart`](API-Reference-parrot.memory.parts).

## Class `Omission`

A piece of content offloaded from a turn to the omission store.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content_id` | `str` |  |  |
| `content` | `str` |  |  |
| `turn_id` | `str` |  |  |
| `tool_name` | `str` |  |  |
| `field` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `content_id` | `str` |  |  |
| `content` | `str` |  |  |
| `turn_id` | `str` |  |  |
| `tool_name` | `str` |  |  |
| `field` | `str` |  |  |

## Class `TokenCount`

Per-turn token accounting.

``context_used`` is deliberately NOT counted here (spec decision).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user` | `int` |  |  |
| `assistant` | `int` |  |  |
| `tools` | `int` |  |  |
| `total` | `int` |  |  |
| `tokenizer` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user` | `int` |  |  |
| `assistant` | `int` |  |  |
| `tools` | `int` |  |  |
| `total` | `int` |  |  |
| `tokenizer` | `str` |  |  |

### Method `TokenCount.to_dict`

Serialize this token count to a plain dict.

`to_dict() -> Dict[str, int | str]`

Returns: `Dict[str, int | str]`

### Method `TokenCount.from_dict`

Deserialize a token count from a dict.

`from_dict(data: Dict[str, Any]) -> 'TokenCount'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `'TokenCount'`

## Class `ToolInvocation`

One tool call captured from ``AIMessage.tool_calls``.

See ``parrot/models/basic.py:23-30`` for the source ``ToolCall`` shape.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `input` | `Dict[str, Any]` |  |  |
| `output` | `Optional[str]` | `None` |  |
| `status` | `ToolStatus` | `ToolStatus.COMPLETED` |  |
| `error` | `Optional[str]` | `None` |  |
| `elapsed_ms` | `Optional[int]` | `None` |  |
| `output_chars` | `Optional[int]` | `None` |  |
| `omitted` | `Dict[str, str]` | `dict()` |  |
| `wm_key` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  | Name of the invoked tool. |
| `input` | `Dict[str, Any]` |  | Canonical (``orjson`` ``OPT_SORT_KEYS``) arguments after Stage 0 normalization. |
| `output` | `Optional[str]` | `None` | Full text, or the short preview left behind once the original output has been offloaded to the omission store. |
| `status` | `ToolStatus` | `ToolStatus.COMPLETED` | Whether the invocation completed or errored. |
| `error` | `Optional[str]` | `None` | Condensed error/traceback text. Never omitted (spec G7/C7). |
| `elapsed_ms` | `Optional[int]` | `None` | Wall-clock duration of the invocation, in milliseconds. |
| `output_chars` | `Optional[int]` | `None` | Length of the ORIGINAL output, captured before any offload so the preview notice can report the true size. |
| `omitted` | `Dict[str, str]` | `field(default_factory=dict)` | Maps a field name (``"output"`` is the only one used in v1) to the ``content_id`` ("om_...") it was offloaded to. |
| `wm_key` | `Optional[str]` | `None` | The FEAT-380 working-memory tee key copied from ``result["_tee"]["key"]`` when the tool result carries one. |

### Method `ToolInvocation.to_dict`

Serialize this invocation to a plain dict.

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `ToolInvocation.from_dict`

Deserialize an invocation from a dict, tolerant of missing keys.

`from_dict(data: Dict[str, Any]) -> 'ToolInvocation'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `'ToolInvocation'`

## Class `ToolStatus`

Outcome of a single tool invocation.

## Class `TurnState`

Lifecycle state of a conversation turn.

Storage always writes ``RAW`` in v1. ``PRUNED`` is a view-only state
produced by :func:`parrot.memory.compaction.compact.compact_history`.
``SUMMARIZED`` is reserved for Stage 2 (LLM summary turns) and is never
produced by this feature.

## Class `TurnView`

Materialized text for one turn.

``render_history`` only concatenates ``user_text`` and
``assistant_text + assistant_suffix`` — it never re-derives them.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` |  |  |
| `user_text` | `str` |  |  |
| `assistant_text` | `str` |  |  |
| `assistant_suffix` | `str` |  |  |
| `state` | `TurnState` |  |  |
| `estimated_tokens` | `int` |  |  |
| `parts` | `Optional[Tuple[MessagePart, ...]]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` |  |  |
| `user_text` | `str` |  |  |
| `assistant_text` | `str` |  |  |
| `assistant_suffix` | `str` |  |  |
| `state` | `TurnState` |  |  |
| `estimated_tokens` | `int` |  |  |
| `parts` | `Optional[Tuple[MessagePart, ...]]` | `None` |  |
