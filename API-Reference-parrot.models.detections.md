# parrot.models.detections

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/models/detections.py)

## Class `AdvertisementEndcap`

Configuration for advertisement endcap

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `True` | Whether endcap advertisement is present |
| `promotional_type` | `Literal['backlit_graphic', 'endcap_poster', 'shelf_talker', 'banner', 'digital_display', 'integrated_display', 'promotional_base']` | `'backlit_graphic'` | Type of promotional display |
| `position` | `Literal['header', 'top', 'middle', 'bottom', 'side']` | `'header'` | Position of endcap |
| `full_height_roi` | `bool` | `True` | If True, extend ROI to full image height when shelves exist |
| `product_weight` | `float` | `0.8` | Weight of product compliance in overall score |
| `text_weight` | `float` | `0.2` | Weight of text compliance in overall score |
| `top_margin_percent` | `float` | `0.02` | Top margin percent of image for panel detection |
| `width_margin_percent` | `float` | `0.45` | Width percent of image for panel detection |
| `height_margin_percent` | `float` | `0.33` | Height percent of image for panel detection |
| `side_margin_percent` | `float` | `0.05` | Side margin percent for panel detection |
| `brand_requirements` | `List[str]` |  | Required brand elements |
| `text_requirements` | `List[TextRequirement]` |  | Required text elements |
| `reference_image_path` | `Optional[str]` | `None` | Path to reference image for comparison |
| `allow_additional_text` | `bool` | `True` | Allow additional text beyond requirements |

## Class `AisleConfig`

Configuration for aisle-specific settings

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Aisle name (electronics, furniture, etc.) |
| `category_hints` | `List[str]` |  | Product category hints for this aisle |
| `lighting_conditions` | `Literal['bright', 'normal', 'dim', 'retail_standard']` | `'normal'` | Expected lighting |
| `shelf_spacing` | `Optional[float]` | `None` | Expected spacing between shelves |

## Class `BoundingBox`

Normalized bounding box coordinates

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `x1` | `float` |  | The leftmost x-coordinate (normalized) |
| `y1` | `float` |  | The topmost y-coordinate (normalized) |
| `x2` | `float` |  | The rightmost x-coordinate (normalized) |
| `y2` | `float` |  | The bottommost y-coordinate (normalized) |

### Method `BoundingBox.get_coordinates`

Return bounding box as (x1, y1, x2, y2)

`get_coordinates() -> tuple[float, float, float, float]`

Returns: `tuple[float, float, float, float]`

### Method `BoundingBox.get_pixel_coordinates`

Return bounding box as (x1, y1, x2, y2) absolute integer pixels.

`get_pixel_coordinates(width: int, height: int) -> tuple[int, int, int, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `int` |  |  |
| `height` | `int` |  |  |

Returns: `tuple[int, int, int, int]`

## Class `BrandDetectionConfig`

Configuration for brand detection parameters

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `True` | Enable brand detection |
| `target_brands` | `List[str]` |  | List of brands to detect |
| `confidence_threshold` | `float` | `0.7` | Minimum confidence for brand detection |
| `ocr_enabled` | `bool` | `True` | Use OCR for brand text detection |
| `case_sensitive` | `bool` | `False` | Case-sensitive brand matching |

## Class `CategoryDetectionConfig`

Configuration for product category detection

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `True` | Enable category detection |
| `target_categories` | `List[str]` |  | Categories to detect (printers, boxes, etc.) |
| `size_based_classification` | `bool` | `True` | Use size for category classification |
| `visual_features_weight` | `float` | `0.6` | Weight of visual features in classification |
| `confidence_threshold` | `float` | `0.6` | Minimum confidence for category detection |

## Class `Detection`

Generic detection result

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `Optional[str]` |  | Optional label for the detection |
| `confidence` | `float` |  | Detection confidence |
| `content` | `Optional[str]` |  | The recognized text content within the bounding box, if any. |
| `bbox` | `BoundingBox` |  |  |

## Class `DetectionBox`

Bounding box from object detection

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `x1` | `int` |  | Left x coordinate |
| `y1` | `int` |  | Top y coordinate |
| `x2` | `int` |  | Right x coordinate |
| `y2` | `int` |  | Bottom y coordinate |
| `confidence` | `float` |  | Detection confidence |
| `class_id` | `Optional[int]` | `None` | Detected class ID |
| `class_name` | `Optional[str]` | `None` | Detected class name |
| `area` | `Optional[int]` | `None` | Bounding box area in pixels |
| `label` | `Optional[str]` |  | Optional label for the detection |
| `ocr_text` | `Optional[str]` |  | OCR text within the bounding box, if any |

### Method `DetectionBox.coerce_confidence`

Coerce non-numeric LLM outputs to a safe default confidence.

`coerce_confidence(v: Any) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `Any` |  |  |

Returns: `float`

## Class `Detections`

Collection of detections in an image

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `detections` | `List[Detection]` |  | List of detected bounding boxes |

## Class `IdentificationResponse`

Response from product identification

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `identified_products` | `List[IdentifiedProduct]` |  | List of identified products from the image |

### Method `IdentificationResponse.ensure_unique_detection_ids`

Ensure detection_id is unique; duplicate IDs become new negative IDs.

`ensure_unique_detection_ids(v: List[IdentifiedProduct]) -> List[IdentifiedProduct]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `List[IdentifiedProduct]` |  |  |

Returns: `List[IdentifiedProduct]`

## Class `IdentifiedProduct`

Product identified by LLM using reference images

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `detection_id` | `int` |  | The unique ID of the corresponding detection box. |
| `product_type` | `str` |  | Type of product |
| `product_model` | `Optional[str]` |  | Specific product model |
| `brand` | `Optional[str]` |  | Brand on the item (e.g., Epson) |
| `confidence` | `float` |  | Confidence score |
| `visual_features` | `List[str]` |  | List of key visual identifiers. |
| `reference_match` | `Optional[str]` |  | Which reference image was matched, or 'none'. |
| `shelf_location` | `Optional[str]` |  | The shelf level where the product is located: 'header', 'top', 'middle', 'bottom'. |
| `position_on_shelf` | `Optional[str]` |  | Position on the shelf: 'left', 'center', 'right'. |
| `advertisement_type` | `Optional[str]` |  | Ad type if promotional (backlit_graphic, endcap_poster, shelf_talker, banner, digital_display) |
| `ocr_text` | `Optional[str]` |  | OCR text found on the product |
| `detection_box` | `Optional[DetectionBox]` |  | Detection box information |
| `extra` | `SkipJsonSchema[Dict[str, str]]` |  | Any Extra descriptive tags |
| `out_of_place` | `bool` | `False` | True if product was detected in a cell where it was not expected (grid detection only) |

### Method `IdentifiedProduct.validate_visual_features`

Drop null entries; LLMs sometimes answer ``null`` or ``[null]``.

`validate_visual_features(v: Any) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `Any` |  |  |

Returns: `List[str]`

### Method `IdentifiedProduct.validate_extra`

Drop null values and stringify the rest.

`validate_extra(v: Any) -> Dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `Any` |  |  |

Returns: `Dict[str, str]`

### Method `IdentifiedProduct.validate_confidence`

Ensure confidence is between 0 and 1.

`validate_confidence(v: Any) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `Any` |  |  |

Returns: `float`

### Method `IdentifiedProduct.validate_position_on_shelf`

Ensure position_on_shelf is one of the accepted values.

`validate_position_on_shelf(v: Any) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `Any` |  |  |

Returns: `Optional[str]`

### Method `IdentifiedProduct.set_id_for_llm_found_items`

If detection_id is null, generate a unique negative ID.

`set_id_for_llm_found_items(v: Any) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `Any` |  |  |

Returns: `int`

### Method `IdentifiedProduct.convert_list_to_detection_box`

If detection_box is a list [x1,y1,x2,y2], convert it to a DetectionBox object.

`convert_list_to_detection_box(v: Any, values: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `Any` |  |  |
| `values` | `Any` |  |  |

Returns: `Any`

### Method `IdentifiedProduct.ensure_detection_box_fields`

Ensure detection_box has class_id/class_name/area to avoid overlay crashes.

`ensure_detection_box_fields(v: Optional[DetectionBox], values: Any) -> Optional[DetectionBox]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `Optional[DetectionBox]` |  |  |
| `values` | `Any` |  |  |

Returns: `Optional[DetectionBox]`

### Method `IdentifiedProduct.coerce_extra`

Allow LLMs to return a string for extra; coerce to a dict.

`coerce_extra(v: Any) -> Dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `Any` |  |  |

Returns: `Dict[str, str]`

## Class `PlanogramConfigBuilder`

Builder class for easier construction of planogram configurations

### Method `PlanogramConfigBuilder.set_basic_info`

Set basic planogram information

`set_basic_info(brand: str, category: str, aisle: str) -> PlanogramConfigBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brand` | `str` |  |  |
| `category` | `str` |  |  |
| `aisle` | `str` |  |  |

Returns: `PlanogramConfigBuilder`

### Method `PlanogramConfigBuilder.add_shelf`

Add a shelf configuration

`add_shelf(level: str, products: List[Dict[str, Any]], compliance_threshold: float = 0.8) -> PlanogramConfigBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `level` | `str` |  |  |
| `products` | `List[Dict[str, Any]]` |  |  |
| `compliance_threshold` | `float` | `0.8` |  |

Returns: `PlanogramConfigBuilder`

### Method `PlanogramConfigBuilder.add_product_to_shelf`

Add a product to an existing shelf

`add_product_to_shelf(shelf_level: str, name: str, product_type: str, quantity_range: tuple = (1, 1), mandatory: bool = True) -> PlanogramConfigBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `shelf_level` | `str` |  |  |
| `name` | `str` |  |  |
| `product_type` | `str` |  |  |
| `quantity_range` | `tuple` | `(1, 1)` |  |
| `mandatory` | `bool` | `True` |  |

Returns: `PlanogramConfigBuilder`

### Method `PlanogramConfigBuilder.set_advertisement_endcap`

Configure advertisement endcap

`set_advertisement_endcap(promotional_type: str, position: str = 'header', brand_requirements: List[str] = None, text_requirements: List[Dict[str, Any]] = None) -> PlanogramConfigBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `promotional_type` | `str` |  |  |
| `position` | `str` | `'header'` |  |
| `brand_requirements` | `List[str]` | `None` |  |
| `text_requirements` | `List[Dict[str, Any]]` | `None` |  |

Returns: `PlanogramConfigBuilder`

### Method `PlanogramConfigBuilder.set_brand_detection`

Configure brand detection

`set_brand_detection(target_brands: List[str], confidence_threshold: float = 0.7) -> PlanogramConfigBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target_brands` | `List[str]` |  |  |
| `confidence_threshold` | `float` | `0.7` |  |

Returns: `PlanogramConfigBuilder`

### Method `PlanogramConfigBuilder.build`

Build the final configuration dictionary

`build() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

## Class `PlanogramDescription`

Comprehensive, configurable planogram description

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `brand` | `str` |  | Primary brand for this planogram |
| `category` | `str` |  | Product category |
| `aisle` | `AisleConfig` |  | Aisle configuration |
| `tags` | `List[str]` |  | Tags for special features or promotions |
| `advertisement` | `Dict[str, Any]` |  | Advertisement sizing and positioning |
| `text_tokens` | `List[str]` |  | Additional text tokens for detection |
| `brand_detection` | `BrandDetectionConfig` |  | Brand detection settings |
| `category_detection` | `CategoryDetectionConfig` |  | Category detection settings |
| `shelves` | `List[ShelfConfig]` |  | Configuration for each shelf level |
| `allow_overlap` | `bool` | `False` | Allow overlapping shelves when generating regions |
| `advertisement_endcap` | `Optional[AdvertisementEndcap]` | `None` | Advertisement endcap configuration |
| `global_compliance_threshold` | `float` | `0.8` | Default compliance threshold |
| `weighted_scoring` | `Dict[str, float]` |  | Weights for different compliance aspects |
| `model_normalization_patterns` | `Optional[List[str]]` | `None` | Ordered list of regex patterns for model key extraction. Each pattern's captured groups are joined with '-'. When set, replaces the generic default patterns. |
| `planogram_id` | `Optional[str]` | `None` | Unique identifier for this planogram |
| `created_date` | `Optional[str]` | `None` | Creation date |
| `version` | `str` | `'1.0'` | Planogram version |
| `notes` | `Optional[str]` | `None` | Additional notes or instructions |

## Class `PlanogramDescriptionFactory`

Factory class for creating PlanogramDescription objects from dictionaries

### Method `PlanogramDescriptionFactory.create_planogram_description`

Create a PlanogramDescription object from a dictionary configuration.

Example config_dict structure:
{
    "brand": "Epson",
    "category": "Printers",
    "aisle": {
        "name": "Electronics",
        "category_hints": ["printers", "ink", "paper"],
        "lighting_conditions": "normal"
    },
    "tags": ["goodbye", "hello", "savings", "cartridges"],
    # Advertisement sizing and positioning
    "advertisement": {
        "width_percent": 0.45,      # 45% of image width
        "height_percent": 0.25,     # 25% of image height
        "top_margin_percent": 0.02, # 2% margin above detected brand
        "side_margin_percent": 0.05 # 5% margin on sides
    },
    "brand_detection": {
        "enabled": True,
        "target_brands": ["Epson", "Canon", "HP"],
        "confidence_threshold": 0.8
    },
    "category_detection": {
        "enabled": True,
        "target_categories": ["printer", "product_box", "promotional_graphic"],
        "confidence_threshold": 0.7
    },
    "shelves": [
        {
            "level": "header",
            "products": [
                {
                    "name": "Epson EcoTank Advertisement",
                    "product_type": "promotional_graphic",
                    "mandatory": True
                }
            ],
            "compliance_threshold": 0.9
        },
        {
            "level": "top",
            "products": [
                {
                    "name": "ET-2980",
                    "product_type": "printer",
                    "quantity_range": [1, 2],
                    "position_preference": "left"
                },
                {
                    "name": "ET-3950",
                    "product_type": "printer",
                    "quantity_range": [1, 1],
                    "position_preference": "center"
                }
            ],
            "compliance_threshold": 0.8
        }
    ],
    "advertisement_endcap": {
        "enabled": True,
        "promotional_type": "backlit_graphic",
        "position": "header",
        "brand_requirements": ["Epson"],
        "text_requirements": [
            {
                "required_text": "Goodbye Cartridges",
                "match_type": "contains",
                "mandatory": True
            },
            {
                "required_text": "Hello Savings",
                "match_type": "contains",
                "mandatory": True
            }
        ]
    }
}

`create_planogram_description(config_dict: Dict[str, Any]) -> PlanogramDescription`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config_dict` | `Dict[str, Any]` |  | Dictionary containing all planogram configuration |

Returns: `PlanogramDescription` — PlanogramDescription object ready for compliance checking

## Class `SectionRegion`

Normalized x/y ratio boundaries defining a sub-region within a shelf.

All values must be in the range [0.0, 1.0] and represent fractional
coordinates relative to the shelf bounding box.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `x_start` | `float` |  | Left boundary of the section as a fraction of shelf width. |
| `x_end` | `float` |  | Right boundary of the section as a fraction of shelf width. |
| `y_start` | `float` |  | Top boundary of the section as a fraction of shelf height. |
| `y_end` | `float` |  | Bottom boundary of the section as a fraction of shelf height. |

## Class `ShelfConfig`

Configuration for a single shelf

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `level` | `str` |  | Shelf level: header, top, middle, bottom |
| `products` | `List[ShelfProduct]` |  | Expected products on this shelf |
| `compliance_threshold` | `float` | `0.8` | Compliance threshold for this shelf |
| `allow_extra_products` | `bool` | `False` | Allow products not in the specification |
| `position_strict` | `bool` | `False` | Enforce strict positioning |
| `height_ratio` | `Optional[float]` | `0.3` | Height as ratio of ROI (0.30 = 30%) |
| `y_start_ratio` | `Optional[float]` | `None` | Start Y position as ratio of ROI (for overlapping shelves) |
| `is_background` | `bool` | `False` | If True, promotional graphics prefer this shelf |
| `product_weight` | `Optional[float]` | `None` | Weight of product match in combined score (overrides global) |
| `text_weight` | `Optional[float]` | `None` | Weight of text compliance in combined score (overrides global) |
| `visual_weight` | `Optional[float]` | `None` | Weight of visual features in combined score (overrides global) |
| `sections` | `Optional[List[ShelfSection]]` | `None` | Sub-sections of this shelf for per-section product detection |
| `section_padding` | `Optional[float]` | `None` | Fractional overlap (0.0–1.0) added to each section boundary. Overrides EndcapGeometry default when set. |

## Class `ShelfProduct`

Configuration for products expected on a shelf

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Product name/model |
| `product_type` | `str` |  | Type: printer, product_box, promotional_graphic, etc. |
| `quantity_range` | `tuple[int, int]` | `(1` | Min and max quantity expected |
| `position_preference` | `Optional[Literal['left', 'center', 'right']]` | `None` | Preferred position on shelf |
| `mandatory` | `bool` | `True` | Whether this product is required |
| `visual_features` | `Optional[List[str]]` | `None` | Expected key visual identifiers and features for this product |

## Class `ShelfRegion`

Detected shelf region

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `shelf_id` | `str` |  | Unique shelf identifier |
| `bbox` | `DetectionBox` |  | Shelf bounding box |
| `level` | `str` |  | Shelf level (top, middle, bottom) |
| `objects` | `List[DetectionBox]` |  | Objects on this shelf |
| `is_background` | `bool` | `False` | If True, promotional graphics prefer this shelf |

## Class `ShelfSection`

A named sub-section within a shelf, defining a region and expected products.

Sections allow a single shelf row to be divided into independent detection
zones, each with its own product list.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  | Unique identifier for this section (e.g. ``"left"``, ``"center"``). |
| `region` | `SectionRegion` |  | Normalized bounding region within the parent shelf. |
| `products` | `List[str]` |  | List of product names expected in this section. |

## Class `TextRequirement`

Text requirement for promotional materials

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `required_text` | `str` |  | Text that must be present |
| `match_type` | `Literal['exact', 'contains', 'regex']` | `'contains'` | Type of text matching |
| `case_sensitive` | `bool` | `False` | Case-sensitive matching |
| `confidence_threshold` | `float` | `0.7` | OCR confidence threshold |
| `mandatory` | `bool` | `True` | Whether this text is required |

## Function `build_planogram_json_diagram`

Produce a compact, human-friendly JSON 'diagram' of a PlanogramDescription.
Keys/shape kept simple for rendering and reporting.

`build_planogram_json_diagram(planogram) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `planogram` |  |  |  |

Returns: `Dict[str, Any]`

## Function `planogram_diagram_to_markdown`

Render the JSON diagram as Markdown ready for reports.

`planogram_diagram_to_markdown(diagram: Mapping[str, Any]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `diagram` | `Mapping[str, Any]` |  |  |

Returns: `str`
