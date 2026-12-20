# parrot.memory.render

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/memory/render.py)

Provider-neutral rendering of a :class:`ConversationHistory` (FEAT-524).

This module is the **single** place that decides how stored conversation
turns become messages for an LLM.  ``AbstractBot`` calls :func:`render_history`
and hands the result to the client as ``history=``; the client only maps the
neutral :class:`HistoryMessage` list onto its provider's message shape (see
``AbstractClient._format_history``).

Design constraints (spec §2 "Data Models", §7 "Patterns to Follow"):

* :func:`render_history` is a **pure function** — same inputs always produce
  the same output, the input ``history``/views are never mutated, and
  nothing here performs I/O, computes an id, or touches a store.
* This is a **leaf module**: it imports only from :mod:`parrot.memory.abstract`
  at runtime (the :class:`~parrot.memory.compaction.models.TurnView` type is
  imported under ``TYPE_CHECKING`` only), never from the storage backends
  (``.redis`` / ``.file`` / ``.mem``) or from :mod:`parrot.memory.compaction`.
  That is what lets :mod:`parrot.clients` type against ``HistoryMessage``
  without dragging Redis, aiofiles or tiktoken into the client dependency set.
* Text only.  File attachments and provider-native ``tool_use`` /
  ``tool_result`` blocks are explicitly out of scope — ``ConversationTurn``
  does not store them.

This function is also the extension point per-turn compaction (FEAT-525)
uses: :func:`render_history`'s first parameter accepts either a
:class:`ConversationHistory` (unchanged, byte-identical output) or a
``Sequence[TurnView]`` produced by
:func:`parrot.memory.compaction.compact.compact_history`, in which case the
already-materialized ``assistant_suffix`` (tool activity / omission notices)
is appended to each assistant message before the usual merge/alternation
logic runs.

## Class `HistoryMessage`

A single rendered conversation message, provider-neutral and text-only.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `role` | `Literal['user', 'assistant']` |  |  |
| `content` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |
| `turn_id` | `Optional[str]` | `None` |  |
| `parts` | `Optional[Tuple[MessagePart, ...]]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `role` | `Literal['user', 'assistant']` |  | Either ``"user"`` or ``"assistant"``. |
| `content` | `str` |  | The message text. |
| `chatbot_id` | `Optional[str]` | `None` | The agent that produced the turn this message came from, or ``None`` for legacy turns written before attribution existed. When a message is the result of merging several turns, this is the ``chatbot_id`` of the first of them. |
| `turn_id` | `Optional[str]` | `None` | The originating :class:`~parrot.memory.ConversationTurn` id, under the same "first of a merged run" rule as ``chatbot_id``. |
| `parts` | `Optional[Tuple[MessagePart, ...]]` | `None` | Structured view of ``content``. Informational in Phase 1 — clients send ``content`` only. Merged messages concatenate their parts in order. ``None`` when compaction is disabled. |

## Function `render_history`

Render a conversation history (or turn views) into alternating messages.

`render_history(history: Union[Optional[ConversationHistory], Sequence['TurnView']], *, max_turns: Optional[int] = None, current_chatbot_id: Optional[str] = None, include_other_agents: bool = True, other_agent_label: str = '[agent:{chatbot_id}]') -> List[HistoryMessage]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `history` | `Union[Optional[ConversationHistory], Sequence['TurnView']]` |  | A :class:`ConversationHistory` to render, or a ``Sequence[TurnView]`` (e.g. from :func:`parrot.memory.compaction.compact.compact_history`). ``None`` or an empty history/sequence renders to ``[]``. For a view sequence, each view's ``assistant_suffix`` (already rendered tool activity / omission notices) is appended to its assistant message before the merge/alternation logic below; plain-history output is unaffected and byte-identical. |
| `max_turns` | `Optional[int]` | `None` | Keep only the most recent ``N`` turns. ``None`` keeps all. Values ``<= 0`` also render to ``[]``. Ignored for a view sequence — compaction already applied its own ceiling. |
| `current_chatbot_id` | `Optional[str]` | `None` | The agent doing the asking. Turns/views whose ``chatbot_id`` differs are considered *foreign*; one with ``chatbot_id is None`` (legacy, pre-attribution) is always treated as belonging to the current agent. When ``current_chatbot_id`` is ``None`` no turn is foreign. |
| `include_other_agents` | `bool` | `True` | When ``False``, foreign turns/views are dropped entirely. When ``True`` (the default) they are kept and their assistant text is prefixed with ``other_agent_label`` so the model can tell who said what — the crew/flow shared-history case. The label precedes both the assistant text and its suffix. |
| `other_agent_label` | `str` | `'[agent:{chatbot_id}]'` | Format string for the foreign-turn prefix; receives ``chatbot_id`` as its only field. |

Returns: `List[HistoryMessage]` — A list of :class:`HistoryMessage` with these guarantees: * roles strictly alternate; the list starts with ``"user"`` and ends
with ``"assistant"`` (or is empty); * consecutive same-role messages are merged with a blank line; * a turn/view whose assistant text is empty or whitespace-only
contributes nothing at all — never an empty assistant message,
and never rescued by a non-empty ``assistant_suffix``; * the input ``history``/views are not modified.
