# parrot.models.infographic

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/models/infographic.py)

Structured Infographic Output Models.

Defines block-based Pydantic models for infographic generation.
The LLM returns structured JSON using these models, and the frontend
is responsible for rendering each block type appropriately.

## Class `AccordionBlock`

Collapsible accordion sections with optional nested block content.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['accordion']` | `'accordion'` |  |
| `title` | `Optional[str]` |  | Accordion group title |
| `items` | `List[AccordionItem]` |  | List of collapsible accordion sections |
| `allow_multiple` | `bool` |  | Whether multiple sections can be expanded simultaneously |

## Class `AccordionItem`

A single collapsible item within an AccordionBlock.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `Optional[str]` |  | Unique ID; auto-generated if None |
| `title` | `str` |  | Accordion section title |
| `subtitle` | `Optional[str]` |  | Optional subtitle below title |
| `badge` | `Optional[str]` |  | Badge label (e.g., 'Weeks 1-2') |
| `badge_color` | `Optional[str]` |  | Badge background color |
| `number` | `Optional[int]` |  | Step number indicator |
| `number_color` | `Optional[str]` |  | Step number background color |
| `content_blocks` | `List[Any]` |  | Nested InfographicBlock items. Takes priority over html_content. |
| `html_content` | `Optional[str]` |  | Raw HTML content (escape hatch). Sanitized via nh3 before render. |
| `expanded` | `bool` |  | Whether the section is expanded by default |

## Class `BlockType`

Available infographic block types.

## Class `BulletListBlock`

Ordered or unordered list of items.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['bullet_list']` | `'bullet_list'` |  |
| `title` | `Optional[str]` |  | List heading |
| `items` | `List[Annotated[str, Field(max_length=500)]]` |  | List items (max 500 chars each). Each item supports markdown formatting. |
| `ordered` | `Optional[bool]` |  | Numbered list if True |
| `icon` | `Optional[str]` |  | Custom icon for list items (e.g., 'check', 'arrow', 'star') |
| `color` | `Optional[str]` |  | Dot indicator color as CSS hex value (e.g., '#534AB7') |
| `columns` | `Optional[int]` |  | Number of grid columns for multi-column layout (1-4) |
| `style` | `Optional[BulletListStyle]` |  | Visual style variant for the list |

## Class `BulletListStyle`

Visual style variants for BulletListBlock.

## Class `CalloutBlock`

Alert/info/warning box.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['callout']` | `'callout'` |  |
| `level` | `CalloutLevel` |  | Callout type: info, success, warning, error, tip |
| `title` | `Optional[str]` |  | Callout heading |
| `content` | `str` |  | Callout body text |

## Class `CalloutLevel`

Severity/type for callout blocks.

## Class `CardGridBlock`

Grid of cards (e.g., feature comparison, team roster).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['card_grid']` | `'card_grid'` |  |
| `title` | `Optional[I18nText]` |  | Card grid heading |
| `cards` | `List[GridCard]` |  | List of cards in the grid |
| `columns` | `int` | `3` | Number of grid columns |

## Class `ChainBlock`

Flow/chain diagram block — sequential process with labeled nodes.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['chain']` | `'chain'` |  |
| `title` | `Optional[I18nText]` |  | Chain diagram heading |
| `nodes` | `List[ChainNode]` |  | Ordered list of chain nodes |
| `direction` | `Literal['horizontal', 'vertical']` |  | Layout direction of the chain |

## Class `ChainNode`

A single node within a ChainBlock flow/chain diagram.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `I18nText` |  | Node label text |
| `description` | `Optional[I18nText]` |  | Optional supporting text for the node |
| `icon` | `Optional[str]` |  | Emoji or CSS icon class for the node |
| `color` | `Optional[str]` |  | Node accent color |

## Class `ChangelogEntry`

A single changelog entry for document chrome rendering.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` |  | Version label, e.g. '1.0' |
| `date` | `str` |  | Date or time label for this entry |
| `summary` | `I18nText` |  | Summary of the change |

## Class `ChartBlock`

Chart specification block. Frontend renders using its preferred library.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['chart']` | `'chart'` |  |
| `chart_type` | `ChartType` |  | Type of chart to render |
| `title` | `Optional[str]` |  | Chart title |
| `description` | `Optional[str]` |  | Caption or description |
| `labels` | `List[str]` |  | Category/axis labels (x-axis for bar/line, slices for pie) |
| `series` | `List[ChartDataSeries]` |  | One or more data series |
| `x_axis_label` | `Optional[str]` |  | X-axis label |
| `y_axis_label` | `Optional[str]` |  | Y-axis label |
| `y_axis_labels` | `Optional[List[Optional[str]]]` |  | [left, right] value-axis names; use when any series is on the right axis |
| `stacked` | `Optional[bool]` |  | Whether series are stacked |
| `show_legend` | `Optional[bool]` |  | Whether to show the legend |
| `layout` | `Optional[Literal['full', 'half']]` |  | Layout hint for the frontend renderer. 'half' marks the chart as half-width so consecutive half-width charts render side-by-side in a 2-column grid. Omit or set to 'full' for full-width rendering. |
| `color_by_sign` | `Optional[bool]` |  | When True, the frontend colors each data point by the sign of its value (positive vs negative) instead of by series. Intended for variance/delta charts (e.g. bar or waterfall) where positive and negative figures should read differently. The actual colors come from the frontend theme unless overridden via 'positive_color' / 'negative_color'. |
| `positive_color` | `Optional[str]` |  | Optional override color for positive values when 'color_by_sign' is enabled. CSS color value. When omitted, the frontend falls back to its theme's positive/success color. |
| `negative_color` | `Optional[str]` |  | Optional override color for negative values when 'color_by_sign' is enabled. CSS color value. When omitted, the frontend falls back to its theme's negative/danger color. |
| `trendline` | `Optional[bool]` |  | FEAT-527: whether the frontend should render a trend line over the chart data. Forwarded as-is to the A2UI Chart component's 'trendline' property (see StructuredChartConfig.trendline). |
| `x_axis_mode` | `Optional[Literal['category', 'time']]` |  | FEAT-527: x-axis scale hint — 'category' (default, discrete labels) or 'time' (labels are parsed as ISO 8601 timestamps). Forwarded as 'xAxisMode' to the A2UI Chart component (see StructuredChartConfig.x_axis_mode). |

### Method `ChartBlock.to_chart_config`

Convert to the agnostic StructuredChartConfig shape.

Translates the infographic ``labels`` / ``series`` representation to
the ``x`` / ``y`` / ``data`` column-oriented format used by the
frontend-agnostic config.

`to_chart_config() -> Any`

Returns: `Any` — class:`~parrot.models.outputs.StructuredChartConfig` instance.

### Method `ChartBlock.from_chart_config`

Create a ChartBlock from an agnostic StructuredChartConfig.

Translates the ``x`` / ``y`` / ``data`` column-oriented format back
to the ``labels`` / ``series`` representation.

`from_chart_config(cfg: Any, **kwargs: Any) -> ChartBlock`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cfg` | `Any` |  | A :class:`~parrot.models.outputs.StructuredChartConfig` instance. |
| `**kwargs` | `Any` | `{}` | Additional fields to pass to the ChartBlock constructor (e.g. ``layout``). |

Returns: `ChartBlock` — class:`ChartBlock` instance.

## Class `ChartDataSeries`

A single data series for chart rendering.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Series name/label |
| `values` | `List[Union[int, float, None]]` |  | Data values corresponding to labels |
| `color` | `Optional[str]` |  | Series color |
| `axis` | `Optional[SeriesAxis]` |  | 'right' puts this series on a second value axis; default is left |

## Class `ChartType`

Supported chart types for ChartBlock.

## Class `ChecklistBlock`

Visual checkbox-style list with optional checked/unchecked state.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['checklist']` | `'checklist'` |  |
| `title` | `Optional[str]` |  | Checklist heading |
| `items` | `List[ChecklistItem]` |  | List of checklist items with checked state |
| `style` | `Optional[Literal['default', 'acceptance', 'todo', 'compact']]` |  | Visual style variant |

## Class `ChecklistItem`

A single item in a ChecklistBlock.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Checklist item text |
| `checked` | `bool` |  | Whether the item is checked |
| `description` | `Optional[str]` |  | Optional description below the item text |

## Class `CodeBlock`

Code snippet block with optional language hint and line highlights.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['code']` | `'code'` |  |
| `title` | `Optional[I18nText]` |  | Code block heading |
| `code` | `str` |  | Raw source text, rendered verbatim |
| `language` | `Optional[str]` |  | Language hint, e.g. 'python' |
| `highlight_lines` | `Optional[List[int]]` |  | 1-based line numbers to highlight |

## Class `CodePalette`

Syntax-highlight token colors for CodeBlock rendering.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `keyword` | `str` |  | Keyword token color |
| `string` | `str` |  | String literal token color |
| `comment` | `str` |  | Comment token color |
| `number` | `str` |  | Number literal token color |
| `function` | `str` |  | Function name token color |
| `background` | `str` |  | Code block background color |
| `text` | `str` |  | Default code text color |

## Class `ColumnDef`

Column definition for TableBlock with optional styling.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `header` | `str` |  | Column header text |
| `width` | `Optional[str]` |  | CSS width (e.g., '200px', '30%') |
| `align` | `Optional[Literal['left', 'center', 'right']]` |  | Text alignment for this column |
| `color` | `Optional[str]` |  | Accent color for the column header |
| `type` | `Optional[str]` |  | Storage type of the column (TableColumn.type vocabulary): string\|integer\|number\|boolean\|date\|datetime\|time\|duration\|any |
| `format` | `Optional[str]` |  | Display hint (TableColumn.format vocabulary): currency\|percent\|... percent means a RATIO: send 0.683 with format='percent', never '68.3%' |

## Class `DividerBlock`

Visual separator between sections.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['divider']` | `'divider'` |  |
| `style` | `Optional[Literal['solid', 'dashed', 'dotted', 'gradient']]` |  | Divider visual style |

## Class `DocumentMeta`

Top-level document metadata for chrome rendering.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `Optional[str]` |  | Document version label |
| `status` | `Optional[str]` |  | Document status, e.g. 'approved' |
| `author` | `Optional[str]` |  | Document author name |
| `changelog` | `Optional[List[ChangelogEntry]]` |  | Ordered list of changelog entries |

## Class `GridCard`

A single card within a CardGridBlock.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `I18nText` |  | Card title text |
| `body` | `Optional[I18nText]` |  | Card body text |
| `icon` | `Optional[str]` |  | Emoji or CSS icon class for the card |
| `color` | `Optional[str]` |  | Card accent color |

## Class `HeroCardBlock`

Key metric card with value, label, and optional trend indicator.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['hero_card']` | `'hero_card'` |  |
| `label` | `str` |  | Metric label (e.g., 'Total Revenue') |
| `value` | `Union[str, int, float]` |  | Metric value. A formatted string (e.g., '$1.2M', '98%') renders verbatim; a number is formatted per `format` (send a ratio as 0.683 with format='percent', never as '68.3%') |
| `format` | `Optional[Literal['percent', 'currency', 'number']]` |  | Only applies to a numeric value; percent means a RATIO (0.683 -> 68.3%) |
| `unit` | `Optional[str]` |  | Appended after a space unless format='percent' (e.g., 'visits') |
| `icon` | `Optional[str]` |  | Icon identifier (e.g., 'money', 'users', 'chart', 'time', 'target') |
| `trend` | `Optional[TrendDirection]` |  | Trend direction |
| `trend_value` | `Optional[str]` |  | Trend change text (e.g., '+12.5%', '-3 pts') |
| `comparison_period` | `Optional[str]` |  | Period for comparison (e.g., 'vs last month') |
| `color` | `Optional[str]` |  | Accent color for this card (CSS color value) |

## Attribute `I18nText`

Bilingual text: plain ``str`` for single-language content, or
``{"en": "...", "es": "..."}`` for locale-dispatched content.

``str`` is listed first in the union so Pydantic v2 prefers it for
plain-string payloads, keeping every existing single-language payload
valid without changes. The dict form must be non-empty with non-empty
string values (see :func:`_validate_i18n_text`).

## Class `ImageBlock`

Image reference block.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['image']` | `'image'` |  |
| `url` | `Optional[str]` |  | Image URL |
| `base64` | `Optional[str]` |  | Base64-encoded image data |
| `alt` | `str` |  | Alt text description |
| `caption` | `Optional[str]` |  | Image caption |
| `width` | `Optional[str]` |  | CSS width (e.g., '100%', '400px') |

## Attribute `InfographicBlock`

## Class `InfographicResponse`

Structured infographic output returned by get_infographic().

Contains an ordered list of typed blocks that the frontend
renders according to its own design system.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `template` | `Optional[str]` |  | Template name used to generate this infographic |
| `theme` | `Optional[str]` |  | Color theme hint (e.g., 'light', 'dark', 'corporate', 'vibrant') |
| `blocks` | `List[Annotated[InfographicBlock, Discriminator(type)]]` |  | Ordered list of content blocks forming the infographic |
| `metadata` | `Optional[Dict[str, Any]]` |  | Extra metadata (data sources, generation params, etc.) |
| `document_meta` | `Optional[DocumentMeta]` |  | Optional document chrome metadata (version, status, changelog) |

## Class `JSBundle`

Declarative JavaScript bundle attached to an InfographicTemplate.

When ``scope='cdn'``, the ``url`` and ``sri_hash`` fields are required so
the HTML-serving CSP can whitelist the origin and SRI hash.  When
``scope='inline'``, the ``inline`` field must contain the JavaScript
source verbatim.

The enhance prompt lists the allowed bundles to the LLM; the
``build_csp_headers`` helper (parrot/handlers/csp.py) uses the ``url``
origins to build the ``script-src`` directive.

Example (CDN)::

    JSBundle(
        name="echarts",
        scope="cdn",
        url="https://cdn.jsdelivr.net/npm/echarts@5/dist/echarts.min.js",
        sri_hash="sha384-AAAA...",
    )

Example (inline)::

    JSBundle(name="sparkline", scope="inline", inline="/* sparkline js */")

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Stable bundle identifier (e.g. 'echarts'). |
| `url` | `Optional[str]` | `None` | CDN URL — required when scope='cdn'. |
| `inline` | `Optional[str]` | `None` | Inline JavaScript source — required when scope='inline'. |
| `sri_hash` | `Optional[str]` | `None` | 'sha384-…' integrity hash — required when scope='cdn'. |
| `scope` | `Literal['inline', 'cdn']` | `'inline'` | Delivery mechanism: 'inline' (embedded) or 'cdn' (external URL). |

## Class `MethodBadgePalette`

Color tokens for HTTP method badges in micro-syntax.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `get` | `str` |  | GET method badge color |
| `post` | `str` |  | POST method badge color |
| `put` | `str` |  | PUT method badge color |
| `delete` | `str` |  | DELETE method badge color |
| `patch` | `str` |  | PATCH method badge color |

## Class `ProgressBlock`

Progress/completion indicators.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['progress']` | `'progress'` |  |
| `title` | `Optional[str]` |  | Section heading |
| `items` | `List[ProgressItem]` |  | List of progress indicators |

## Class `ProgressItem`

A single progress indicator.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  | Progress item label |
| `value` | `float` |  | Completion percentage (0-100) |
| `color` | `Optional[str]` |  | Progress bar color |
| `target` | `Optional[float]` |  | Target value to display as reference |

## Class `QuoteBlock`

Highlighted quote or testimonial.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['quote']` | `'quote'` |  |
| `text` | `str` |  | Quote text |
| `author` | `Optional[str]` |  | Attribution |
| `source` | `Optional[str]` |  | Source reference |

## Alias `SeriesAxis`

Re-exported from [`parrot.models.outputs.SeriesAxis`](API-Reference-parrot.models.outputs).

## Class `StepItem`

A single step within a StepsBlock step-by-step guide.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `I18nText` |  | Step label text |
| `description` | `Optional[I18nText]` |  | Optional supporting text for the step |
| `icon` | `Optional[str]` |  | Emoji or CSS icon class for the step |
| `color` | `Optional[str]` |  | Step accent color |

## Class `StepsBlock`

Step-by-step guide with numbered/labeled stages.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['steps']` | `'steps'` |  |
| `title` | `Optional[I18nText]` |  | Steps guide heading |
| `steps` | `List[StepItem]` |  | Ordered list of steps |
| `style` | `Literal['numbered', 'icon']` |  | Visual style for step markers |

## Class `SummaryBlock`

Rich text summary paragraph.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['summary']` | `'summary'` |  |
| `title` | `Optional[str]` |  | Section heading |
| `content` | `str` |  | Summary text content. Supports markdown formatting. |
| `highlight` | `Optional[bool]` |  | Whether to visually emphasize this block |

## Class `TabPane`

A single tab pane within a TabViewBlock.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  | Unique slug identifier for this tab |
| `label` | `str` |  | Tab button label text |
| `icon` | `Optional[str]` |  | Emoji or CSS icon class for the tab button |
| `blocks` | `List[Any]` |  | InfographicBlock items inside this tab pane. |

## Class `TabViewBlock`

Tabbed navigation block containing multiple content panes.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['tab_view']` | `'tab_view'` |  |
| `tabs` | `List[TabPane]` |  | List of tab panes (minimum 2 required) |
| `active_tab` | `Optional[str]` |  | ID of the default active tab (defaults to first tab) |
| `style` | `Optional[Literal['pills', 'underline', 'boxed']]` |  | Tab navigation visual style |

## Class `TableBlock`

Tabular data block.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['table']` | `'table'` |  |
| `title` | `Optional[str]` |  | Table caption/title |
| `columns` | `Union[List[str], List[ColumnDef]]` |  | Column header names (str) or ColumnDef objects with styling |
| `rows` | `List[List[Any]]` |  | Row data, each row is a list of cell values |
| `highlight_first_column` | `Optional[bool]` |  | Visually emphasize the first column as row headers |
| `sortable` | `Optional[bool]` |  | Whether the frontend should allow column sorting |
| `style` | `Optional[TableStyle]` |  | Visual style variant for the table |
| `responsive` | `Optional[bool]` |  | Wrap table in a responsive scroll container |
| `caption` | `Optional[str]` |  | HTML caption element text |

## Class `TableStyle`

Visual style variants for TableBlock.

## Class `ThemeConfig`

CSS variable configuration for infographic HTML themes.

Each theme defines color tokens and font settings that map to
CSS custom properties on :root. The ``to_css_variables()`` method
generates the CSS block consumed by ``InfographicHTMLRenderer``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Theme identifier |
| `primary` | `str` |  | Primary brand color |
| `primary_dark` | `str` |  | Darker primary shade |
| `primary_light` | `str` |  | Lighter primary shade |
| `accent_green` | `str` |  | Success / positive accent |
| `accent_amber` | `str` |  | Warning / attention accent |
| `accent_red` | `str` |  | Error / negative accent |
| `neutral_bg` | `str` |  | Card / section background |
| `neutral_border` | `str` |  | Border color |
| `neutral_muted` | `str` |  | Muted / secondary text |
| `neutral_text` | `str` |  | Primary text color |
| `body_bg` | `str` |  | Page background color |
| `font_family` | `str` |  | CSS font-family stack |
| `code_palette` | `Optional[CodePalette]` |  | Syntax-highlight token colors for CodeBlock rendering |
| `method_badge_palette` | `Optional[MethodBadgePalette]` |  | Color tokens for HTTP method badges in micro-syntax |
| `surface_bg` | `Optional[str]` |  | Card/surface background (derives from neutral_bg if unset) |
| `soft_primary` | `Optional[str]` |  | Pill/chip tinted background (derives from primary if unset) |
| `callout_info_bg` | `Optional[str]` |  | Info callout background |
| `callout_success_bg` | `Optional[str]` |  | Success callout background |
| `callout_warning_bg` | `Optional[str]` |  | Warning callout background |
| `callout_error_bg` | `Optional[str]` |  | Error callout background |
| `callout_tip_bg` | `Optional[str]` |  | Tip callout background |
| `on_primary` | `Optional[str]` |  | Text/ink color on top of a primary/accent background (FEAT-301) |
| `callout_success_text` | `Optional[str]` |  | Success callout heading text color (FEAT-301) |
| `callout_warning_text` | `Optional[str]` |  | Warning callout heading text color (FEAT-301) |
| `callout_error_text` | `Optional[str]` |  | Error callout heading text color (FEAT-301) |
| `callout_tip_text` | `Optional[str]` |  | Tip callout heading text color (FEAT-301) |
| `accent_teal` | `Optional[str]` |  | Teal accent used by the tip callout's border (FEAT-301) |
| `content_width` | `Optional[str]` |  | Max content width, e.g. '1400px' (derives to '1200px' if unset) |
| `radius` | `Optional[str]` |  | Base border-radius, e.g. '10px' (derives to '8px' if unset) |
| `density` | `Optional[str]` |  | Layout density — 'comfortable' or 'compact' (derives to 'comfortable' if unset) |
| `shadow` | `Optional[str]` |  | Base box-shadow; 'none' for print (derives to a soft default shadow if unset) |
| `mono_family` | `Optional[str]` |  | Monospace stack for numerics (derives to a system monospace stack if unset) |
| `panel_bg` | `Optional[str]` |  | Panel/section surface (derives from surface_bg, then neutral_bg, if unset) |
| `panel_border` | `Optional[str]` |  | Panel border (derives from neutral_border if unset) |
| `header_bg` | `Optional[str]` |  | Table header fill (derives from primary if unset) |
| `header_text` | `Optional[str]` |  | Table header ink (derives from on_primary, then '#ffffff', if unset) |

### Method `ThemeConfig.to_css_variables`

Generate a CSS ``:root`` block with custom properties.

`to_css_variables() -> str`

Returns: `str` — A string like ``:root { --primary: #6366f1; ... }``

## Class `ThemeRegistry`

Registry for infographic HTML themes.

Provides ``register``, ``get``, and ``list_themes`` following the
same pattern as ``InfographicTemplateRegistry``.

### Method `ThemeRegistry.register`

Register a theme configuration.

`register(theme: ThemeConfig) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `theme` | `ThemeConfig` |  | ThemeConfig instance to register. |

### Method `ThemeRegistry.get`

Retrieve a theme by name.

`get(name: str) -> ThemeConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Theme identifier. |

Returns: `ThemeConfig` — The matching ThemeConfig.

Raises:

- `KeyError` — If the theme name is not registered.

### Method `ThemeRegistry.list_themes`

Return names of all registered themes.

`list_themes() -> List[str]`

Returns: `List[str]` — Sorted list of theme names.

### Method `ThemeRegistry.list_themes_detailed`

Return theme summaries with key colour tokens.

`list_themes_detailed() -> List[Dict[str, str]]`

Returns: `List[Dict[str, str]]` — List of dicts containing name, primary, neutral_bg, body_bg, sorted by name.

## Class `TimelineBlock`

Chronological sequence of events.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['timeline']` | `'timeline'` |  |
| `title` | `Optional[str]` |  | Timeline heading |
| `events` | `List[TimelineEvent]` |  | Ordered list of timeline events |

## Class `TimelineEvent`

A single event in a timeline.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `date` | `str` |  | Date or time label |
| `title` | `str` |  | Event title |
| `description` | `Optional[str]` |  | Event details |
| `icon` | `Optional[str]` |  | Event icon |
| `color` | `Optional[str]` |  | Event accent color |

## Class `TitleBlock`

Main title/subtitle header block.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `Literal['title']` | `'title'` |  |
| `title` | `str` |  | Main heading text |
| `subtitle` | `Optional[str]` |  | Secondary heading or tagline |
| `author` | `Optional[str]` |  | Author or source attribution |
| `date` | `Optional[str]` |  | Date or time period covered |
| `logo_url` | `Optional[str]` |  | URL to logo image |

## Class `TrendDirection`

Trend direction for hero card metrics.

## Function `derive_soft`

Derive a soft/tinted background from a hex color.

Used for pill backgrounds, chip tints, and callout backgrounds where a
low-opacity wash of an accent color is wanted over the page background.

`derive_soft(hex_color: str, alpha: float = 0.12) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `hex_color` | `str` |  | A 3-, 6-, or 8-digit hex color (``#rgb`` / ``#rrggbb``). |
| `alpha` | `float` | `0.12` | Opacity of the returned color, 0.0-1.0. |

Returns: `str` — An ``rgba(r, g, b, a)`` string — accepted by ``_CSS_COLOR_RE``.

Raises:

- `ValueError` — If ``hex_color`` is not a parseable hex color or ``alpha``
is outside 0.0-1.0.

## Attribute `theme_registry`
