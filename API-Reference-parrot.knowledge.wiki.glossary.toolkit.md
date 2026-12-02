# parrot.knowledge.wiki.glossary.toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/wiki/glossary/toolkit.py)

GlossaryToolkit — the define_term agent tool (FEAT-917).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.AbstractToolkit`](API-Reference-parrot.tools).

## Alias `DB_NAME`

Re-exported from [`parrot.knowledge.wiki.glossary.locations.DB_NAME`](API-Reference-parrot.knowledge.wiki.glossary.locations).

## Alias `GlossaryService`

Re-exported from [`parrot.knowledge.wiki.glossary.service.GlossaryService`](API-Reference-parrot.knowledge.wiki.glossary.service).

## Class `GlossaryToolkit`

Expose the deployment glossary to the agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `view_provider` | `Callable[[], Optional[GlossaryView]]` |  |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `GlossaryToolkit.define_term`

Return the full definition of an internal term: meaning, aliases, long explanation and
related terms. Use it when a term in the conversation is unfamiliar or ambiguous.

`define_term(term: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `term` | `str` |  |  |

Returns: `str`

## Alias `GlossaryView`

Re-exported from [`parrot.knowledge.wiki.glossary.view.GlossaryView`](API-Reference-parrot.knowledge.wiki.glossary.view).

## Attribute `logger`
