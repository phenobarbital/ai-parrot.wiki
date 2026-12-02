# parrot.outputs.a2ui_renderers._semantics

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-visualizations/src/parrot/outputs/a2ui_renderers/_semantics.py)

Shared ``parrot_variant``/``parrot_role`` -> CSS class mapping (FEAT-493, TASK-2710).

The A2UI catalog already emits a rich semantic vocabulary on lowered
``BasicNode`` metadata (``parrot_variant``, ``parrot_role``, ``parrot_unit``,
``parrot_trend`` — see ``catalog/parrot/kpicard.py`` and
``catalog/parrot/infographic.py``). Both HTML renderers used to drop this
information on the floor (a ``KPICard`` arrived as a generic bordered box).
This module closes that gap with free helper functions shared by both
renderers.

Free functions, not a mixin: :class:`~parrot.outputs.a2ui_renderers.interactive_html.InteractiveHTMLRenderer`
dispatches by ``_render_prim_<Name>`` while
:class:`~parrot.outputs.a2ui_renderers.ssr_html.SSRHTMLRenderer` dispatches by
``_render_<Name>`` — a mixin defining one set of method names would attach to
only one of the two renderers and silently no-op on the other, producing a
half-applied feature that single-surface tests would not catch.

No ``lower()`` method is read or modified here — this module only maps
metadata that lowering already produces to presentation classes/attributes.

## Alias `BasicNode`

Re-exported from [`parrot.outputs.a2ui.catalog.base.BasicNode`](API-Reference-parrot.outputs.a2ui.catalog.base).

## Alias `format_cell`

Re-exported from [`parrot.outputs.a2ui_renderers._table_format.format_cell`](API-Reference-parrot.outputs.a2ui_renderers._table_format).

## Function `humanize_key`

``in_progress`` -> "In progress": a column key made readable.

A chart's series are named by the data column they came from, and both
the legend and the metric toggles printed that key verbatim — a report's
key read ``scheduled | in_progress | completed | unfulfilled``, which is
a schema, not a label.

First word capitalised only: "In progress", not "In Progress". These sit
in a legend, not in a heading.

`humanize_key(name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `str`

## Function `is_kpi_row`

Whether every child of this ``Row`` is a ``Card`` with ``parrot_variant: "kpi"``.

`is_kpi_row(node: BasicNode) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `BasicNode` |  | The reconstructed ``Row`` :class:`BasicNode`. |

Returns: `bool` — ``True`` only when the row has at least one child and every child is a ``kpi``-variant ``Card`` — a mixed or childless row is not a KPI grid.

## Function `kpi_comparison_html`

The ``<span class="kpi-comparison">`` markup for a kpi ``Card``'s baseline label.

``KPICardComponent.lower`` has carried ``comparisonPeriod`` as a Card
extension since FEAT-527 and both HTML renderers dropped it, so a card
showed "+52.4%" without ever saying what it was 52.4% more THAN.

`kpi_comparison_html(node: BasicNode) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `BasicNode` |  | The reconstructed ``Card`` :class:`BasicNode`. |

Returns: `str` — The span markup, or ``""`` when the card declares no baseline.

## Function `kpi_unit_html`

The ``<span class="kpi-unit">`` markup for a ``value``-role Text's ``parrot_unit``.

`kpi_unit_html(node: BasicNode) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `BasicNode` |  | The reconstructed ``Text`` :class:`BasicNode`. |

Returns: `str` — The unit ``<span>`` markup, or ``""`` when no unit is set — callers concatenate this directly onto the rendered ``<p>`` content.

## Function `kpi_value_display`

The display string for a ``value``-role Text, honouring ``parrot_value_format``.

A KPI value arrives as the number it is: a completion rate is ``0.683``,
not ``"68.3%"``. Both HTML renderers printed that straight through, so a
report card read ``0.6833333333333333`` — sixteen digits of float noise
where a reader wanted three characters.

The formatting is DECLARED, never guessed (``KPICard.format``, mirroring
``TableColumn.format`` which these renderers already honour). Without a
declared format the value passes through as ``str(value)``, byte-identical
to before: a renderer that inferred meaning from the number would group a
year as ``2,026``.

`kpi_value_display(node: BasicNode, raw: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `BasicNode` |  | The reconstructed ``value``-role ``Text`` :class:`BasicNode`. |
| `raw` | `Any` |  | The node's already-resolved ``text`` value. |

Returns: `str` — The display string, unescaped — callers escape.

## Function `node_extensions`

The node's ``metadata.extensions.root`` dict, or ``{}`` when absent.

`node_extensions(node: BasicNode) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `BasicNode` |  |  |

Returns: `dict[str, Any]`

## Function `semantic_card_class`

The extra class to append to ``a2ui-card`` for this ``Card``'s ``parrot_variant``.

`semantic_card_class(node: BasicNode) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `BasicNode` |  | The reconstructed ``Card`` :class:`BasicNode`. |

Returns: `str | None` — The semantic class name, or ``None`` when the node carries no variant — callers append nothing in that case, leaving the pre-existing bare ``a2ui-card`` class untouched.

## Function `semantic_text_class`

The extra class to append alongside ``a2ui-<role>`` for this ``Text``'s ``parrot_role``.

`semantic_text_class(node: BasicNode) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `BasicNode` |  | The reconstructed ``Text`` :class:`BasicNode`. |

Returns: `str | None` — The semantic class name, or ``None`` when the role carries no design-system styling (e.g. ``cell``) or no role is set at all.

## Function `trend_attr_html`

The `` data-trend="up|down|flat"`` attribute for a ``delta``-role Text's ``parrot_trend``.

`trend_attr_html(node: BasicNode) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `BasicNode` |  | The reconstructed ``Text`` :class:`BasicNode`. |

Returns: `str` — The leading-space-prefixed attribute string, or ``""`` (no attribute) when no trend is set. Carries ``data-sentiment`` too when lowering supplied one; ``components.css`` colours by that and falls back to ``data-trend``.
