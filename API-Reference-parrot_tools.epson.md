# parrot_tools.epson

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/epson/__init__.py)

## Class `EpsonProductToolkit`

Toolkit for managing Epson-related operations.

This toolkit provides tools to:
- get_product_information: Get basic product information.

### Method `EpsonProductToolkit.get_product_information`

Retrieve product information for a given Epson product Model.

`get_product_information(model: str, product_name: Optional[str] = None, output_format: str = 'structured', structured_obj: Optional[ProductInfo] = ProductInfo) -> ProductInfo`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  |  |
| `product_name` | `Optional[str]` | `None` |  |
| `output_format` | `str` | `'structured'` |  |
| `structured_obj` | `Optional[ProductInfo]` | `ProductInfo` |  |

Returns: `ProductInfo`

## Class `ProductInfo`

Schema for the product information returned by the query.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `model` | `str` |  |  |
| `description` | `str` |  |  |
| `picture_url` | `str` |  |  |
| `brand` | `str` |  |  |
| `pricing` | `str` |  |  |
| `customer_satisfaction` | `Optional[str]` | `None` |  |
| `product_evaluation` | `Optional[str]` | `None` |  |
| `product_compliant` | `Optional[str]` | `None` |  |
| `specifications` | `Dict[str, Union[dict, list]]` |  | Specifications of the product, can be a dict or list. |
| `review_average` | `float` |  |  |
| `reviews` | `int` |  |  |

## Class `ProductInput`

Input schema for querying Epson product information.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Optional[str]` | `None` | The unique identifier for the Epson product. |
| `product_name` | `Optional[str]` | `None` | The name of the Epson product. |
| `output_format` | `Optional[str]` | `'structured'` | Output format for the employee data |

## Alias `QueryToolkit`

Re-exported from [`parrot_tools.querytoolkit.QueryToolkit`](ref:parrot_tools.querytoolkit).

## Alias `tool_schema`

Re-exported from [`parrot_tools.decorators.tool_schema`](ref:parrot_tools.decorators).
