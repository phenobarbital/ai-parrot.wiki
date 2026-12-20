# parrot.outputs.formats.assets.design_system

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-visualizations/src/parrot/outputs/formats/assets/design_system/__init__.py)

Backend HTML design system — token composer (FEAT-493).

Composes a themed, layout-specific stylesheet from packaged CSS assets
and :meth:`ThemeConfig.to_css_variables`. Every backend-rendered HTML lane
(``interactive-html``, ``ssr-html``, ``pdf``, ``formats/infographic_html``)
shares this single composer instead of hand-rolling its own ``_STYLE``
constant.

Two orthogonal axes:

* ``theme`` — palette, resolved via ``theme_registry`` (``light``,
  ``dark``, ``corporate``, ``midnight``, ``petrol``).
* ``layout`` — density/structure (``report``, ``analytics``, ``print``).

Assets are read **once at import time**, mirroring the ``_CHART_JS_SOURCE``
pattern in ``interactive_html.py``: ``DesignSystem.stylesheet()`` is called
from an async ``render()``, and re-reading these files on every call would
block the event loop repeatedly for no benefit, since the bundled CSS never
changes at runtime.

## Alias `CreateSurface`

Re-exported from [`parrot.outputs.a2ui.models.CreateSurface`](API-Reference-parrot.outputs.a2ui.models).

## Class `DesignSystem`

Composes a themed stylesheet from packaged CSS assets.

Neither axis ever raises: an unknown theme or layout name is a
cosmetic failure, logged as a warning and resolved to the default,
never a render exception.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `LAYOUTS` | `frozenset[str]` |  |
| `DEFAULT_THEME` | `str` |  |
| `DEFAULT_LAYOUT` | `str` |  |

### Method `DesignSystem.stylesheet`

Return the composed CSS for a ``(theme, layout)`` pair.

`stylesheet(theme: str | ThemeConfig | None = None, layout: str | None = None, *, paged: bool | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `theme` | `str \| ThemeConfig \| None` | `None` | A registered theme name, a :class:`ThemeConfig` instance, or ``None`` to use :attr:`DEFAULT_THEME`. |
| `layout` | `str \| None` | `None` | One of :attr:`LAYOUTS`, or ``None`` to use :attr:`DEFAULT_LAYOUT`. |
| `paged` | `bool \| None` | `None` |  |

Returns: `str` — The composed CSS for this pair. Two calls with the same resolved pair return the identical cached string object.

### Method `DesignSystem.resolve`

Resolve the effective ``(theme, layout)`` pair for an envelope.

Precedence, highest first:

1. ``envelope.metadata.extensions["parrot_theme"]`` /
   ``["parrot_layout"]``.
2. The top-level ``Infographic`` component's ``theme`` prop
   (theme axis only — this precedence level has no layout
   equivalent), when the envelope's top-level component IS an
   ``Infographic``.
3. ``theme_default`` / ``layout_default`` — the renderer's own
   constructor kwargs.
4. :attr:`DEFAULT_THEME` / :attr:`DEFAULT_LAYOUT`.

`resolve(envelope: CreateSurface, *, theme_default: str | None = None, layout_default: str | None = None) -> tuple[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `CreateSurface` |  | The (not-yet-lowered) ``createSurface`` envelope — lowering an ``Infographic`` discards its ``theme`` prop, so this must be called on the original envelope. |
| `theme_default` | `str \| None` | `None` | The renderer's own configured theme. |
| `layout_default` | `str \| None` | `None` | The renderer's own configured layout. |

Returns: `tuple[str, str]` — A ``(theme_name, layout_name)`` pair. An unknown value at ANY precedence level is logged as a warning and treated as absent, falling through to the next level — this method never raises.

## Alias `ThemeConfig`

Re-exported from [`parrot.models.infographic.ThemeConfig`](API-Reference-parrot.models.infographic).

## Attribute `logger`

## Alias `theme_registry`

Re-exported from [`parrot.models.infographic.theme_registry`](API-Reference-parrot.models.infographic).
