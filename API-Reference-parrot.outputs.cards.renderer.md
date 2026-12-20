# parrot.outputs.cards.renderer

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/outputs/cards/renderer.py)

CardSpec → Adaptive Card 1.5 JSON renderer.

## Alias `ACAction`

Re-exported from [`parrot.outputs.cards.actions.ACAction`](API-Reference-parrot.outputs.cards.actions).

## Alias `ACElement`

Re-exported from [`parrot.outputs.cards.elements.ACElement`](API-Reference-parrot.outputs.cards.elements).

## Alias `ActionOpenUrl`

Re-exported from [`parrot.outputs.cards.actions.ActionOpenUrl`](API-Reference-parrot.outputs.cards.actions).

## Alias `ActionShowCard`

Re-exported from [`parrot.outputs.cards.actions.ActionShowCard`](API-Reference-parrot.outputs.cards.actions).

## Alias `ActionSubmit`

Re-exported from [`parrot.outputs.cards.actions.ActionSubmit`](API-Reference-parrot.outputs.cards.actions).

## Alias `ActionToggleVisibility`

Re-exported from [`parrot.outputs.cards.actions.ActionToggleVisibility`](API-Reference-parrot.outputs.cards.actions).

## Alias `AutoCollapsePolicy`

Re-exported from [`parrot.outputs.cards.toggle.AutoCollapsePolicy`](API-Reference-parrot.outputs.cards.toggle).

## Class `CardRenderError`

Raised when a CardSpec cannot be rendered within limits.

## Alias `CardSection`

Re-exported from [`parrot.outputs.cards.sections.CardSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `CardSpec`

Re-exported from [`parrot.outputs.cards.spec.CardSpec`](API-Reference-parrot.outputs.cards.spec).

## Alias `CodeSection`

Re-exported from [`parrot.outputs.cards.sections.CodeSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `Column`

Re-exported from [`parrot.outputs.cards.elements.Column`](API-Reference-parrot.outputs.cards.elements).

## Alias `ColumnSet`

Re-exported from [`parrot.outputs.cards.elements.ColumnSet`](API-Reference-parrot.outputs.cards.elements).

## Alias `Container`

Re-exported from [`parrot.outputs.cards.elements.Container`](API-Reference-parrot.outputs.cards.elements).

## Alias `DetailSection`

Re-exported from [`parrot.outputs.cards.sections.DetailSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `Fact`

Re-exported from [`parrot.outputs.cards.elements.Fact`](API-Reference-parrot.outputs.cards.elements).

## Alias `FactSet`

Re-exported from [`parrot.outputs.cards.elements.FactSet`](API-Reference-parrot.outputs.cards.elements).

## Alias `FormFieldSpec`

Re-exported from [`parrot.outputs.cards.sections.FormFieldSpec`](API-Reference-parrot.outputs.cards.sections).

## Alias `FormSection`

Re-exported from [`parrot.outputs.cards.sections.FormSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `Image`

Re-exported from [`parrot.outputs.cards.elements.Image`](API-Reference-parrot.outputs.cards.elements).

## Alias `ImageSection`

Re-exported from [`parrot.outputs.cards.sections.ImageSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `InputChoiceSet`

Re-exported from [`parrot.outputs.cards.inputs.InputChoiceSet`](API-Reference-parrot.outputs.cards.inputs).

## Alias `InputDate`

Re-exported from [`parrot.outputs.cards.inputs.InputDate`](API-Reference-parrot.outputs.cards.inputs).

## Alias `InputNumber`

Re-exported from [`parrot.outputs.cards.inputs.InputNumber`](API-Reference-parrot.outputs.cards.inputs).

## Alias `InputText`

Re-exported from [`parrot.outputs.cards.inputs.InputText`](API-Reference-parrot.outputs.cards.inputs).

## Alias `InputTime`

Re-exported from [`parrot.outputs.cards.inputs.InputTime`](API-Reference-parrot.outputs.cards.inputs).

## Alias `InputToggle`

Re-exported from [`parrot.outputs.cards.inputs.InputToggle`](API-Reference-parrot.outputs.cards.inputs).

## Alias `MetricsSection`

Re-exported from [`parrot.outputs.cards.sections.MetricsSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `RawElementsSection`

Re-exported from [`parrot.outputs.cards.sections.RawElementsSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `StatusSection`

Re-exported from [`parrot.outputs.cards.sections.StatusSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `Table`

Re-exported from [`parrot.outputs.cards.elements.Table`](API-Reference-parrot.outputs.cards.elements).

## Alias `TableCell`

Re-exported from [`parrot.outputs.cards.elements.TableCell`](API-Reference-parrot.outputs.cards.elements).

## Alias `TableColumnDefinition`

Re-exported from [`parrot.outputs.cards.elements.TableColumnDefinition`](API-Reference-parrot.outputs.cards.elements).

## Alias `TableRow`

Re-exported from [`parrot.outputs.cards.elements.TableRow`](API-Reference-parrot.outputs.cards.elements).

## Alias `TableSection`

Re-exported from [`parrot.outputs.cards.sections.TableSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `TargetElement`

Re-exported from [`parrot.outputs.cards.actions.TargetElement`](API-Reference-parrot.outputs.cards.actions).

## Alias `TextBlock`

Re-exported from [`parrot.outputs.cards.elements.TextBlock`](API-Reference-parrot.outputs.cards.elements).

## Alias `TextSection`

Re-exported from [`parrot.outputs.cards.sections.TextSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `ToggleGroup`

Re-exported from [`parrot.outputs.cards.toggle.ToggleGroup`](API-Reference-parrot.outputs.cards.toggle).

## Alias `ToggleSection`

Re-exported from [`parrot.outputs.cards.sections.ToggleSection`](API-Reference-parrot.outputs.cards.sections).

## Attribute `logger`

## Function `render`

Render a :class:`CardSpec` into an Adaptive Card JSON payload.

Uses native ``Table`` elements for AC >= 1.5, and falls back to
``ColumnSet``-based rows for AC <= 1.4 compatibility.

`render(spec: CardSpec, *, max_card_bytes: int = 28000, fit: bool = False) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `CardSpec` |  | The card specification to render. |
| `max_card_bytes` | `int` | `28000` | Maximum allowed serialized card size in bytes. |
| `fit` | `bool` | `False` | When the card is over ``max_card_bytes``, shrink it instead of failing: show fewer table rows, drop embedded ``data:`` images, then cut long text, until it fits. The card then ends with a note saying content was shortened. |

Returns: `dict[str, Any]` — A JSON-serializable dict representing the Adaptive Card.

Raises:

- `CardRenderError` — If the serialized card exceeds ``max_card_bytes``
(with ``fit=True``: if even the smallest version still does).

## Function `render_text`

Render a :class:`CardSpec` into a plain-text fallback representation.

Used by clients that cannot display Adaptive Cards. Never raises —
falls back to a generic message if rendering fails.

`render_text(spec: CardSpec) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `CardSpec` |  | The card specification to render. |

Returns: `str` — A plain-text summary of the card contents.
