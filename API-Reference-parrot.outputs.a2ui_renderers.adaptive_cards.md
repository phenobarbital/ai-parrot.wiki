# parrot.outputs.a2ui_renderers.adaptive_cards

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-visualizations/src/parrot/outputs/a2ui_renderers/adaptive_cards.py)

Adaptive Cards renderer (Module 5/7, satellite, FEAT-470 TASK-2543/TASK-2545).

Transcodes A2UI v1.0 envelopes into Adaptive Card 1.4+ JSON for Teams-style
surfaces. Like :mod:`~parrot.outputs.a2ui_renderers.ssr_html`, it LOWERS every
non-primitive (Parrot composite) component before baking (composite -> nested
``BasicNode`` tree -> :func:`~parrot.outputs.a2ui.catalog.base.to_components`
flattening into the envelope's own flat wire list, in place of the composite
— template/binding expansion is exclusively :func:`bake_envelope`'s job and
must run AFTER lowering), bakes the fully-lowered flat envelope, reconstructs
a nested :class:`BasicNode` tree rooted at ``"root"``, and dispatches each
node to a dedicated ``_render_<Name>`` method. A component this renderer does
not know how to render natively degrades to a visible ``Text`` placeholder
(never a silent failure or an exception) via
:func:`parrot.outputs.a2ui.renderers.degrade.degrade`; every degradation is
recorded in ``RenderedArtifact.metadata["degraded"]``.

**TASK-2545 — native inputs + actions**: unlike the purely-static SSR/PDF
renderers, this renderer now emits REAL Adaptive Card inputs/actions instead
of a read-only presentation:

* ``TextField`` -> ``Input.Text`` (``variant="longText"`` -> ``isMultiline``,
  ``variant="obscured"`` -> ``style="Password"``, ``variant="number"`` ->
  ``Input.Number`` instead — Adaptive Cards has no numeric ``Input.Text``
  style, only a dedicated ``Input.Number`` element).
* ``CheckBox`` -> ``Input.Toggle``; ``ChoicePicker`` -> ``Input.ChoiceSet``
  (``isMultiSelect``, compact/expanded ``style``); ``Slider`` -> ``Input.Number``
  (``min``/``max``); ``DateTimeInput`` -> ``Input.Date``/``Input.Time``.
* ``Button{action.event}`` -> a top-level ``Action.Submit`` (Adaptive Cards has
  no inline action element in this codebase's ``cards`` module — every Button
  action collapses into the card's bottom action bar) whose ``data`` carries
  ``{"a2ui_action": <v1.0 "action" envelope>, "surfaceId": ...}``.
* ``Button{action.functionCall: openUrl}`` -> a top-level ``Action.OpenUrl``.
* An input's ``id`` is the JSON-Pointer ``path`` of its (pre-bake) ``value``
  binding — RFC 6901 tilde-escaped (``~`` -> ``~0``, ``/`` -> ``~1``) since
  some Teams clients reject a literal ``/`` in an element id (spec §7 Known
  Risks) — so a Teams ``activity.value`` submission can be decoded back into
  a partial ``dataModel`` update by the receiving wrapper.

Deep links (rendered when a component with a degraded action is paired with
one) are STILL rendered as display text (``TextBlock``), never
``Action.OpenUrl`` — that remains TASK-2546's job; only a Button's own
``action`` produces a real Adaptive Card action here.

## Alias `ACAction`

Re-exported from [`parrot.outputs.cards.actions.ACAction`](API-Reference-parrot.outputs.cards.actions).

## Alias `ACElement`

Re-exported from [`parrot.outputs.cards.elements.ACElement`](API-Reference-parrot.outputs.cards.elements).

## Alias `AbstractA2UIRenderer`

Re-exported from [`parrot.outputs.a2ui.renderers.AbstractA2UIRenderer`](API-Reference-parrot.outputs.a2ui.renderers).

## Alias `ActionMessage`

Re-exported from [`parrot.outputs.a2ui.models.ActionMessage`](API-Reference-parrot.outputs.a2ui.models).

## Alias `ActionOpenUrl`

Re-exported from [`parrot.outputs.cards.ActionOpenUrl`](API-Reference-parrot.outputs.cards).

## Alias `ActionSubmit`

Re-exported from [`parrot.outputs.cards.ActionSubmit`](API-Reference-parrot.outputs.cards).

## Class `AdaptiveCardsRenderer`

Basic-tree -> Adaptive Card JSON renderer with native inputs/actions.

### Method `AdaptiveCardsRenderer.render`

Render an envelope to a baked Adaptive Card ``RenderedArtifact``.

`render(envelope: CreateSurface, *, bake: bool = True, deep_links: list[DeepLink] | None = None) -> RenderedArtifact`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `CreateSurface` |  | The validated ``createSurface`` envelope. |
| `bake` | `bool` | `True` | Always effectively ``True`` for this static renderer (bindings are resolved regardless); kept for ABC compatibility. |
| `deep_links` | `list[DeepLink] \| None` | `None` | Deep links to render as display text (never ``Action.OpenUrl`` — that is TASK-2546's job). |

Returns: `RenderedArtifact` — A ``RenderedArtifact`` with ``mime_type="application/vnd.microsoft.card.adaptive"``; any component this renderer degraded is recorded in ``metadata["degraded"]``.

## Alias `BasicNode`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicNode`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `CardSpec`

Re-exported from [`parrot.outputs.cards.CardSpec`](API-Reference-parrot.outputs.cards).

## Alias `CatalogValidationError`

Re-exported from [`parrot.outputs.a2ui.catalog.base.CatalogValidationError`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `Column`

Re-exported from [`parrot.outputs.cards.Column`](API-Reference-parrot.outputs.cards).

## Alias `ColumnSet`

Re-exported from [`parrot.outputs.cards.ColumnSet`](API-Reference-parrot.outputs.cards).

## Alias `Component`

Re-exported from [`parrot.outputs.a2ui.models.Component`](API-Reference-parrot.outputs.a2ui.models).

## Alias `Container`

Re-exported from [`parrot.outputs.cards.Container`](API-Reference-parrot.outputs.cards).

## Alias `CreateSurface`

Re-exported from [`parrot.outputs.a2ui.models.CreateSurface`](API-Reference-parrot.outputs.a2ui.models).

## Alias `DEFAULT_ADAPTIVE_CARD_VERSION`

Re-exported from [`parrot.outputs.cards.DEFAULT_ADAPTIVE_CARD_VERSION`](API-Reference-parrot.outputs.cards).

## Alias `DeepLink`

Re-exported from [`parrot.outputs.a2ui.artifacts.DeepLink`](API-Reference-parrot.outputs.a2ui.artifacts).

## Alias `Image`

Re-exported from [`parrot.outputs.cards.Image`](API-Reference-parrot.outputs.cards).

## Alias `InputChoice`

Re-exported from [`parrot.outputs.cards.InputChoice`](API-Reference-parrot.outputs.cards).

## Alias `InputChoiceSet`

Re-exported from [`parrot.outputs.cards.InputChoiceSet`](API-Reference-parrot.outputs.cards).

## Alias `InputDate`

Re-exported from [`parrot.outputs.cards.InputDate`](API-Reference-parrot.outputs.cards).

## Alias `InputNumber`

Re-exported from [`parrot.outputs.cards.InputNumber`](API-Reference-parrot.outputs.cards).

## Alias `InputText`

Re-exported from [`parrot.outputs.cards.InputText`](API-Reference-parrot.outputs.cards).

## Alias `InputTime`

Re-exported from [`parrot.outputs.cards.InputTime`](API-Reference-parrot.outputs.cards).

## Alias `InputToggle`

Re-exported from [`parrot.outputs.cards.InputToggle`](API-Reference-parrot.outputs.cards).

## Alias `RawElementsSection`

Re-exported from [`parrot.outputs.cards.RawElementsSection`](API-Reference-parrot.outputs.cards).

## Alias `RenderedArtifact`

Re-exported from [`parrot.outputs.a2ui.artifacts.RenderedArtifact`](API-Reference-parrot.outputs.a2ui.artifacts).

## Alias `RendererCapabilities`

Re-exported from [`parrot.outputs.a2ui.renderers.RendererCapabilities`](API-Reference-parrot.outputs.a2ui.renderers).

## Alias `TabSpec`

Re-exported from [`parrot.outputs.a2ui.catalog.base.TabSpec`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `TextBlock`

Re-exported from [`parrot.outputs.cards.TextBlock`](API-Reference-parrot.outputs.cards).

## Alias `bake_envelope`

Re-exported from [`parrot.outputs.a2ui.baking.bake_envelope`](API-Reference-parrot.outputs.a2ui.baking).

## Alias `degradation_record`

Re-exported from [`parrot.outputs.a2ui.renderers.degrade.degradation_record`](API-Reference-parrot.outputs.a2ui.renderers.degrade).

## Alias `degrade`

Re-exported from [`parrot.outputs.a2ui.renderers.degrade.degrade`](API-Reference-parrot.outputs.a2ui.renderers.degrade).

## Alias `get_component`

Re-exported from [`parrot.outputs.a2ui.catalog.get_component`](API-Reference-parrot.outputs.a2ui.catalog).

## Attribute `logger`

## Alias `parrot`

Re-exported from `parrot`.

## Alias `parse_html_document_placeholder_title`

Re-exported from [`parrot.outputs.a2ui.catalog.parrot.htmldocument.parse_html_document_placeholder_title`](API-Reference-parrot.outputs.a2ui.catalog.parrot.htmldocument).

## Alias `register_a2ui_renderer`

Re-exported from [`parrot.outputs.a2ui.renderers.register_a2ui_renderer`](API-Reference-parrot.outputs.a2ui.renderers).

## Alias `render_card`

Re-exported from [`parrot.outputs.cards.render`](API-Reference-parrot.outputs.cards).

## Alias `resolve_catalog`

Re-exported from [`parrot.outputs.a2ui.catalog.resolve_catalog`](API-Reference-parrot.outputs.a2ui.catalog).

## Alias `serialize_a2ui_message`

Re-exported from [`parrot.outputs.a2ui.serialization.serialize`](API-Reference-parrot.outputs.a2ui.serialization).

## Alias `to_components`

Re-exported from [`parrot.outputs.a2ui.catalog.base.to_components`](API-Reference-parrot.outputs.a2ui.catalog.base).
