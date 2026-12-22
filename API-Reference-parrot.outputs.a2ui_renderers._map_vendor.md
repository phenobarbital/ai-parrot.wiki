# parrot.outputs.a2ui_renderers._map_vendor

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-visualizations/src/parrot/outputs/a2ui_renderers/_map_vendor.py)

Name -> locally-vendored-file mapping for folium's default CDN resources
(FEAT-522, TASK-2785).

``folium.Map()`` and ``folium.plugins.MarkerCluster()`` both declare their
own default external JS/CSS resources via ``JSCSSMixin.default_js`` /
``default_css`` (class-level ``list[tuple[name, url]]`` attributes — see
``folium_map.py``'s module docstring / spec §2 "Why not
`folium.Map.add_js_link()`/`.add_css_link()`" for why this feature does not
mutate those lists directly).

This module provides the static, read-once-at-import-time lookup table from
each ``(name, cdn_url)`` pair's ``name`` to the local vendored copy of that
exact file, living flat in ``formats/assets/`` (same placement convention as
``chart.umd.min.js`` / ``echarts.min.js`` — see ``interactive_html.py:140-148``
for the precedent this mirrors).

This module intentionally does NOT read file *contents* or build any
``data:`` URIs — that is TASK-2787's job
(``folium_map.build_map_document()``'s offline data-URI swap). This module
only maps ``name -> Path``.

## Attribute `VENDORED_ASSET_PATHS`

Type: `dict[str, Path]`
