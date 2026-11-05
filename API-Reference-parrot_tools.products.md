# parrot_tools.products

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/products/__init__.py)

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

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
| `specifications` | `Dict[str, Union[str, int, float, bool, list, dict]]` |  | Specifications of the product as a dictionary. |
| `review_average` | `float` |  |  |
| `reviews` | `int` |  |  |

### Method `ProductInfo.parse_specifications`

`parse_specifications(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

## Class `ProductInfoTool`

Tool to get detailed information about a specific product model.

## Class `ProductInput`

Input schema for product information requests.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  | The product model identifier (e.g., 'X1234', 'Y5678'). |
| `program_slug` | `str` |  | The program slug associated with the product (e.g., 'alpha', 'beta'). |

## Class `ProductListInput`

Input schema for product list requests.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `program_slug` | `str` |  | The program slug to get products from (e.g., 'google', 'hisense'). |
| `models` | `Optional[List[str]]` | `None` | Optional list of specific models to get. If None, gets all models. |

## Class `ProductListTool`

Tool to get list of products for a given program/tenant.

## Class `ProductResponse`

ProductResponse is a model that defines the structure of the response for Product agents.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `model` | `Optional[str]` |  |
| `program_slug` | `Optional[str]` |  |
| `agent_id` | `Optional[str]` |  |
| `agent_name` | `Optional[str]` |  |
| `status` | `str` |  |
| `data` | `Optional[str]` |  |
| `output` | `Optional[Any]` |  |
| `attributes` | `Dict[str, str]` |  |
| `created_at` | `datetime` |  |
| `transcript` | `Optional[str]` |  |
| `script_path` | `Optional[str]` |  |
| `podcast_path` | `Optional[str]` |  |
| `pdf_path` | `Optional[str]` |  |
| `document_path` | `Optional[str]` |  |
| `files` | `List[str]` |  |

### Class `ProductResponse.Meta`

Meta class for ProductResponse.
