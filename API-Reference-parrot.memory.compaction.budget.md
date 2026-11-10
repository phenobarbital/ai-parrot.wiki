# parrot.memory.compaction.budget

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/memory/compaction/budget.py)

Budget resolution and calibration math for per-turn conversation compaction (FEAT-525).

``MODEL_WINDOWS`` did not exist anywhere in the repo before this feature;
this module creates the per-model context-window table together with the
pure calibration functions that both ``ConversationMemory.add_turn``
(TASK-2826) and ``report_usage`` use.

## Alias `CALIBRATION_MAX`

Re-exported from [`parrot.memory.compaction.models.CALIBRATION_MAX`](API-Reference-parrot.memory.compaction.models).

## Alias `CALIBRATION_MIN`

Re-exported from [`parrot.memory.compaction.models.CALIBRATION_MIN`](API-Reference-parrot.memory.compaction.models).

## Alias `EWMA_ALPHA`

Re-exported from [`parrot.memory.compaction.models.EWMA_ALPHA`](API-Reference-parrot.memory.compaction.models).

## Alias `FALLBACK_WINDOW`

Re-exported from [`parrot.memory.compaction.models.FALLBACK_WINDOW`](API-Reference-parrot.memory.compaction.models).

## Attribute `MODEL_WINDOWS`

Type: `Dict[str, int]`

## Function `apply_commit`

Fold a bot round's :class:`CompactionCommit` into the persisted compaction state.

``compact_history`` (TASK-2828) already guarantees ``commit.boundary_turn_id``
never regresses relative to the persisted boundary (it starts the walk
from the persisted boundary). This function therefore treats a non-``None``
commit boundary as authoritative and only refuses to replace an existing
boundary with ``None`` — it does not itself compare turn order.

`apply_commit(state: Optional[CompactionState], commit: CompactionCommit, tokenizer: str, provider_prompt_tokens: Optional[int]) -> CompactionState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `Optional[CompactionState]` |  | The current persisted state, or ``None`` on the first write. |
| `commit` | `CompactionCommit` |  | The bot's commit for this round. |
| `tokenizer` | `str` |  | The counter name to stamp on the resulting state. |
| `provider_prompt_tokens` | `Optional[int]` |  | The provider-reported prompt token count for this round, when available. |

Returns: `CompactionState` — The new :class:`CompactionState`: calibration updated via func:`apply_usage`; ``boundary_turn_id`` replaced by ``commit.boundary_turn_id`` when it is not ``None``, otherwise kept; ``stage2_needed`` OR'd with the commit's flag (never cleared here); ``tokenizer`` set to ``tokenizer``.

## Function `apply_usage`

Fold one observed (estimate, provider) pair into the EWMA calibration.

Pure. Returns ``state`` unchanged (same object) when the sample is
degenerate (``prompt_estimate <= 0`` or ``provider_prompt_tokens`` is
``None``/``<= 0``).

`apply_usage(state: CompactionState, prompt_estimate: int, provider_prompt_tokens: Optional[int]) -> CompactionState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `CompactionState` |  | The current calibration state. |
| `prompt_estimate` | `int` |  | The bot's own token estimate for the round. |
| `provider_prompt_tokens` | `Optional[int]` |  | The provider-reported prompt token count for the same round, when available. |

Returns: `CompactionState` — A new :class:`CompactionState` with ``calibration`` updated via EWMA (``alpha=0.2``, clamped to ``[0.5, 2.0]``; the first sample sets ``calibration = ratio`` directly), ``samples`` incremented, and ``updated_at`` stamped — or ``state`` unchanged for a degenerate sample.

## Function `build_default_budget`

Build the default :class:`ContextBudget` for a model.

`build_default_budget(model: Optional[str], *, max_turns: Optional[int] = None) -> ContextBudget`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Optional[str]` |  | The model name used to resolve the window. |
| `max_turns` | `Optional[int]` | `None` | Overrides :class:`ContextBudget`'s default ceiling (30) when given. |

Returns: `ContextBudget` — class:`ContextBudget` with ``window=resolve_window(model)``.

## Function `compaction_disabled_by_env`

Return whether the ``PARROT_COMPACTION_DISABLED`` kill switch is set.

Mirrors FEAT-380's ``PARROT_COMPRESSION_DISABLED``
(``tools/compression/stage.py:148``) but is a **different** variable
for a different feature.

`compaction_disabled_by_env() -> bool`

Returns: `bool` — ``True`` only when the environment variable equals ``"1"``.

## Function `resolve_window`

Resolve a model name to its context window.

`resolve_window(model: Optional[str]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Optional[str]` |  | The model name (e.g. ``"claude-sonnet-5"``). ``None`` or empty resolves to the fallback. |

Returns: `int` — The window in tokens from :data:`MODEL_WINDOWS` (longest matching prefix), or :data:`FALLBACK_WINDOW` when the model is unknown.
