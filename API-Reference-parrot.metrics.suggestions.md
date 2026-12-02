# parrot.metrics.suggestions

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/metrics/suggestions.py)

Deterministic follow-up chips from the stashed MetricMatch (FEAT-756 G7, FEAT-752 provider).

## Class `MetricSuggestionProvider`

Chips: "vs previous period", "by <dimension>" (≤3), "as <other shape>".

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_chips` | `int` | `5` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `lane` | `Literal['skill', 'deterministic', 'llm']` |  |

### Method `MetricSuggestionProvider.suggest`

`suggest(ctx: SuggestionContext) -> Sequence[Suggestion]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `SuggestionContext` |  |  |

Returns: `Sequence[Suggestion]`

## Alias `Suggestion`

Re-exported from [`parrot.models.suggestions.Suggestion`](API-Reference-parrot.models.suggestions).

## Alias `SuggestionContext`

Re-exported from [`parrot.bots.suggestions.protocol.SuggestionContext`](API-Reference-parrot.bots.suggestions.protocol).

## Alias `SuggestionKind`

Re-exported from [`parrot.models.suggestions.SuggestionKind`](API-Reference-parrot.models.suggestions).

## Alias `SuggestionSource`

Re-exported from [`parrot.models.suggestions.SuggestionSource`](API-Reference-parrot.models.suggestions).

## Alias `current_metric_match`

Re-exported from [`parrot.metrics.context.current_metric_match`](API-Reference-parrot.metrics.context).
