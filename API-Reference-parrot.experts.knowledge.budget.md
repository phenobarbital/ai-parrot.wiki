# parrot.experts.knowledge.budget

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/experts/knowledge/budget.py)

Knowledge budget and revision helpers (FEAT-778 M4, §8 Q1).

## Attribute `KNOWLEDGE_FRACTION`

Type: `Final[float]`

## Function `knowledge_budget`

Return the single knowledge-token pool for a model.

`knowledge_budget(model: str | None, *, fraction: float = KNOWLEDGE_FRACTION) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str \| None` |  | Model name whose context window determines the pool. |
| `fraction` | `float` | `KNOWLEDGE_FRACTION` | Portion of the context window reserved for knowledge. |

Returns: `int` — The truncated knowledge-token budget.

## Alias `resolve_window`

Re-exported from [`parrot.memory.compaction.budget.resolve_window`](API-Reference-parrot.memory.compaction.budget).

## Function `sha256_revision`

Return the hexadecimal SHA-256 revision for file-backed content.

`sha256_revision(data: bytes) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `bytes` |  | Exact source bytes. |

Returns: `str` — The hexadecimal SHA-256 digest.
