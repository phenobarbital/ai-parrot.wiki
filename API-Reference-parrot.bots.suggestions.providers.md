# parrot.bots.suggestions.providers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/suggestions/providers.py)

Built-in deterministic suggestion providers (FEAT-752).

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Class `ExplainSuggestionProvider`

lane="deterministic". One "Explain this" action chip for data answers on bots that support followup.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot` | `Any` |  |  |

### Method `ExplainSuggestionProvider.suggest`

Emit the explain chip only for tabular answers on a bot with a callable ``followup``.

`suggest(ctx: SuggestionContext) -> Sequence[Suggestion]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `SuggestionContext` |  |  |

Returns: `Sequence[Suggestion]`

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Class `PresentationSuggestionProvider`

lane="deterministic". Offers "View as table / chart / KPI" for modes the server can render.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot` | `Any` |  |  |
| `modes` | `Optional[Sequence[OutputMode]]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `DEFAULT_MODES` | `tuple[tuple[OutputMode, str, str], ...]` |  |

### Method `PresentationSuggestionProvider.suggest`

Return one chip per renderable mode that is not already the current mode.

`suggest(ctx: SuggestionContext) -> Sequence[Suggestion]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `SuggestionContext` |  |  |

Returns: `Sequence[Suggestion]`

## Class `SkillSuggestionProvider`

lane="skill". Emits the turn skill's declared chips (FEAT-752, spec rev 0.2).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot` | `Any` |  |  |

### Method `SkillSuggestionProvider.suggest`

Map the turn skill's ``suggestions`` 1:1; an invalid ``output_mode`` drops only that chip.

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

## Alias `current_turn_skill`

Re-exported from [`parrot.skills.tenancy.current_turn_skill`](API-Reference-parrot.skills.tenancy).

## Function `has_tabular_data`

True for a non-empty list of dicts in ``response.data`` or a non-empty DataFrame-like object.

`has_tabular_data(response: AIMessage) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `AIMessage` |  |  |

Returns: `bool`

## Attribute `logger`

## Alias `renderer_available`

Re-exported from [`parrot.bots.suggestions.engine.renderer_available`](API-Reference-parrot.bots.suggestions.engine).
