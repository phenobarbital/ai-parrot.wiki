# parrot.models.suggestions

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/models/suggestions.py)

Follow-up suggestion chip models (FEAT-752).

## Attribute `ALLOWED_ACTIONS`

Type: `frozenset[str]`

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Class `Suggestion`

One follow-up chip. Wire shape is identical for every channel (FEAT-752).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  | Chip text (<= 40 chars) |
| `prompt` | `str` |  | Text sent through the normal chat path on click |
| `output_mode` | `Optional[OutputMode]` | `None` | Explicit mode for the click turn, if any |
| `kind` | `SuggestionKind` | `SuggestionKind.FOLLOWUP` |  |
| `source` | `SuggestionSource` | `SuggestionSource.PROVIDER` |  |
| `action` | `Optional[str]` | `None` | Client action id; v1 allows only "explain" (kind=action) |

## Class `SuggestionBatch`

Structured output requested from the lightweight model (LLM lane).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `suggestions` | `List[Suggestion]` |  |  |

## Class `SuggestionKind`

What the chip does when clicked.

## Class `SuggestionSource`

Who produced the chip.
