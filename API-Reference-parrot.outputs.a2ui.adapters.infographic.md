# parrot.outputs.a2ui.adapters.infographic

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/outputs/a2ui/adapters/infographic.py)

``InfographicResponse`` → A2UI v1.0 ``CreateSurface`` adapter (FEAT-470 TASK-2541).

Bridges the legacy structured infographic model (:mod:`parrot.models.infographic`,
an ordered flat list of typed blocks) to the A2UI ``Infographic`` composite catalog
component (a header plus ordered *sections* nesting other catalog components —
which may now themselves be official Basic Catalog primitives, TASK-2539's
``_lower_child`` primitive-passthrough).

The function is **pure and deterministic**: same input → byte-identical envelope.
No clocks, no uuids, no network, no LLM tokens (spec G2/D1a).

Sectioning policy
-----------------
``InfographicResponse.blocks`` is flat; the ``Infographic`` component is sectioned.
Blocks are grouped with these rules, applied in order:

* The **first** ``title`` block supplies the surface ``title``/``subtitle`` and does
  not open a section.
* Any **later** ``title`` block opens a new section (``heading`` = its title,
  ``text`` = its subtitle).
* A ``divider`` block closes the current section and opens an anonymous one.
* ``accordion``/``tab_view`` blocks map to a nested ``Tabs{tabs:[{title, child}]}``
  descriptor within the CURRENT section (one tab per item/pane, each pane's own
  nested blocks wrapped in a ``Column``) — UNLESS nesting exceeds
  :data:`_MAX_NESTING_DEPTH`, in which case they degrade to the legacy
  flatten-into-sibling-sections behavior (``_flatten_container``).
* A ``progress`` block never opens a section (more than one section renders as
  tabs in both A2UI renderers). It adds ONE descriptor to the current section:
  ``Column{Text(title), Row{KPICard…}}`` when titled, a bare ``Row{KPICard…}``
  when not.
* Every other block maps to a nested catalog component appended to the current
  section. A ``summary`` becomes the section's ``text`` when that slot is still
  free, otherwise an ``InfoCard``.

Block → component mapping
-------------------------
=================  =====================================================
Block              A2UI v1.0 component
=================  =====================================================
``hero_card``      ``KPICard``
``chart``          ``Chart`` (+ rows into the data model, bound by pointer)
``table``          ``DataTable`` (+ rows into the data model)
``timeline``       ``Timeline``
``progress``       ``Row`` of ``KPICard`` (value/100, ``format='percent'``,
                   target as ``comparisonPeriod``), wrapped with a title ``Text``
                   in a ``Column`` when the block is titled
``summary``        section ``text``, else ``InfoCard``
``bullet_list``    ``List{direction:'vertical'}`` of ``Text``
``checklist``      ``List`` of ``CheckBox{label, value}``
``accordion``/``tab_view``  ``Tabs{tabs:[{title, child}]}``
``divider``        ``Divider`` (also still closes/opens a section)
``card_grid``      ``Row`` of ``InfoCard``
``callout``        ``InfoCard`` (``badge`` carries the level)
``quote``          ``InfoCard`` (``footer`` carries the attribution)
``image``          ``Image{url, fit, description}``
=================  =====================================================

Known lossy degradations (spec §8, OQ-C; FEAT-527 removed the chart-type
collapse and forwards table ``style``, bullet ``columns``, hero-card
``icon``/``color``/``comparison_period``, and chart presentation fields;
FEAT-623 forwards ``ColumnDef.type``/``format``, series ``axis``,
``y_axis_labels`` and hero ``format``/``unit``):

* ``ColumnDef.align``/``width``/``color`` are HTML-lane only: ``TableColumn`` has
  no slot for them on the wire, so the A2UI lane drops them (extending
  ``TableColumn`` is a tracked follow-up).

* ``InfoCard`` ``title`` is omitted for blocks with no title-like field. The
  lowering in ``catalog/parrot/infocard.py`` skips absent properties, so this
  degrades to a title-less card rather than an invented heading.

One-way import rule (G8): this module imports only the a2ui core and the pure
Pydantic ``parrot.models.infographic`` module — never agents, clients or
DatasetManager.

## Attribute `CHART_TYPE_MAP`

Type: `dict[str, str]`

## Function `infographic_response_to_envelope`

Convert an ``InfographicResponse`` into a validated A2UI ``CreateSurface``.

Pure and deterministic — the same response always yields an identical envelope.

`infographic_response_to_envelope(response: Any, *, surface_id: str = 'infographic', title: str | None = None, theme: str | None = None) -> CreateSurface`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | An :class:`~parrot.models.infographic.InfographicResponse`, or any mapping with the same shape (``blocks``/``theme``/``template``). |
| `surface_id` | `str` | `'infographic'` | Surface id for the emitted envelope. |
| `title` | `str \| None` | `None` | Explicit surface title. When omitted, the first ``title`` block's title is used, falling back to the response ``template`` and finally to ``"Infographic"``. |
| `theme` | `str \| None` | `None` | Explicit theme hint. When omitted, ``response.theme`` is used. |

Returns: `CreateSurface` — A catalog-validated ``CreateSurface`` carrying one ``Infographic`` component, with chart and table rows resolved through data-model bindings.

Raises:

- `TypeError` — If ``response`` is neither a model nor a mapping.
- `CatalogValidationError` — If any mapped component is not in the catalog.
