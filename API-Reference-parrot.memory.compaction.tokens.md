# parrot.memory.compaction.tokens

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/memory/compaction/tokens.py)

Stage 0.5 token counting for conversation turns (FEAT-525).

Every memory instance counts every written turn, always-on. The default
counter is ``tiktoken``'s ``o200k_base`` encoding; when ``tiktoken`` is
unavailable or the encoding cannot be loaded (e.g. offline), a cheap
heuristic (bytes // 4) is used instead, named ``"heuristic"`` so callers
can tell the two apart.

## Alias `ConversationTurn`

Re-exported from [`parrot.memory.abstract.ConversationTurn`](API-Reference-parrot.memory.abstract).

## Class `HeuristicCounter`

Cheap, deterministic token estimate: ``bytes // 4``, minimum 1 for non-empty text.

### Method `HeuristicCounter.count`

Return the heuristic token estimate for ``text``.

`count(text: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The text to count. |

Returns: `int` — ``0`` for empty text; otherwise ``max(1, len(text.encode("utf-8")) // 4)``.

## Class `TiktokenCounter`

Counts tokens using a named ``tiktoken`` encoding (default ``o200k_base``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `encoding` | `str` | `'o200k_base'` | The ``tiktoken`` encoding name. |

### Method `TiktokenCounter.count`

Return the ``tiktoken`` token count for ``text``.

`count(text: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The text to count. |

Returns: `int` — ``0`` for empty text; otherwise the number of BPE tokens.

## Alias `TokenCount`

Re-exported from [`parrot.memory.compaction.models.TokenCount`](API-Reference-parrot.memory.compaction.models).

## Class `TokenCounter`

A named, synchronous text tokenizer.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |

### Method `TokenCounter.count`

Return the token count for ``text``.

`count(text: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `int`

## Function `count_turn`

Count the tokens in one turn.

``context_used`` is deliberately excluded (spec decision).

`count_turn(turn: ConversationTurn, counter: TokenCounter) -> TokenCount`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn` | `ConversationTurn` |  | The turn to count. |
| `counter` | `TokenCounter` |  | The counter to use. |

Returns: `TokenCount` — class:`TokenCount` with ``user``, ``assistant``, ``tools`` and ``total`` (their sum), stamped with ``counter.name``.

## Function `get_default_counter`

Return the process-wide default :class:`TokenCounter`.

Returns a :class:`TiktokenCounter` (``o200k_base``) when ``tiktoken``
can be imported and the encoding loads; otherwise a
:class:`HeuristicCounter`, logging one warning per process on the
first fallback. The result is cached per process.

`get_default_counter() -> TokenCounter`

Returns: `TokenCounter` — The resolved default counter.

## Attribute `logger`

## Function `needs_recount`

Return whether ``turn`` must be (re)counted with ``counter``.

`needs_recount(turn: ConversationTurn, counter: TokenCounter) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn` | `ConversationTurn` |  | The turn to check. |
| `counter` | `TokenCounter` |  | The counter that would be used to (re)count it. |

Returns: `bool` — ``True`` when the turn has no ``token_count`` yet, or its tokenizer differs from ``counter.name``.
