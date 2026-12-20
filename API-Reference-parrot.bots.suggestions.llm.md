# parrot.bots.suggestions.llm

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/suggestions/llm.py)

LLM follow-up suggestion provider (FEAT-752) — one lightweight invoke() per answer.

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Class `LLMSuggestionProvider`

lane="llm". Grounded follow-ups via ``bot.get_client()`` → ``invoke(output_type=SuggestionBatch)``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot` | `Any` |  |  |
| `max_items` | `int` | `4` |  |
| `max_tokens` | `int` | `256` |  |
| `answer_chars` | `int` | `2000` |  |
| `temperature` | `float` | `0.3` |  |
| `model` | `Optional[str]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `last_cost` | `Optional[dict[str, Any]]` | Cost record of the most recent successful call, or None.  Instance state shared by every request on the bot: concurrent turns can overwrite each other. The engine does not use it (it reads ``ctx.scratch["llm_cost"]``); it exists for callers that run a single turn. |

### Method `LLMSuggestionProvider.suggest`

Ask the lightweight model for follow-ups; return ``[]`` on any failure (never raises).

`suggest(ctx: SuggestionContext) -> Sequence[Suggestion]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `SuggestionContext` |  |  |

Returns: `Sequence[Suggestion]`

## Attribute `SUGGESTION_PROMPT`

Type: `Final[str]`

## Alias `Suggestion`

Re-exported from [`parrot.models.suggestions.Suggestion`](API-Reference-parrot.models.suggestions).

## Alias `SuggestionBatch`

Re-exported from [`parrot.models.suggestions.SuggestionBatch`](API-Reference-parrot.models.suggestions).

## Alias `SuggestionContext`

Re-exported from [`parrot.bots.suggestions.protocol.SuggestionContext`](API-Reference-parrot.bots.suggestions.protocol).

## Alias `SuggestionKind`

Re-exported from [`parrot.models.suggestions.SuggestionKind`](API-Reference-parrot.models.suggestions).

## Alias `SuggestionSource`

Re-exported from [`parrot.models.suggestions.SuggestionSource`](API-Reference-parrot.models.suggestions).

## Attribute `logger`
