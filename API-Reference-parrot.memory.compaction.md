# parrot.memory.compaction

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/memory/compaction/__init__.py)

Per-turn conversation compaction (FEAT-525).

Deterministic Stages 0 (normalization), 0.5 (token counting) and 1
(pruning/retention). See ``sdd/specs/per-turn-conversation-compaction.spec.md``
for the full design.

Import-cycle note: ``parrot.memory.abstract`` imports this package's leaf
modules (``.models``, ``.omission``, ``.budget`` — none of which import
``abstract``) at module level. The other submodules (``.tokens``,
``.normalize``, ``.policies``, ``.compact``, ``.recover``) import
``ConversationTurn``/``ConversationMemory`` from ``abstract`` themselves,
so re-exporting their names *eagerly* here would deadlock the very first
``import parrot.memory`` (``abstract`` triggers this package's
``__init__``, which would try to re-import a still-initializing
``abstract``). Those names are therefore resolved lazily (PEP 562, same
pattern as the FEAT-390 dream-cycle block in ``parrot.memory``) — by the
time anything outside this bootstrap path touches them, ``abstract`` has
finished loading and the import is safe.

## Alias `CALIBRATION_MAX`

Re-exported from [`parrot.memory.compaction.models.CALIBRATION_MAX`](API-Reference-parrot.memory.compaction.models).

## Alias `CALIBRATION_MIN`

Re-exported from [`parrot.memory.compaction.models.CALIBRATION_MIN`](API-Reference-parrot.memory.compaction.models).

## Alias `CompactionCommit`

Re-exported from [`parrot.memory.compaction.models.CompactionCommit`](API-Reference-parrot.memory.compaction.models).

## Alias `CompactionResult`

Re-exported from [`parrot.memory.compaction.models.CompactionResult`](API-Reference-parrot.memory.compaction.models).

## Alias `CompactionState`

Re-exported from [`parrot.memory.compaction.models.CompactionState`](API-Reference-parrot.memory.compaction.models).

## Alias `ContextBudget`

Re-exported from [`parrot.memory.compaction.models.ContextBudget`](API-Reference-parrot.memory.compaction.models).

## Alias `EWMA_ALPHA`

Re-exported from [`parrot.memory.compaction.models.EWMA_ALPHA`](API-Reference-parrot.memory.compaction.models).

## Alias `FALLBACK_WINDOW`

Re-exported from [`parrot.memory.compaction.models.FALLBACK_WINDOW`](API-Reference-parrot.memory.compaction.models).

## Alias `FileOmissionStore`

Re-exported from [`parrot.memory.compaction.omission.FileOmissionStore`](API-Reference-parrot.memory.compaction.omission).

## Alias `HeuristicCounter`

Re-exported from [`parrot.memory.compaction.tokens.HeuristicCounter`](API-Reference-parrot.memory.compaction.tokens).

## Alias `InMemoryOmissionStore`

Re-exported from [`parrot.memory.compaction.omission.InMemoryOmissionStore`](API-Reference-parrot.memory.compaction.omission).

## Alias `Limit`

Re-exported from [`parrot.memory.compaction.models.Limit`](API-Reference-parrot.memory.compaction.models).

## Alias `MODEL_WINDOWS`

Re-exported from [`parrot.memory.compaction.budget.MODEL_WINDOWS`](API-Reference-parrot.memory.compaction.budget).

## Alias `Omission`

Re-exported from [`parrot.memory.compaction.models.Omission`](API-Reference-parrot.memory.compaction.models).

## Alias `OmissionStore`

Re-exported from [`parrot.memory.compaction.omission.OmissionStore`](API-Reference-parrot.memory.compaction.omission).

## Alias `PrunePolicy`

Re-exported from [`parrot.memory.compaction.policies.PrunePolicy`](API-Reference-parrot.memory.compaction.policies).

## Alias `READ_OMITTED_CONTENT_SCHEMA`

Re-exported from [`parrot.memory.compaction.recover.READ_OMITTED_CONTENT_SCHEMA`](API-Reference-parrot.memory.compaction.recover).

## Alias `RedisOmissionStore`

Re-exported from [`parrot.memory.compaction.omission.RedisOmissionStore`](API-Reference-parrot.memory.compaction.omission).

## Alias `TiktokenCounter`

Re-exported from [`parrot.memory.compaction.tokens.TiktokenCounter`](API-Reference-parrot.memory.compaction.tokens).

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

## Alias `TurnView`

Re-exported from [`parrot.memory.compaction.models.TurnView`](API-Reference-parrot.memory.compaction.models).

## Alias `bind_read_omitted_content`

Re-exported from [`parrot.memory.compaction.recover.bind_read_omitted_content`](API-Reference-parrot.memory.compaction.recover).

## Alias `build_default_budget`

Re-exported from [`parrot.memory.compaction.budget.build_default_budget`](API-Reference-parrot.memory.compaction.budget).

## Alias `compact_history`

Re-exported from [`parrot.memory.compaction.compact.compact_history`](API-Reference-parrot.memory.compaction.compact).

## Alias `count_turn`

Re-exported from [`parrot.memory.compaction.tokens.count_turn`](API-Reference-parrot.memory.compaction.tokens).

## Alias `get_policy`

Re-exported from [`parrot.memory.compaction.policies.get_policy`](API-Reference-parrot.memory.compaction.policies).

## Alias `normalize_turn`

Re-exported from [`parrot.memory.compaction.normalize.normalize_turn`](API-Reference-parrot.memory.compaction.normalize).

## Alias `register_policy`

Re-exported from [`parrot.memory.compaction.policies.register_policy`](API-Reference-parrot.memory.compaction.policies).

## Alias `render_tool_activity`

Re-exported from [`parrot.memory.compaction.compact.render_tool_activity`](API-Reference-parrot.memory.compaction.compact).

## Alias `resolve_window`

Re-exported from [`parrot.memory.compaction.budget.resolve_window`](API-Reference-parrot.memory.compaction.budget).
