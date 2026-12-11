# parrot.outputs.a2ui_renderers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-visualizations/src/parrot/outputs/a2ui_renderers/__init__.py)

A2UI concrete renderers (satellite package, Module 5).

This is a satellite-owned leaf package (regular ``__init__.py``) contributing the
``parrot.outputs.a2ui_renderers`` namespace. Each renderer module self-registers into
the core registry (``parrot.outputs.a2ui.renderers.register_a2ui_renderer``) on import;
the core ``get_a2ui_renderer`` resolves them via ``importlib`` over this namespace.

## Submodules

- [`parrot.outputs.a2ui_renderers.adaptive_cards`](API-Reference-parrot.outputs.a2ui_renderers.adaptive_cards)
- [`parrot.outputs.a2ui_renderers.echarts`](API-Reference-parrot.outputs.a2ui_renderers.echarts)
- [`parrot.outputs.a2ui_renderers.folium_map`](API-Reference-parrot.outputs.a2ui_renderers.folium_map)
- [`parrot.outputs.a2ui_renderers.interactive_html`](API-Reference-parrot.outputs.a2ui_renderers.interactive_html)
- [`parrot.outputs.a2ui_renderers.pdf`](API-Reference-parrot.outputs.a2ui_renderers.pdf)
- [`parrot.outputs.a2ui_renderers.ssr_html`](API-Reference-parrot.outputs.a2ui_renderers.ssr_html)
