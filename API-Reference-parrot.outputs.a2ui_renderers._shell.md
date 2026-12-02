# parrot.outputs.a2ui_renderers._shell

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-visualizations/src/parrot/outputs/a2ui_renderers/_shell.py)

Shared document shell for A2UI HTML renderers (FEAT-493, TASK-2709).

Both :class:`~parrot.outputs.a2ui_renderers.interactive_html.InteractiveHTMLRenderer`
and :class:`~parrot.outputs.a2ui_renderers.ssr_html.SSRHTMLRenderer` used to
build their document inline, each with its own hardcoded stylesheet and
neither emitting a viewport meta tag. This module extracts the one shared
shell both call, so the design system's ``div.ds-page[data-layout]
[data-theme]`` wrapper and viewport meta tag are consistent across every
backend-rendered HTML lane.

## Function `document_shell`

Build a complete, self-contained HTML document.

`document_shell(*, title: str, style: str, body: str, theme: str, layout: str, scripts: Sequence[str] = ()) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  | Document title, HTML-escaped. |
| `style` | `str` |  | The composed CSS (from :class:`~parrot.outputs.formats.assets.design_system.DesignSystem`) to inline in a single ``<style>`` block. |
| `body` | `str` |  | Already-rendered HTML body content. |
| `theme` | `str` |  | The resolved theme name, exposed as ``data-theme`` on the page wrapper so layout/theme CSS (and an embedding container) can scope themselves without a bespoke ``:root``. |
| `layout` | `str` |  | The resolved layout name, exposed as ``data-layout``. |
| `scripts` | `Sequence[str]` | `()` | Complete, already-formed ``<script ...>...</script>`` (or ``<script type="application/json" ...>...</script>``) HTML strings, emitted verbatim, in order, after the page wrapper closes. Each caller is responsible for its own script tag attributes (e.g. ``id="report-data"``, ``type="application/json"``). |

Returns: `str` — A complete ``"<!DOCTYPE html>...</html>"`` document string.
