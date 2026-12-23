# parrot.outputs.cards.spec

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/outputs/cards/spec.py)

CardSpec — top-level Adaptive Card specification.

## Alias `ACAction`

Re-exported from [`parrot.outputs.cards.actions.ACAction`](API-Reference-parrot.outputs.cards.actions).

## Alias `AutoCollapsePolicy`

Re-exported from [`parrot.outputs.cards.toggle.AutoCollapsePolicy`](API-Reference-parrot.outputs.cards.toggle).

## Alias `CardSection`

Re-exported from [`parrot.outputs.cards.sections.CardSection`](API-Reference-parrot.outputs.cards.sections).

## Class `CardSpec`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str \| None` | `None` |  |
| `summary` | `str \| None` | `None` |  |
| `sections` | `list[CardSection]` | `[]` |  |
| `actions` | `list[ACAction]` | `[]` |  |
| `auto_collapse` | `AutoCollapsePolicy \| None` | `None` |  |
| `version` | `str` | `DEFAULT_ADAPTIVE_CARD_VERSION` |  |
| `schema_url` | `str` | `'http://adaptivecards.io/schemas/adaptive-card.json'` |  |

## Attribute `DEFAULT_ADAPTIVE_CARD_VERSION`

Type: `str`
