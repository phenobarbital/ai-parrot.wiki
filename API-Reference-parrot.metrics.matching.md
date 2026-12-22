# parrot.metrics.matching

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/metrics/matching.py)

Phrase to metric-id matching with lexical and embedding lanes (FEAT-756 M3).

## Alias `DimensionSpec`

Re-exported from [`parrot.metrics.models.DimensionSpec`](API-Reference-parrot.metrics.models).

## Class `MetricMatcher`

Resolve a phrase to a metric id, trying lexical aliases before embeddings.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embedding_model` | `str` | `'intfloat/multilingual-e5-small'` | Sentence-transformer model used by the embedding lane. |
| `threshold` | `float` | `0.85` | Minimum embedding score accepted as a match. |
| `margin` | `float` | `0.05` | Score separation below which a match is ambiguous. |
| `enable_embeddings` | `bool` | `True` | Whether unmatched questions may use embeddings. |
| `encoder` | `Any \| None` | `None` | Optional encoder injected into the embedding router. |

### Method `MetricMatcher.configure`

Store a metric phrase bank while deferring all embedding work.

`configure(bank: Mapping[str, Sequence[str]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bank` | `Mapping[str, Sequence[str]]` |  |  |

### Method `MetricMatcher.match`

Return ``(metric_id, score, lane, ambiguous)`` or ``None``.

This method is CPU-bound when it reaches the embedding lane; async
callers should invoke it with :func:`asyncio.to_thread`.

`match(question: str) -> tuple[str, float, str, bool] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |

Returns: `tuple[str, float, str, bool] | None`

### Method `MetricMatcher.parse_period`

Parse a supported English or Spanish period preset from a question.

`parse_period(question: str) -> PeriodPreset | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |

Returns: `PeriodPreset | None`

### Method `MetricMatcher.parse_dimension`

Parse ``by``/``por`` followed by a dimension name or alias.

`parse_dimension(question: str, dimensions: Sequence[DimensionSpec]) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `dimensions` | `Sequence[DimensionSpec]` |  |  |

Returns: `str | None`

## Alias `PeriodPreset`

Re-exported from [`parrot.metrics.models.PeriodPreset`](API-Reference-parrot.metrics.models).

## Function `normalize`

Casefold text, strip accents and punctuation, and collapse whitespace.

`normalize(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `str`
