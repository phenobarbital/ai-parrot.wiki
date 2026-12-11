# parrot.memory.abstract

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/memory/abstract.py)

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `CompactionCommit`

Re-exported from [`parrot.memory.compaction.models.CompactionCommit`](API-Reference-parrot.memory.compaction.models).

## Alias `CompactionState`

Re-exported from [`parrot.memory.compaction.models.CompactionState`](API-Reference-parrot.memory.compaction.models).

## Class `ConversationHistory`

Manages conversation history for a session - replaces ConversationSession.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |
| `turns` | `List[ConversationTurn]` | `list()` |  |
| `created_at` | `datetime` | `datetime.now()` |  |
| `updated_at` | `datetime` | `datetime.now()` |  |
| `metadata` | `Dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `user_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |
| `turns` | `List[ConversationTurn]` | `field(default_factory=list)` |  |
| `created_at` | `datetime` | `field(default_factory=datetime.now)` |  |
| `updated_at` | `datetime` | `field(default_factory=datetime.now)` |  |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` |  |

### Method `ConversationHistory.add_turn`

Add a new turn to the conversation history.

`add_turn(turn: ConversationTurn) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn` | `ConversationTurn` |  |  |

### Method `ConversationHistory.get_recent_turns`

Get the most recent turns for context.

`get_recent_turns(count: int = 5) -> List[ConversationTurn]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `count` | `int` | `5` |  |

Returns: `List[ConversationTurn]`

### Method `ConversationHistory.clear_turns`

Clear all turns from the conversation history.

`clear_turns() -> None`

### Method `ConversationHistory.to_dict`

Serialize conversation history to dictionary.

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `ConversationHistory.from_dict`

Deserialize conversation history from dictionary.

`from_dict(data: Dict[str, Any]) -> ConversationHistory`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `ConversationHistory`

## Class `ConversationMemory`

Abstract base class for conversation memory storage.

FEAT-525 turns ``add_turn`` into a concrete template method (the
FEAT-391 "concrete public, abstract private" pattern): every writer —
bot, ``ChatStorage`` cold tier, voice transcripts — gets Stage 0
(normalization), Stage 0.5 (token counting) and write-time oversize
offload for free. Backends implement the abstract :meth:`_store_turn`
only, persisting the turn **and** (when given) the updated
``metadata["compaction"]`` in one write.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `debug` | `bool` | `False` | Enables verbose per-history debug logging. |
| `token_counter` | `Optional[TokenCounter]` | `None` | The counter used for Stage 0.5. Defaults to :func:`parrot.memory.compaction.tokens.get_default_counter` on first use (lazy — never resolved unless needed). |
| `omission_store` | `Optional[OmissionStore]` | `None` | The store oversized tool outputs are offloaded to. Backends normally pass their own default; falling back to an :class:`InMemoryOmissionStore` here is a safety net, not the intended configuration. |
| `normalize` | `bool` | `True` | When ``False``, disables Stage 0 for this instance only; Stage 0.5 (token counting) stays always-on. |
| `oversize_tool_tokens` | `int` | `2000` | Write-time offload threshold, in tokens (same default as :class:`~parrot.memory.compaction.models.ContextBudget`). |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `token_counter` | `TokenCounter` | The Stage 0.5 token counter, resolved lazily on first use. |
| `omission_store` | `OmissionStore` | The store oversized tool outputs are offloaded to.  Backends should set ``self._omission_store`` in their own ``__init__`` to a store sharing their connection/root. This fallback exists so the property never raises, but an :class:`InMemoryOmissionStore` built here is unset-and-forget: it is process-local and lost on restart. |

### Method `ConversationMemory.omission_key`

Compose the omission-store scoping key for one session.

`omission_key(user_id: str, session_id: str, chatbot_id: Optional[str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Owner of the conversation. |
| `session_id` | `str` |  | Conversation session. |
| `chatbot_id` | `Optional[str]` |  | Agent attribution; ``None`` becomes ``"_default"``. |

Returns: `str` — ``"{chatbot_id}:{user_id}:{session_id}"``.

### Method `ConversationMemory.create_history`

Create a new conversation history.

`create_history(user_id: str, session_id: str, metadata: Optional[Dict[str, Any]] = None, chatbot_id: Optional[str] = None) -> ConversationHistory`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `ConversationHistory`

### Method `ConversationMemory.get_history`

Get a conversation history.

`get_history(user_id: str, session_id: str, chatbot_id: Optional[str] = None) -> Optional[ConversationHistory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `Optional[ConversationHistory]`

### Method `ConversationMemory.update_history`

Update a conversation history.

`update_history(history: ConversationHistory) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `history` | `ConversationHistory` |  |  |

### Method `ConversationMemory.add_turn`

Persist one turn: normalize, count, offload oversized outputs, write once.

Concrete template method (FEAT-525): normalizes (Stage 0, unless
``normalize=False``), counts tokens (Stage 0.5, always-on),
offloads any tool output above ``oversize_tool_tokens`` to the
omission store with a short preview left in the turn, then
delegates the single backend write to :meth:`_store_turn`. When
``compaction`` is given, folds it into the persisted
``metadata["compaction"]`` state (calibration EWMA, boundary,
``stage2_needed``) in the same write.

`add_turn(user_id: str, session_id: str, turn: ConversationTurn, chatbot_id: Optional[str] = None, *, compaction: Optional[CompactionCommit] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Owner of the conversation. |
| `session_id` | `str` |  | Conversation session. |
| `turn` | `ConversationTurn` |  | The turn to persist. Not mutated when ``normalize=True`` (the default) — Stage 0 rebinds ``turn`` to a new, normalized copy first, so the token-count and oversize- offload steps that follow only touch that copy. When the caller opts out with ``normalize=False``, that defensive copy is skipped and this method mutates the caller's own ``turn``/``ToolInvocation`` objects in place (stamps ``schema_version``/``token_count``, and rewrites ``inv.output``/``output_chars``/``omitted`` for any oversize output) — do not reuse a ``turn`` object across calls after opting out of normalization. |
| `chatbot_id` | `Optional[str]` | `None` | Agent attribution. |
| `compaction` | `Optional[CompactionCommit]` | `None` | The bot's commit for this round, or ``None`` for writers that do not participate in the budget round-trip (e.g. a partial-save on error, or the ``ChatStorage`` tier). |

### Method `ConversationMemory.install_history`

Stage ``turns`` through the ``add_turn`` steps, then install the complete history only if none exists.

Returns ``True`` when this call installed it, ``False`` when a history already existed (the caller then
reads the existing one). Never exposes a partial history. A history whose
``metadata['hydration']['state'] == 'pending'`` counts as absent: staged turns older than its first turn
are prepended atomically.

Custom ``ConversationMemory`` subclasses must now implement :meth:`_install_history`.

`install_history(user_id: str, session_id: str, turns: Sequence[ConversationTurn], chatbot_id: Optional[str] = None, *, metadata: Optional[Dict[str, Any]] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `turns` | `Sequence[ConversationTurn]` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

Returns: `bool`

### Method `ConversationMemory.report_usage`

Fold one (estimate, provider) observation into the calibration state, without writing a turn.

Standalone counterpart to the calibration folded into
:meth:`add_turn` via ``compaction=`` — used by partial-save paths
(e.g. ``ask_stream`` on error) and tests that need to update
calibration independently of a turn write.

`report_usage(user_id: str, session_id: str, *, estimated_prompt_tokens: int, provider_prompt_tokens: Optional[int], chatbot_id: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Owner of the conversation. |
| `session_id` | `str` |  | Conversation session. |
| `estimated_prompt_tokens` | `int` |  | The bot's own token estimate for the round. |
| `provider_prompt_tokens` | `Optional[int]` |  | The provider-reported prompt token count for the same round, when available. |
| `chatbot_id` | `Optional[str]` | `None` | Agent attribution. |

### Method `ConversationMemory.remove_turn`

Remove the turn ``turn_id`` from a stored history.

This default is a plain read-modify-write over :meth:`get_history` / :meth:`update_history`. It is
race-free for :class:`~parrot.memory.mem.InMemoryConversation`, whose ``get_history`` returns the live
object with no suspension point in between. A backend shared by concurrent writers overrides it with
one atomic write (``RedisConversation`` uses ``WATCH``/``MULTI``/``EXEC``), so a turn appended between
the read and the write is never overwritten.

`remove_turn(user_id: str, session_id: str, turn_id: str, chatbot_id: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Owner of the conversation. |
| `session_id` | `str` |  | Conversation session. |
| `turn_id` | `str` |  | The turn to drop. |
| `chatbot_id` | `Optional[str]` | `None` | Agent key segment. |

Returns: `bool` — ``True`` when this call removed the turn; ``False`` when there is no history or it holds no such turn.

### Method `ConversationMemory.clear_history`

Clear a conversation history.

`clear_history(user_id: str, session_id: str, chatbot_id: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

### Method `ConversationMemory.list_sessions`

List all session IDs for a user.

`list_sessions(user_id: str, chatbot_id: Optional[str] = None) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `List[str]`

### Method `ConversationMemory.delete_history`

Delete a conversation history entirely.

`delete_history(user_id: str, session_id: str, chatbot_id: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `bool`

## Class `ConversationTurn`

Represents a single turn in a conversation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_id` | `str` |  |  |
| `user_id` | `str` |  |  |
| `user_message` | `str` |  |  |
| `assistant_response` | `str` |  |  |
| `context_used` | `Optional[str]` | `None` |  |
| `tools_used` | `List[str]` | `list()` |  |
| `timestamp` | `datetime` | `datetime.now()` |  |
| `metadata` | `Dict[str, Any]` | `dict()` |  |
| `chatbot_id` | `Optional[str]` | `None` |  |
| `tool_invocations` | `List[ToolInvocation]` | `list()` |  |
| `error` | `Optional[str]` | `None` |  |
| `token_count` | `Optional[TokenCount]` | `None` |  |
| `state` | `TurnState` | `TurnState.RAW` |  |
| `schema_version` | `int` | `1` |  |
| `norm_version` | `Optional[str]` | `None` |  |
| `sequence` | `Optional[int]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_id` | `str` |  |  |
| `user_id` | `str` |  |  |
| `user_message` | `str` |  |  |
| `assistant_response` | `str` |  |  |
| `context_used` | `Optional[str]` | `None` |  |
| `tools_used` | `List[str]` | `field(default_factory=list)` |  |
| `timestamp` | `datetime` | `field(default_factory=datetime.now)` |  |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` |  |
| `chatbot_id` | `Optional[str]` | `None` |  |
| `tool_invocations` | `List[ToolInvocation]` | `field(default_factory=list)` |  |
| `error` | `Optional[str]` | `None` |  |
| `token_count` | `Optional[TokenCount]` | `None` |  |
| `state` | `TurnState` | `TurnState.RAW` |  |
| `schema_version` | `int` | `1` |  |
| `norm_version` | `Optional[str]` | `None` |  |
| `sequence` | `Optional[int]` | `None` |  |

### Method `ConversationTurn.to_dict`

Serialize turn to dictionary.

`to_dict() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `ConversationTurn.from_dict`

Deserialize turn from dictionary.

`from_dict(data: Dict[str, Any]) -> ConversationTurn`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `ConversationTurn`

### Method `ConversationTurn.from_ai_message`

Build a turn from the ``AIMessage`` a bot round produced.

This is the canonical constructor used by
``AbstractBot.save_conversation_turn`` call sites (FEAT-524). Before
this existed every bot entry point hand-rolled its own turn with
slightly different metadata keys; routing through here gives every
persisted turn one shape.

`from_ai_message(*, user_message: str, response: AIMessage, user_id: str, chatbot_id: str, context_used: Optional[str] = None, turn_id: Optional[str] = None, assistant_text: Optional[str] = None, error: Optional[str] = None, tool_invocations: Optional[List[ToolInvocation]] = None) -> ConversationTurn`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_message` | `str` |  | The user's text for this round. |
| `response` | `AIMessage` |  | The final :class:`~parrot.models.responses.AIMessage` returned by the bot — i.e. *after* guardrails, redaction and formatting, not the raw client output. |
| `user_id` | `str` |  | Owner of the conversation. |
| `chatbot_id` | `str` |  | The agent producing the turn. Must be the bot's ``memory_key_id`` — attribution and storage key must agree. |
| `context_used` | `Optional[str]` | `None` | Optional retrieval context string used this round. |
| `turn_id` | `Optional[str]` | `None` | Explicit turn id. Defaults to ``response.turn_id``, then to a fresh uuid4. |
| `assistant_text` | `Optional[str]` | `None` | Overrides the assistant text taken from ``response``. Used by the streaming partial-save path, where the accumulated text is authoritative and the ``AIMessage`` is synthesized after the fact. |
| `error` | `Optional[str]` | `None` | Round-level failure text (FEAT-525). Condensed by Stage 0 rule 5 when the turn is normalized; never omitted. |
| `tool_invocations` | `Optional[List[ToolInvocation]]` | `None` | Captured invocations to persist INSTEAD OF deriving them from ``response.tool_calls`` (FEAT-538). When the task-memory observer watched this turn it already holds the canonical record of every dispatch — including the ones that never produced a ``tool_call`` because they were denied, cancelled or never executed. Passing them here *replaces* the derivation rather than adding to it, which is what stops an observed turn listing each call twice. ``None`` keeps the legacy conversion, so an unobserved turn is byte-identical to before. |

Returns: `ConversationTurn` — A fully populated :class:`ConversationTurn`.

## Alias `InMemoryOmissionStore`

Re-exported from [`parrot.memory.compaction.omission.InMemoryOmissionStore`](API-Reference-parrot.memory.compaction.omission).

## Alias `OmissionStore`

Re-exported from [`parrot.memory.compaction.omission.OmissionStore`](API-Reference-parrot.memory.compaction.omission).

## Alias `TokenCount`

Re-exported from [`parrot.memory.compaction.models.TokenCount`](API-Reference-parrot.memory.compaction.models).

## Alias `TokenCounter`

Re-exported from [`parrot.memory.compaction.tokens.TokenCounter`](API-Reference-parrot.memory.compaction.tokens).

## Alias `ToolInvocation`

Re-exported from [`parrot.memory.compaction.models.ToolInvocation`](API-Reference-parrot.memory.compaction.models).

## Alias `ToolStatus`

Re-exported from [`parrot.memory.compaction.models.ToolStatus`](API-Reference-parrot.memory.compaction.models).

## Alias `TurnState`

Re-exported from [`parrot.memory.compaction.models.TurnState`](API-Reference-parrot.memory.compaction.models).

## Alias `apply_commit`

Re-exported from [`parrot.memory.compaction.budget.apply_commit`](API-Reference-parrot.memory.compaction.budget).

## Alias `apply_usage`

Re-exported from [`parrot.memory.compaction.budget.apply_usage`](API-Reference-parrot.memory.compaction.budget).

## Function `is_hydration_pending`

``True`` when ``metadata['hydration']['state'] == 'pending'`` (an install may still merge into it).

`is_hydration_pending(metadata: Optional[Dict[str, Any]]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metadata` | `Optional[Dict[str, Any]]` |  |  |

Returns: `bool`

## Function `merge_pending_history`

Prepend the hydrated turns older than ``existing``'s first turn; clear the pending marker.

Pure and idempotent. Hydrated turns whose ``turn_id`` already exists, or that are not strictly older than the
first existing turn, are dropped. Other metadata keys of ``existing`` (e.g. ``compaction``) are preserved.
Neither input is mutated.

`merge_pending_history(existing: ConversationHistory, hydrated: ConversationHistory) -> ConversationHistory`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `existing` | `ConversationHistory` |  |  |
| `hydrated` | `ConversationHistory` |  |  |

Returns: `ConversationHistory`

## Function `turn_order_key`

Chronological sort key: ``(UTC timestamp, sequence or 0, turn_id)``.

A naive timestamp is treated as UTC (spec FEAT-886 §7). Never raises on mixed naive/aware input.

`turn_order_key(turn: ConversationTurn) -> Tuple[datetime, int, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn` | `ConversationTurn` |  |  |

Returns: `Tuple[datetime, int, str]`
