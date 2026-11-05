# parrot.outputs.cards.renderer

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/outputs/cards/renderer.py)

CardSpec → Adaptive Card 1.5 JSON renderer.

## Alias `ACAction`

Re-exported from [`parrot.outputs.cards.actions.ACAction`](ref:parrot.outputs.cards.actions).

## Alias `ACElement`

Re-exported from [`parrot.outputs.cards.elements.ACElement`](ref:parrot.outputs.cards.elements).

## Alias `ActionOpenUrl`

Re-exported from [`parrot.outputs.cards.actions.ActionOpenUrl`](ref:parrot.outputs.cards.actions).

## Alias `ActionShowCard`

Re-exported from [`parrot.outputs.cards.actions.ActionShowCard`](ref:parrot.outputs.cards.actions).

## Alias `ActionSubmit`

Re-exported from [`parrot.outputs.cards.actions.ActionSubmit`](ref:parrot.outputs.cards.actions).

## Alias `ActionToggleVisibility`

Re-exported from [`parrot.outputs.cards.actions.ActionToggleVisibility`](ref:parrot.outputs.cards.actions).

## Alias `AutoCollapsePolicy`

Re-exported from [`parrot.outputs.cards.toggle.AutoCollapsePolicy`](ref:parrot.outputs.cards.toggle).

## Class `CardRenderError`

Raised when a CardSpec cannot be rendered within limits.

## Alias `CardSection`

Re-exported from [`parrot.outputs.cards.sections.CardSection`](ref:parrot.outputs.cards.sections).

## Alias `CardSpec`

Re-exported from [`parrot.outputs.cards.spec.CardSpec`](ref:parrot.outputs.cards.spec).

## Alias `CodeSection`

Re-exported from [`parrot.outputs.cards.sections.CodeSection`](ref:parrot.outputs.cards.sections).

## Alias `Column`

Re-exported from [`parrot.outputs.cards.elements.Column`](ref:parrot.outputs.cards.elements).

## Alias `ColumnSet`

Re-exported from [`parrot.outputs.cards.elements.ColumnSet`](ref:parrot.outputs.cards.elements).

## Alias `Container`

Re-exported from [`parrot.outputs.cards.elements.Container`](ref:parrot.outputs.cards.elements).

## Alias `DetailSection`

Re-exported from [`parrot.outputs.cards.sections.DetailSection`](ref:parrot.outputs.cards.sections).

## Alias `Fact`

Re-exported from [`parrot.outputs.cards.elements.Fact`](ref:parrot.outputs.cards.elements).

## Alias `FactSet`

Re-exported from [`parrot.outputs.cards.elements.FactSet`](ref:parrot.outputs.cards.elements).

## Alias `FormFieldSpec`

Re-exported from [`parrot.outputs.cards.sections.FormFieldSpec`](ref:parrot.outputs.cards.sections).

## Alias `FormSection`

Re-exported from [`parrot.outputs.cards.sections.FormSection`](ref:parrot.outputs.cards.sections).

## Alias `Image`

Re-exported from [`parrot.outputs.cards.elements.Image`](ref:parrot.outputs.cards.elements).

## Alias `ImageSection`

Re-exported from [`parrot.outputs.cards.sections.ImageSection`](ref:parrot.outputs.cards.sections).

## Alias `InputChoiceSet`

Re-exported from [`parrot.outputs.cards.inputs.InputChoiceSet`](ref:parrot.outputs.cards.inputs).

## Alias `InputDate`

Re-exported from [`parrot.outputs.cards.inputs.InputDate`](ref:parrot.outputs.cards.inputs).

## Alias `InputNumber`

Re-exported from [`parrot.outputs.cards.inputs.InputNumber`](ref:parrot.outputs.cards.inputs).

## Alias `InputText`

Re-exported from [`parrot.outputs.cards.inputs.InputText`](ref:parrot.outputs.cards.inputs).

## Alias `InputTime`

Re-exported from [`parrot.outputs.cards.inputs.InputTime`](ref:parrot.outputs.cards.inputs).

## Alias `InputToggle`

Re-exported from [`parrot.outputs.cards.inputs.InputToggle`](ref:parrot.outputs.cards.inputs).

## Alias `MetricsSection`

Re-exported from [`parrot.outputs.cards.sections.MetricsSection`](ref:parrot.outputs.cards.sections).

## Alias `RawElementsSection`

Re-exported from [`parrot.outputs.cards.sections.RawElementsSection`](ref:parrot.outputs.cards.sections).

## Alias `StatusSection`

Re-exported from [`parrot.outputs.cards.sections.StatusSection`](ref:parrot.outputs.cards.sections).

## Alias `Table`

Re-exported from [`parrot.outputs.cards.elements.Table`](ref:parrot.outputs.cards.elements).

## Alias `TableCell`

Re-exported from [`parrot.outputs.cards.elements.TableCell`](ref:parrot.outputs.cards.elements).

## Alias `TableColumnDefinition`

Re-exported from [`parrot.outputs.cards.elements.TableColumnDefinition`](ref:parrot.outputs.cards.elements).

## Alias `TableRow`

Re-exported from [`parrot.outputs.cards.elements.TableRow`](ref:parrot.outputs.cards.elements).

## Alias `TableSection`

Re-exported from [`parrot.outputs.cards.sections.TableSection`](ref:parrot.outputs.cards.sections).

## Alias `TargetElement`

Re-exported from [`parrot.outputs.cards.actions.TargetElement`](ref:parrot.outputs.cards.actions).

## Alias `TextBlock`

Re-exported from [`parrot.outputs.cards.elements.TextBlock`](ref:parrot.outputs.cards.elements).

## Alias `TextSection`

Re-exported from [`parrot.outputs.cards.sections.TextSection`](ref:parrot.outputs.cards.sections).

## Alias `ToggleGroup`

Re-exported from [`parrot.outputs.cards.toggle.ToggleGroup`](ref:parrot.outputs.cards.toggle).

## Alias `ToggleSection`

Re-exported from [`parrot.outputs.cards.sections.ToggleSection`](ref:parrot.outputs.cards.sections).

## Attribute `logger`

## Function `render`

Render a :class:`CardSpec` into an Adaptive Card JSON payload.

Uses native ``Table`` elements for AC >= 1.5, and falls back to
``ColumnSet``-based rows for AC <= 1.4 compatibility.

`render(spec: CardSpec, *, max_card_bytes: int = 28000) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `CardSpec` |  | The card specification to render. |
| `max_card_bytes` | `int` | `28000` | Maximum allowed serialized card size in bytes. |

Returns: `dict[str, Any]` — A JSON-serializable dict representing the Adaptive Card.

Raises:

- `CardRenderError` — If the serialized card exceeds ``max_card_bytes``.

## Function `render_text`

Render a :class:`CardSpec` into a plain-text fallback representation.

Used by clients that cannot display Adaptive Cards. Never raises —
falls back to a generic message if rendering fails.

`render_text(spec: CardSpec) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `CardSpec` |  | The card specification to render. |

Returns: `str` — A plain-text summary of the card contents.
