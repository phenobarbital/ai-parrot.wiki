# parrot.outputs.formats.mixins.emaps

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-visualizations/src/parrot/outputs/formats/mixins/emaps.py)

ECharts Geo Extension for AI-Parrot
Adds geographic visualization capabilities to EChartsRenderer

## Class `CoordinateValidator`

Validates and transforms geographic coordinates for ECharts

### Method `CoordinateValidator.is_valid_coordinate`

Validate if coordinates are within acceptable ranges

`is_valid_coordinate(lon: float, lat: float, region: str = 'world') -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `lon` | `float` |  | Longitude value |
| `lat` | `float` |  | Latitude value |
| `region` | `str` | `'world'` | Geographic region for bounds checking ("world", "usa", "europe", etc.) |

Returns: `bool` — True if coordinates are valid

### Method `CoordinateValidator.validate_coordinates`

Filter out invalid coordinates from a list

`validate_coordinates(coordinates: List[Tuple[float, float]], region: str = 'world') -> List[Tuple[float, float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `coordinates` | `List[Tuple[float, float]]` |  | List of (lon, lat) tuples |
| `region` | `str` | `'world'` | Geographic region for validation |

Returns: `List[Tuple[float, float]]` — List of valid coordinates

### Method `CoordinateValidator.calculate_center`

Calculate the center point of a set of coordinates

`calculate_center(coordinates: List[Tuple[float, float]]) -> Tuple[float, float]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `coordinates` | `List[Tuple[float, float]]` |  | List of (lon, lat) tuples |

Returns: `Tuple[float, float]` — Center point as (lon, lat)

### Method `CoordinateValidator.suggest_zoom`

Suggest appropriate zoom level based on coordinate spread

`suggest_zoom(coordinates: List[Tuple[float, float]]) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `coordinates` | `List[Tuple[float, float]]` |  | List of (lon, lat) tuples |

Returns: `float` — Suggested zoom level (1-12)

## Attribute `ECHARTS_GEO_EXTENSION`

## Class `EChartsGeoBuilder`

Helper class to build ECharts geo configurations programmatically

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `map_type` | `str` | `'USA'` | Base map to use ("USA", "world", or custom) |

### Method `EChartsGeoBuilder.set_title`

Set chart title

`set_title(text: str, **kwargs) -> EChartsGeoBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `EChartsGeoBuilder`

### Method `EChartsGeoBuilder.set_center`

Set map center point

`set_center(lon: float, lat: float) -> EChartsGeoBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `lon` | `float` |  |  |
| `lat` | `float` |  |  |

Returns: `EChartsGeoBuilder`

### Method `EChartsGeoBuilder.set_zoom`

Set map zoom level

`set_zoom(zoom: float) -> EChartsGeoBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `zoom` | `float` |  |  |

Returns: `EChartsGeoBuilder`

### Method `EChartsGeoBuilder.add_scatter_series`

Add a scatter plot series to the map

`add_scatter_series(data: List[Dict[str, Any]], name: str = 'Points', symbol_size: Union[int, str] = 10, color: str = '#c23531', **kwargs) -> EChartsGeoBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `List[Dict[str, Any]]` |  | List of point data [{"name": str, "value": [lon, lat, size]}] |
| `name` | `str` | `'Points'` | Series name |
| `symbol_size` | `Union[int, str]` | `10` | Point size (int or JS function as string) |
| `color` | `str` | `'#c23531'` | Point color |
| `**kwargs` |  | `{}` | Additional series options |

Returns: `EChartsGeoBuilder`

### Method `EChartsGeoBuilder.add_lines_series`

Add a lines series to show connections/routes

`add_lines_series(data: List[Dict[str, Any]], name: str = 'Routes', line_color: str = '#c23531', line_width: int = 2, **kwargs) -> EChartsGeoBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `List[Dict[str, Any]]` |  | List of line data [{"coords": [[lon1, lat1], [lon2, lat2]]}] |
| `name` | `str` | `'Routes'` | Series name |
| `line_color` | `str` | `'#c23531'` | Line color |
| `line_width` | `int` | `2` | Line width in pixels |
| `**kwargs` |  | `{}` | Additional series options |

Returns: `EChartsGeoBuilder`

### Method `EChartsGeoBuilder.add_heatmap_series`

Add a heatmap series

`add_heatmap_series(data: List[List[float]], name: str = 'Heatmap', color_range: Optional[List[str]] = None, **kwargs) -> EChartsGeoBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `List[List[float]]` |  | List of points [[lon, lat, value], ...] |
| `name` | `str` | `'Heatmap'` | Series name |
| `color_range` | `Optional[List[str]]` | `None` | Color gradient (default: blue-yellow-red) |
| `**kwargs` |  | `{}` | Additional series options |

Returns: `EChartsGeoBuilder`

### Method `EChartsGeoBuilder.add_choropleth_series`

Add a choropleth map series (colored regions)

`add_choropleth_series(data: List[Dict[str, Any]], name: str = 'Regions', color_range: Optional[List[str]] = None, **kwargs) -> EChartsGeoBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `List[Dict[str, Any]]` |  | List of region data [{"name": "State/Country", "value": number}] |
| `name` | `str` | `'Regions'` | Series name |
| `color_range` | `Optional[List[str]]` | `None` | Color gradient |
| `**kwargs` |  | `{}` | Additional series options |

Returns: `EChartsGeoBuilder`

### Method `EChartsGeoBuilder.auto_configure_from_data`

Automatically configure map center and zoom based on data

`auto_configure_from_data(coordinates: List[Tuple[float, float]], region: str = 'world') -> EChartsGeoBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `coordinates` | `List[Tuple[float, float]]` |  | List of (lon, lat) tuples |
| `region` | `str` | `'world'` | Geographic region for validation |

Returns: `EChartsGeoBuilder` — Self for chaining

### Method `EChartsGeoBuilder.build`

Build and return the complete configuration

`build() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `EChartsGeoBuilder.to_json`

Export configuration as JSON string

`to_json(indent: int = 2) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `indent` | `int` | `2` |  |

Returns: `str`

## Class `EChartsMapsMixin`

Mixin class to add geo/map capabilities to EChartsRenderer

This mixin adds methods for creating and validating geographic visualizations
to the existing EChartsRenderer without breaking existing functionality.

Usage in echarts.py:
    from ._echarts_geo_ext import EChartsMapsMixin

    @register_renderer(OutputMode.ECHARTS, system_prompt=ECHARTS_SYSTEM_PROMPT)
    class EChartsRenderer(EChartsMapsMixin, BaseChart):
        # ... existing methods ...

### Method `EChartsMapsMixin.create_geo_builder`

Factory method to create a geo builder

`create_geo_builder(map_type: str = 'USA') -> EChartsGeoBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `map_type` | `str` | `'USA'` | Base map type ("USA", "world", etc.) |

Returns: `EChartsGeoBuilder` — EChartsGeoBuilder instance

### Method `EChartsMapsMixin.validate_geo_config`

Validate a geo configuration

`validate_geo_config(config: Dict[str, Any]) -> Tuple[bool, Optional[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Dict[str, Any]` |  | ECharts configuration dict |

Returns: `Tuple[bool, Optional[str]]` — Tuple of (is_valid, error_message)

### Method `EChartsMapsMixin.render_geo_map`

Convenience method to quickly create a geo map

`render_geo_map(map_type: str = 'USA', title: Optional[str] = None, scatter_data: Optional[list] = None, choropleth_data: Optional[list] = None, auto_center: bool = True, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `map_type` | `str` | `'USA'` | Base map ("USA", "world") |
| `title` | `Optional[str]` | `None` | Map title |
| `scatter_data` | `Optional[list]` | `None` | Point data for scatter plot |
| `choropleth_data` | `Optional[list]` | `None` | Region data for choropleth |
| `auto_center` | `bool` | `True` | Auto-calculate center and zoom |
| `**kwargs` |  | `{}` | Additional options |

Returns: `Dict[str, Any]` — ECharts configuration dict

## Attribute `US_STATE_CENTERS`

## Function `get_echarts_system_prompt_with_geo`

Combine base ECharts prompt with geo extension

`get_echarts_system_prompt_with_geo(base_prompt: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_prompt` | `str` |  | Original ECHARTS_SYSTEM_PROMPT |

Returns: `str` — Combined prompt with geo support

## Attribute `logger`
