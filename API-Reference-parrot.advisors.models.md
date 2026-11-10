# parrot.advisors.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-advisors/src/parrot/advisors/models.py)

## Class `FeatureType`

Types of product features for filtering logic.

## Class `ProductDimensions`

Physical dimensions (for space-based filtering).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `float` |  |  |
| `depth` | `float` |  |  |
| `height` | `float` |  |  |
| `unit` | `Literal['ft', 'm', 'in', 'cm']` | `'ft'` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `footprint` | `float` | Calculate floor space needed. |

### Method `ProductDimensions.fits_in`

Check if product fits in available space.

`fits_in(available_width: float, available_depth: float) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `available_width` | `float` |  |  |
| `available_depth` | `float` |  |  |

Returns: `bool`

## Class `ProductFeature`

A single product feature/specification.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `value` | `Any` |  |  |
| `feature_type` | `FeatureType` | `FeatureType.TEXT` |  |
| `unit` | `Optional[str]` | `None` |  |
| `display_name` | `Optional[str]` | `None` |  |
| `is_filterable` | `bool` | `True` |  |
| `filter_priority` | `int` | `0` |  |
| `valid_values` | `Optional[List[str]]` | `None` |  |

## Class `ProductSpec`

Complete product specification.

This is the canonical model for any product in the catalog.
The markdown_content is vectorized; features are used for filtering.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `product_id` | `str` |  |  |
| `name` | `str` |  |  |
| `category` | `str` |  |  |
| `subcategory` | `Optional[str]` | `None` |  |
| `dimensions` | `Optional[ProductDimensions]` | `None` |  |
| `features` | `List[ProductFeature]` |  |  |
| `use_cases` | `List[str]` |  |  |
| `price` | `Optional[float]` | `None` |  |
| `price_range` | `Optional[str]` | `None` |  |
| `description` | `Optional[str]` | `None` |  |
| `url` | `Optional[str]` | `None` |  |
| `image_url` | `Optional[str]` | `None` |  |
| `brochure_url` | `Optional[str]` | `None` |  |
| `markdown_content` | `str` | `''` |  |
| `unique_selling_points` | `List[str]` |  |  |
| `faqs` | `List[Dict[str, Any]]` |  |  |
| `product_variants` | `List[Dict[str, Any]]` |  |  |
| `product_json` | `Dict[str, Any]` |  |  |
| `product_data` | `Dict[str, Any]` |  |  |
| `specs` | `Dict[str, Any]` |  |  |
| `catalog_id` | `str` | `'default'` |  |
| `created_at` | `datetime` |  |  |

### Method `ProductSpec.get_feature`

Get a feature by name.

`get_feature(name: str) -> Optional[ProductFeature]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `Optional[ProductFeature]`

### Method `ProductSpec.matches_criteria`

Check if product matches all criteria.

`matches_criteria(criteria: Dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `criteria` | `Dict[str, Any]` |  |  |

Returns: `bool`
