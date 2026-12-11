# parrot.memory.dynamics.ranking

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/memory/dynamics/ranking.py)

Deterministic ranking for experiential candidates, separate from fact validity.

## Alias `MemoryCandidate`

Re-exported from [`parrot.memory.unified.models.MemoryCandidate`](API-Reference-parrot.memory.unified.models).

## Alias `MemoryParameters`

Re-exported from [`parrot.memory.dynamics.models.MemoryParameters`](API-Reference-parrot.memory.dynamics.models).

## Alias `MemoryState`

Re-exported from [`parrot.memory.dynamics.models.MemoryState`](API-Reference-parrot.memory.dynamics.models).

## Function `rank_candidates`

Rank experiential candidates with recency-then-stable-ID ties and anti-pattern grouping.

The score is ``relevance * retrievability * (1 + importance / 10)``. Anti-pattern candidates form the
first group and the same score orders each group; ties resolve by creation time (newest first), then
``memory_id``, then ``content_version``. Raw ``similarity`` and ``relevance`` are preserved. The function
is pure: it reads no store and returns copies, leaving the input list and its candidates untouched.

`rank_candidates(candidates: list[MemoryCandidate], *, now: datetime, parameters: MemoryParameters, states: Mapping[str, MemoryState], anti_pattern_ids: Collection[str] = frozenset(), recency: Mapping[str, datetime] | None = None) -> list[MemoryCandidate]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidates` | `list[MemoryCandidate]` |  | Retrieved candidates of any type. |
| `now` | `datetime` |  | Aware UTC ranking time. |
| `parameters` | `MemoryParameters` |  | Immutable dynamics parameters. |
| `states` | `Mapping[str, MemoryState]` |  | Dynamics states resolved by the caller, keyed by ``MemoryCandidate.dynamics_state_ref``. A missing entry is treated as uninitialized legacy state and ranks neutrally. |
| `anti_pattern_ids` | `Collection[str]` | `frozenset()` | ``memory_id`` values the caller identified as anti-patterns from episode metadata. |
| `recency` | `Mapping[str, datetime] \| None` | `None` | Creation times resolved by the caller, keyed by ``memory_id``. It only breaks score ties: a candidate without an entry orders after the dated ones, so a truncated result keeps the newest. |

Returns: `list[MemoryCandidate]` — Ranked experiential candidates with ``ranking_score`` set, followed by the non-experiential candidates (user knowledge, skills) unchanged and in their input order.

## Alias `retrievability`

Re-exported from [`parrot.memory.dynamics.fsrs.retrievability`](API-Reference-parrot.memory.dynamics.fsrs).
