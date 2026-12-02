# parrot.outputs.cards.markdown

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/outputs/cards/markdown.py)

Markdown text → list[CardSection] parser.

## Alias `CardSection`

Re-exported from [`parrot.outputs.cards.sections.CardSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `CodeSection`

Re-exported from [`parrot.outputs.cards.sections.CodeSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `ImageEntry`

Re-exported from [`parrot.outputs.cards.sections.ImageEntry`](API-Reference-parrot.outputs.cards.sections).

## Alias `ImageSection`

Re-exported from [`parrot.outputs.cards.sections.ImageSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `TableSection`

Re-exported from [`parrot.outputs.cards.sections.TableSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `TextSection`

Re-exported from [`parrot.outputs.cards.sections.TextSection`](API-Reference-parrot.outputs.cards.sections).

## Function `markdown_to_sections`

Parse markdown text into a list of CardSection instances.

Splits on structural boundaries (fenced code blocks, pipe tables,
standalone images) and groups everything else into TextSection
blocks, leaving inline markdown (bold, italic, links) intact.

`markdown_to_sections(text: str) -> list[CardSection]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Raw markdown text to parse. |

Returns: `list[CardSection]` — A list of CardSection instances (TextSection, TableSection, CodeSection, ImageSection) in document order. Empty list if `text` is empty or whitespace-only.
