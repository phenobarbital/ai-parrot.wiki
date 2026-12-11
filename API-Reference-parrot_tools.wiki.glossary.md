# parrot_tools.wiki.glossary

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/wiki/glossary.py)

Framework wrappers for the glossary operations (FEAT-917).

## Class `GlossaryAddTool`

Add or update a glossary term.

## Class `GlossaryDefineTool`

Define an internal term of this project's glossary.

## Class `GlossaryGapsTool`

List jargon candidates that lack glossary terms.

## Class `GlossaryListTool`

List terms in this project's glossary.

## Class `GlossaryResolveTool`

Find glossary terms that appear in free text.

## Function `create_glossary_tools`

Return glossary operation tools or an empty list without a mounted plane.

`create_glossary_tools(service: GlossaryService | None) -> list[AbstractTool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `GlossaryService \| None` |  |  |

Returns: `list[AbstractTool]`
