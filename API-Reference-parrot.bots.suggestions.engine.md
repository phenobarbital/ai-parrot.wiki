# parrot.bots.suggestions.engine

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/bots/suggestions/engine.py)

Suggestion engine: lane gating, guards, dedupe and caps (FEAT-752).

## Alias `LANES`

Re-exported from [`parrot.bots.suggestions.protocol.LANES`](API-Reference-parrot.bots.suggestions.protocol).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `Suggestion`

Re-exported from [`parrot.models.suggestions.Suggestion`](API-Reference-parrot.models.suggestions).

## Alias `SuggestionContext`

Re-exported from [`parrot.bots.suggestions.protocol.SuggestionContext`](API-Reference-parrot.bots.suggestions.protocol).

## Class `SuggestionEngine`

Runs providers lane by lane; never raises; returns ``(suggestions, metadata)``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_suggestions` | `int` | `6` |  |
| `max_llm_suggestions` | `int` | `4` |  |
| `timeout_s` | `float` | `4.0` |  |
| `total_timeout_s` | `Optional[float]` | `None` |  |
| `logger` | `Optional[logging.Logger]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `providers` | `tuple[SuggestionProvider, ...]` | Registration order sorted by lane (skill, deterministic, llm); stable within a lane. |

### Method `SuggestionEngine.register`

Append (or prepend) a provider; a duplicate ``name`` replaces the previous registration.

`register(provider: SuggestionProvider, *, prepend: bool = False) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `SuggestionProvider` |  |  |
| `prepend` | `bool` | `False` |  |

### Method `SuggestionEngine.collect`

Run providers whose lane is in ``lanes``; guard, post-process and account. Never raises.

`collect(ctx: SuggestionContext, *, lanes: frozenset[str]) -> tuple[list[Suggestion], dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `SuggestionContext` |  |  |
| `lanes` | `frozenset[str]` |  |  |

Returns: `tuple[list[Suggestion], dict[str, Any]]`

## Alias `SuggestionProvider`

Re-exported from [`parrot.bots.suggestions.protocol.SuggestionProvider`](API-Reference-parrot.bots.suggestions.protocol).

## Alias `SuggestionSource`

Re-exported from [`parrot.models.suggestions.SuggestionSource`](API-Reference-parrot.models.suggestions).

## Alias `get_renderer`

Re-exported from [`parrot.outputs.formats.get_renderer`](API-Reference-parrot.outputs.formats).

## Function `renderer_available`

True when ``mode`` is None or ``get_renderer(OutputMode(mode))`` succeeds.

`renderer_available(mode: 'OutputMode | str | None') -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `'OutputMode \| str \| None'` |  |  |

Returns: `bool`
