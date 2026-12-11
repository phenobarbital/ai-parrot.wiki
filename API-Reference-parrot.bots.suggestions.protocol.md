# parrot.bots.suggestions.protocol

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/bots/suggestions/protocol.py)

Suggestion provider protocol (FEAT-752).

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Attribute `LANES`

Type: `tuple[str, ...]`

## Attribute `Lane`

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `Suggestion`

Re-exported from [`parrot.models.suggestions.Suggestion`](API-Reference-parrot.models.suggestions).

## Class `SuggestionContext`

Everything a provider may look at. ``bot`` is the producing bot (read-only use).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `response` | `AIMessage` |  |  |
| `output_mode` | `OutputMode` |  |  |
| `bot` | `Any` |  |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |
| `tenant` | `Optional[str]` | `None` |  |
| `scratch` | `dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `response` | `AIMessage` |  |  |
| `output_mode` | `OutputMode` |  |  |
| `bot` | `Any` |  |  |
| `user_id` | `Optional[str]` | `None` |  |
| `session_id` | `Optional[str]` | `None` |  |
| `tenant` | `Optional[str]` | `None` |  |
| `scratch` | `dict[str, Any]` | `field(default_factory=dict, compare=False, repr=False)` |  |

## Class `SuggestionProvider`

Cooperative chip producer. Async; should not raise (the engine guards anyway).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `lane` | `Lane` |  |

### Method `SuggestionProvider.suggest`

Return zero or more chips for this answer.

`suggest(ctx: SuggestionContext) -> Sequence[Suggestion]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `SuggestionContext` |  |  |

Returns: `Sequence[Suggestion]`
