# parrot.models.outputs

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/models/outputs.py)

## Class `BoundingBox`

Represents a detected object with its location and details.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `object_id` | `str` |  | Unique identifier for this detection |
| `brand` | `str` |  | Product brand (Epson, HP, Canon, etc.) |
| `model` | `Optional[str]` |  | Product model if identifiable |
| `product_type` | `str` |  | Type of product (printer, scanner, ink cartridge, etc.) |
| `description` | `str` |  | Brief description of the product |
| `confidence` | `float` |  | Confidence level (0.0 to 1.0) |
| `bbox` | `List[float]` |  | Bounding box coordinates [x1, y1, x2, y2] as normalized values (0.0-1.0) |

## Class `ChartCenterText`

Centre label of a donut chart (FEAT-950).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Optional[str]` | `None` | 'total' (the sum of the slices) or a short literal. |
| `caption` | `Optional[str]` | `None` | Small caption under the value. |

## Class `ChartSeriesStyle`

Per-series line style of a Chart (FEAT-977 D5).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `line` | `Literal['solid', 'dashed', 'dotted']` | `'solid'` | Line dash of the series. |

## Attribute `ChartType`

Supported chart types for StructuredChartConfig (FEAT-527 added gauge,
funnel, waterfall, heatmap, treemap for A2UI/infographic parity).

## Class `ImageGenerationPrompt`

Input schema for generating an image.

Carries the full homologated attribute surface shared by both the Gemini
(``generate_image``) and Imagen (``generate_images``) backends. Individual
method kwargs always take precedence over the fields set here.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The main text prompt describing the desired image. |
| `styles` | `Optional[List[str]]` |  | Optional list of styles to apply (e.g., 'photorealistic', 'cinematic', 'anime'). |
| `model` | `str` |  | The image generation model to use. |
| `negative_prompt` | `Optional[str]` |  | A description of what to avoid in the image (Imagen only). |
| `aspect_ratio` | `str` | `'1:1'` | The desired aspect ratio (e.g., '1:1', '16:9', '9:16'). |
| `resolution` | `Optional[str]` | `'1K'` | The desired resolution / image size (e.g., '1K', '2K', '4K'). |
| `auto_upscale` | `Optional[bool]` | `False` | Whether to automatically upscale the generated image. |
| `number_of_images` | `int` | `1` | How many images to generate per request. |
| `person_generation` | `str` | `'allow_adult'` | Person generation policy: 'allow_all', 'allow_adult', or 'dont_allow' (Imagen only). |
| `safety_filter_level` | `str` | `'BLOCK_ONLY_HIGH'` | Safety filter threshold (e.g., 'BLOCK_ONLY_HIGH', 'BLOCK_MEDIUM_AND_ABOVE', 'BLOCK_LOW_AND_ABOVE'). |
| `seed` | `Optional[int]` | `None` | Optional seed for reproducible generation. |
| `add_watermark` | `bool` | `False` | Whether to add a SynthID watermark (Imagen only). |
| `output_mime_type` | `str` | `'image/png'` | Output image MIME type (e.g., 'image/png', 'image/jpeg'). |
| `service_tier` | `Optional[str]` | `None` | Optional service tier (e.g., 'flex'); applies to the Gemini backend. |

## Class `MapAggregateHue`

Dominant-category rule of an aggregated region layer (FEAT-985 D6).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `field` | `str` |  | Category column of the rows; the region takes the value with the largest weight. |
| `weight` | `Optional[str]` | `None` | Numeric column summed per category; None = row count. |

## Class `MapAggregateMeasure`

One aggregated region property (FEAT-985 D6).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `aggregate` | `Literal['sum', 'ratio', 'countDistinct']` |  | sum \| ratio (Σnum/Σden) \| countDistinct. |
| `field` | `Optional[str]` | `None` | sum / countDistinct: the row column. |
| `numerator` | `Optional[str]` | `None` | ratio: column summed above the line. |
| `denominator` | `Optional[str]` | `None` | ratio: column summed below the line. |

## Class `MapColumn`

Per-column contract for a map layer (same vocabulary as TableColumn).

Carries the minimum information a frontend map library needs to
render a column correctly: the key name, its storage type, a human
label, and an optional display-format hint.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Column key — must match a key in every data row dict / feature.properties. |
| `type` | `str` |  | Storage type vocabulary: ``string`` \| ``integer`` \| ``number`` \| ``boolean`` \| ``date`` \| ``datetime`` \| ``time`` \| ``duration`` \| ``any``. |
| `title` | `str` |  | Human-readable column label (defaults to ``name`` as-is; the renderer may refine it via a narrow LLM pass). |
| `format` | `Optional[str]` | `None` | Optional display hint for ambiguous columns: ``currency`` \| ``percent`` \| ``email`` \| ``uri`` \| ``enum`` \| ``id`` \| ``code``. This is a *hint* for the frontend — it does NOT change the base storage type. |

## Class `MapLayer`

One layer per dataset — data schema + presentation schema (FEAT-221).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `layer` | `str` |  | Leaflet layer id / GeoJSON source discriminator. |
| `columns` | `List[MapColumn]` |  | Per-column contract for this layer (name / type / title / format). |
| `tooltip_template` | `Optional[str]` | `None` | Python ``str.format_map`` template applied client-side over ``feature.properties`` (compact, G8 — no per-element strings). |
| `label_field` | `Optional[str]` | `None` | Property key used for the marker label. |
| `data_shape` | `Literal['geojson', 'rows']` | `'geojson'` | Per-layer data payload shape: ``"geojson"`` passes features through; ``"rows"`` flattens to canonical row dicts (G6). |
| `total_count` | `int` | `0` | Per-dataset true count before capping (G10). |
| `capped` | `bool` | `False` | True when the per-dataset result was truncated at the hard cap. |
| `geodesic` | `Optional[bool]` | `None` | Whether the executed path was geodesic (True) or spherical-approximate (False). Sourced from ``SpatialLayerResult``. |
| `marker_color` | `Optional[str]` | `None` | Optional marker/pin color for every feature in this layer, derived from the user's request (piggyback — no extra LLM call). A canonical CSS color name (e.g. ``"red"``, ``"blue"``) or a hex string (e.g. ``"#1f77b4"``). ``None`` = the frontend uses its default marker color. |
| `size_field` | `Optional[str]` | `None` | Numeric column sizing each marker (radius ~ sqrt(value)). |
| `color_field` | `Optional[str]` | `None` | Categorical column colouring each marker; the renderer adds a legend. |
| `regions` | `Optional[Literal['us-states', 'ca-provinces']]` | `None` | Renderer-provided region geometry; rows join by regionField. |
| `region_field` | `Optional[str]` | `None` | Column with the region code or name (USPS code / state name; CA postal abbreviation / province name). |
| `value_field` | `Optional[str]` | `None` | Numeric column filling each region on a sequential scale. |
| `color_scale` | `Optional[Literal['blues', 'heat']]` | `None` | Sequential palette for valueField; renderer default 'blues'. |
| `label` | `Optional[str]` | `None` | Display name of the layer (legend, layer control); default = layer. |
| `category_order` | `Optional[List[str]]` | `None` | colorField values in colour-assignment order (theme categorical role; first 8 coloured, rest 'Others'). |
| `neutral_values` | `Optional[List[str]]` | `None` | colorField values drawn in the theme's neutral colour (no categorical slot). |
| `intensity_field` | `Optional[str]` | `None` | Region layers with colorField: numeric 0..1 column lightening/darkening each region's hue. |
| `marker_shape` | `Optional[Literal['dot', 'flag']]` | `None` | Point marker shape; renderer default 'dot'. |
| `toggle` | `Optional[bool]` | `None` | List the layer in the map's layer control (checkbox). |
| `visible` | `Optional[bool]` | `None` | Initial visibility of a toggle layer; default true. |
| `aggregate` | `Optional[MapLayerAggregate]` | `None` | Region layers: group the (filtered) rows by regionField into hue + measures. |
| `tone` | `Optional[Literal['primary', 'positive', 'negative']]` | `None` | Single hue of a region layer without colorField/splitFields (theme role). |
| `split_fields` | `Optional[List[MapSplitField]]` | `None` | Insets framings: vertical bands per region, widths proportional to these numeric fields. |
| `split_domain` | `Optional[str]` | `None` | Colour domain (a category column name) of the band labels. |

## Class `MapLayerAggregate`

Region layers: group the (filtered) rows by regionField into hue + measures (FEAT-985 D6).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `hue` | `Optional[MapAggregateHue]` | `None` | Dominant category per region. |
| `measures` | `dict[str, MapAggregateMeasure]` |  | Aggregated property name -> measure. |

## Class `MapQuery`

Echoed spatial filter query — carries the originating search parameters (FEAT-221).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `point` | `Tuple[float, float]` |  | (lat, lng) echoed from ``SpatialFilterSpec.point``. |
| `radius` | `float` |  | Search radius. |
| `unit` | `Literal['mi', 'km', 'm']` |  | Distance unit. |

## Class `MapSplitField`

One band of a split-fill region (FEAT-985 D15).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `field` | `str` |  | Numeric column; the band width is its share of the region's sum. |
| `label` | `str` |  | Band label; its colour comes from the splitDomain domain. |

## Class `MapViewport`

Map viewport hints — computed from feature bounds (FEAT-221).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `bbox` | `Optional[List[float]]` | `None` | [min_lng, min_lat, max_lng, max_lat] bounding box. |
| `center` | `Optional[Tuple[float, float]]` | `None` | (lat, lng) optional center — frontend may derive from bbox. |
| `zoom` | `Optional[int]` | `None` | Optional zoom-level hint. |

## Class `ObjectDetectionResult`

A list of all prominent items detected in the image.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `analysis` | `str` |  | A detailed text analysis of the image that answers the user's prompt. |
| `total_count` | `int` |  | Total number of products detected |
| `detections` | `List[BoundingBox]` |  | A list of bounding boxes for all prominent detected objects. |

## Alias `OutputFormat`

Re-exported from [`parrot.models.basic.OutputFormat`](API-Reference-parrot.models.basic).

## Class `OutputMode`

Output mode enumeration

## Class `OutputType`

Types of outputs that can be rendered

## Class `ProductReview`

Structured product review response.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `product_id` | `str` |  | Unique identifier for the product being reviewed |
| `product_name` | `str` |  | Name of the product being reviewed |
| `review_text` | `str` |  | The text of the product review |
| `rating` | `float` |  | Rating given to the product |
| `sentiment` | `Literal['positive', 'negative', 'neutral']` |  | Sentiment of the review |
| `key_features` | `list[str]` |  | Key features highlighted in the review |

## Class `SentimentAnalysis`

Structured sentiment analysis response.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `sentiment` | `Literal['positive', 'negative', 'neutral', 'mixed']` |  | Overall sentiment classification |
| `confidence_level` | `float` |  | Confidence level as decimal between 0 and 1 |
| `emotional_indicators` | `List[str]` |  | List of words/phrases that indicate emotional content |
| `reason` | `str` |  | Explanation of the sentiment analysis |

## Attribute `SeriesAxis`

## Attribute `SeriesMark`

## Class `SpeakerConfig`

Configuration for a single speaker in speech generation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The name of the speaker in the script (e.g., 'Joe', 'Narrator'). |
| `voice` | `str` |  | The pre-built voice name to use (e.g., 'Kore', 'Puck', 'Chitose'). |
| `gender` | `Optional[str]` |  | The gender associated with the voice (e.g., 'Male', 'Female'). |

## Class `SpeechGenerationPrompt`

Input schema for generating speech from text.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The text to be converted to speech. For multiple speakers, use their names (e.g., 'Joe: Hello. Jane: Hi there.'). |
| `speakers` | `List[SpeakerConfig]` |  | A list of speaker configurations. Use one for a single voice, multiple for a conversation. |
| `model` | `Optional[str]` | `None` | The text-to-speech model to use. |
| `language` | `Optional[str]` |  | Language code for the conversation. |

## Class `StructuredChartConfig`

Library-agnostic chart configuration mirroring the frontend AppChartConfig.

Accepts data rows on input (for column validation), but the renderer excludes
the ``data`` field from the serialized output — rows are routed to
``response.data`` instead (see StructuredChartRenderer).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `ChartType` |  | Chart type (e.g. "bar", "line", "map"). |
| `x` | `str` |  | Categorical/label column name. |
| `y` | `List[str]` |  | One or more value column names (multi-series). |
| `stacked` | `Optional[bool]` | `None` | Whether to stack series (bar/area/line). |
| `trendline` | `Optional[bool]` | `None` | Whether to render a trend line. |
| `split_series` | `Optional[bool]` | `None` | Render each y series as a separate chart. |
| `show_legend` | `Optional[bool]` | `None` | Whether to display the chart legend. |
| `x_axis_mode` | `Optional[XAxisMode]` | `None` | Axis scale — "category" or "time" (ISO 8601 strings required). |
| `series_types` | `Optional[List[Optional[SeriesMark]]]` | `None` | Per-series mark, parallel to ``y``. This is what lets a chart be a combination — bars for the counts and a line for the one series that is read as a shape rather than a quantity. An entry that is absent or null means the chart's own ``type``. |
| `y_axis_labels` | `Optional[List[Optional[str]]]` | `None` | Axis names, parallel to the axes: [left, right]. `yAxisLabel` names one axis, which is enough until a chart has two — and a combination always does. An unnamed right-hand scale running 0 to 80 beside counts of events is a number nobody can read. |
| `series_axes` | `Optional[List[Optional[SeriesAxis]]]` | `None` | Per-series axis, parallel to ``y``: "left" (the default) or "right". A combination usually needs it — a completion RATE plotted against the same scale as a count of events sits flat on the floor of the chart and shows nothing. Declaring it beats leaving a renderer to guess which series share a scale. |
| `palette` | `Optional[List[str]]` | `None` | Optional list of hex colour strings. |
| `color_by_sign` | `Optional[bool]` | `None` | Colour bars/points by positive/negative value. |
| `negative_color` | `Optional[str]` | `None` | Hex colour for negative values when colorBySign is True. |
| `positive_color` | `Optional[str]` | `None` | Hex colour for positive values when colorBySign is True |
| `x_axis_label` | `Optional[str]` | `None` | Human-readable x-axis display label (overrides column name) |
| `y_axis_label` | `Optional[str]` | `None` | Human-readable y-axis display label |
| `layout` | `Optional[Literal['full', 'half']]` | `None` | "full" or "half" width hint (FEAT-527). |
| `map_name` | `Optional[str]` | `None` | GeoJSON map identifier (required when type="map"). |
| `title` | `Optional[str]` | `None` | Short chart title (≤1 line) shown as the card header. |
| `description` | `Optional[str]` | `None` | One short paragraph (natural language) summarizing the chart's key takeaway; shown as the message text alongside the chart. |
| `data` | `List[dict]` |  | Flat row list — INPUT-ONLY; excluded from output by the renderer. |
| `data_variable` | `Optional[str]` | `None` | The name of the pandas DataFrame variable you created in a tool (e.g. 'expense_breakdown') that holds the rows to chart. ALWAYS set this to the variable that contains the chart data. It is REQUIRED when the turn produced more than one DataFrame, so the system knows which one to use; x and y must be columns of that DataFrame. |
| `center_text` | `Optional[ChartCenterText]` | `None` | Centre label of a `donut` chart only; ignored by every other type and variant. |
| `end_labels` | `Optional[Union[bool, Literal['value', 'value-pct']]]` | `None` | Value labels at the bar ends of a horizontalBar: true, 'value' or 'value-pct'. |
| `rank` | `Optional[bool]` | `None` | Draw the first bar in the accent colour. |
| `thresholds` | `Optional[ToneThresholds]` | `None` | Colours bars or gauge bands by tone (goodAt / warnAt / direction). |
| `variant` | `Optional[Literal['half', 'split', 'ranked', 'minibars', 'dots', 'thermometer']]` | `None` | 'half' = half gauge (gauge only), 'split' = segmented bar, 'ranked' = top-N list. A chart with a variant emits no point clicks. |
| `limit` | `Optional[int]` | `None` | Top-N for the `ranked` variant. |
| `value_format` | `Optional[Literal['number', 'currency', 'percent']]` | `None` | Meaning of the y values for axis, tooltip and labels; percent values are ratios (0.05 = 5%). |
| `notation` | `Optional[Literal['full', 'compact']]` | `None` | Default full. compact: >= 1M -> 2 decimals + M, >= 1K -> 1 decimal + K; percent never compacted. |
| `sign_display` | `Optional[Literal['auto', 'always']]` | `None` | Default auto. always: positive values carry '+', for variance charts. |
| `point_labels` | `Optional[Union[bool, Literal['last', 'value-pct']]]` | `None` | Value label on every point (true) or only the last ('last'). |
| `series_styles` | `Optional[dict[str, ChartSeriesStyle]]` | `None` | Per y column style, e.g. {'budget': {'line': 'dashed'}}. |
| `color_by` | `Optional[Literal['series', 'category']]` | `None` | Default series. category: one palette colour per x category. |
| `category_order` | `Optional[List[str]]` | `None` | Category/series values in colour-assignment order. |
| `neutral_values` | `Optional[List[str]]` | `None` | Values drawn in the theme's neutral colour. |
| `legend_position` | `Optional[Literal['bottom', 'right']]` | `None` | Legend below (default) or right of the chart. |
| `series_domain` | `Optional[str]` | `None` | Category column the y series come from (colour domain of the series), e.g. worker_type. |
| `tone` | `Optional[Literal['primary', 'neutral', 'positive', 'negative']]` | `None` | Colour role of a single-series, non-category chart (default primary). |
| `legend_values` | `Optional[Literal['value', 'pct', 'value-pct']]` | `None` | Pie/donut legend rows: value, pct or value-pct. |

## Class `StructuredMapConfig`

Framework-agnostic map configuration for FEAT-221.

Mirrors ``StructuredTableConfig``/``StructuredChartConfig`` — accepts data
on input (for column-name validation), but the renderer excludes the ``data``
field from the serialized output and routes per-layer payloads to
``response.data`` instead.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `layers` | `List[MapLayer]` |  | One ``MapLayer`` per dataset with data-schema + presentation hints. |
| `data` | `List[dict]` |  | Flat tabular rows — INPUT-ONLY; excluded from ``output``, routed to ``response.data`` by the renderer. |
| `datasets` | `List[dict]` |  | Per-layer GeoJSON/rows payloads — INCLUDED in ``output`` (unlike ``data``); stripped from the FEAT-224 artifact definition to keep chat storage lean. |
| `viewport` | `Optional[MapViewport]` | `None` | Viewport hints (bbox + optional center/zoom). |
| `query` | `Optional[MapQuery]` | `None` | Echoed ``SpatialFilterSpec`` parameters (point / radius / unit). |
| `base_layer` | `Optional[str]` | `None` | Optional base-tile/style hint for the frontend (e.g. an OSM tile URL template or a Mapbox style id). |
| `legend_placement` | `Optional[Literal['overlay', 'side']]` | `None` | Legend as an overlay (default) or a column left of the map. |
| `base_layer_attribution` | `Optional[str]` | `None` | Plain-text attribution shown with baseLayer (no HTML). |
| `framing` | `Optional[Literal['geo', 'us-ca-insets', 'us-insets']]` | `None` | geo (default) or a static insets picture of region layers (no tiles, no zoom). |
| `title` | `Optional[str]` | `None` | Short map title. |
| `description` | `Optional[str]` | `None` | Short prose description. |
| `explanation` | `Optional[str]` | `None` | Longer LLM-authored prose explanation of the spatial result. |

## Class `StructuredOutputConfig`

Configuration for structured output parsing.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `output_type` | `type` |  |  |
| `format` | `OutputFormat` | `OutputFormat.JSON` |  |
| `custom_parser` | `Optional[Callable[[str], Any]]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `output_type` | `type` |  |  |
| `format` | `OutputFormat` | `OutputFormat.JSON` |  |
| `custom_parser` | `Optional[Callable[[str], Any]]` | `None` |  |

### Method `StructuredOutputConfig.get_schema`

Extract JSON schema from output_type.
Supports both Pydantic models and dataclasses.

`get_schema() -> dict[str, Any]`

Returns: `dict[str, Any]`

### Method `StructuredOutputConfig.format_schema_instruction`

Format the schema as an instruction for the system prompt.

`format_schema_instruction() -> str`

Returns: `str`

## Class `StructuredTableConfig`

Framework-agnostic table configuration for FEAT-218.

Accepts data rows on input (for column-name validation), but the renderer
excludes the ``data`` field from the serialized output — rows are routed
to ``response.data`` instead (mirroring ``StructuredChartConfig``).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `columns` | `List[TableColumn]` |  | Per-column contract list (name / type / title / optional format). |
| `data` | `List[dict]` |  | Flat row list — INPUT-ONLY; excluded from ``output``, routed to ``response.data`` by the renderer. |
| `explanation` | `Optional[str]` | `None` | Optional prose description of how the table was derived (reused from the producing agent; absent → omitted). |
| `total_rows` | `Optional[int]` | `None` | Total number of rows before truncation (set when data originates from a larger dataset). |
| `truncated` | `bool` | `False` | ``True`` when the dataset was capped at ``row_limit`` and rows were dropped. |

## Class `TableColumn`

Per-column contract for a structured table output.

Carries the minimum information a frontend grid library needs to
render a column correctly: the key name, its storage type, a human
label, and an optional display-format hint.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Column key — must match a key in every data row dict. |
| `type` | `str` |  | Storage type vocabulary: ``string`` \| ``integer`` \| ``number`` \| ``boolean`` \| ``date`` \| ``datetime`` \| ``time`` \| ``duration`` \| ``any``. |
| `title` | `str` |  | Human-readable column label (defaults to ``name`` as-is; the renderer may refine it via a narrow LLM pass). |
| `format` | `Optional[str]` | `None` | Optional display hint for ambiguous columns: ``currency`` \| ``percent`` \| ``email`` \| ``uri`` \| ``enum`` \| ``id`` \| ``code``. This is a *hint* for the frontend — it does NOT change the base storage type. |

## Class `ToneThresholds`

Tone thresholds shared by KPICard, Chart and the ``threshold`` cell format (FEAT-950 D11).

``goodAt``/``warnAt`` are compared against the raw value as sent; their
order must suit ``direction`` (checked by the catalog validator, not here).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `good_at` | `float` |  |  |
| `warn_at` | `float` |  |  |
| `direction` | `Literal['higher', 'lower']` |  |  |

## Class `VideoGenerationPrompt`

Input schema for generating video content.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  | The text prompt describing the desired video content. |
| `number_of_videos` | `int` | `1` | The number of videos to generated per request. |
| `model` | `Optional[str]` | `None` | Video model id; None uses the registry default (e.g. 'gemini-omni-1.2-flash'). |
| `aspect_ratio` | `str` | `'16:9'` | The desired aspect ratio (e.g., '16:9', '9:16'). |
| `duration` | `Optional[int]` |  | Optional duration in seconds for the video. |
| `negative_prompt` | `Optional[str]` | `''` | A description of what to avoid in the video. |
| `resolution` | `Optional[str]` | `None` | Optional resolution (e.g., '1080p', '2K'); leave unset for models that reject it. |
| `smoothing` | `Optional[bool]` | `False` | Whether to apply frame rate smoothing to the generated video. |
| `seed` | `Optional[int]` | `None` | Optional seed for reproducible generation. |
| `include_audio` | `bool` | `True` | Whether to include generated audio. |

## Attribute `XAxisMode`

X-axis mode: 'category' for categorical labels, 'time' for ISO 8601 date strings.
