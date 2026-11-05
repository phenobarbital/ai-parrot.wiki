# parrot_tools.sassie

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/sassie/__init__.py)

## Alias `BaseNextStop`

Re-exported from [`parrot_tools.nextstop.base.BaseNextStop`](ref:parrot_tools.nextstop.base).

## Class `ClientInput`

Input schema for client-related tools.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `program` | `Optional[str]` | `'google'` | Program name, defaults to current program if not provided |
| `question` | `str` |  | Question ID to retrieve |
| `client` | `str` | `'1400'` | Unique identifier for the client |

## Class `EvaluationRecord`

Complete evaluation record with visit data and metadata.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `evaluation_id` | `str` |  | Unique evaluation identifier |
| `visit_date` | `date` |  | Date of the visit |
| `account_name` | `str` |  | Name of the account associated with the visit |
| `visit_data` | `Dict[str, VisitData]` |  | Dictionary of question-answer pairs from the visit |
| `qty_stores_visited` | `int` |  | Number of stores visited |
| `qty_retailers_visited` | `int` |  | Number of retailers visited |
| `qty_total_visits` | `int` |  | Total number of visits made |
| `qty_states_visited` | `int` |  | Number of states visited |
| `qty_mystery_shoppers` | `int` |  | Number of mystery shoppers involved |

### Class `EvaluationRecord.Config`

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
| `pricing` | `Decimal` |  |  |
| `customer_satisfaction` | `Optional[str]` | `None` |  |
| `product_evaluation` | `Optional[str]` | `None` |  |
| `product_compliant` | `Optional[str]` | `None` |  |
| `specifications` | `Dict[str, Union[dict, list]]` |  | Specifications of the product, can be a dict or list. |
| `review_average` | `float` |  |  |
| `reviews` | `int` |  |  |

### Method `ProductInfo.parse_specifications`

`parse_specifications(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

## Class `ProductInput`

Input schema for querying Epson product information.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Optional[str]` | `None` | The unique identifier for the Epson product. |
| `product_name` | `Optional[str]` | `None` | The name of the Epson product. |
| `output_format` | `Optional[str]` | `'structured'` | Output format for the employee data |

## Class `RetailerEvaluation`

Schema for retailer evaluation data.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `account_name` | `str` |  |  |
| `created_at` | `date` |  |  |
| `retailer_evaluation` | `Dict[str, Any]` |  |  |

### Method `RetailerEvaluation.parse_retailer_evaluation`

`parse_retailer_evaluation(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

## Class `RetailerInput`

Input schema for querying retailer evaluation data.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `program` | `Optional[str]` | `'google'` | Program name, defaults to current program if not provided |
| `retailer` | `str` |  | The name of the retailer to query. |

## Class `VisitData`

Individual visit data entry containing question and answer information.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `question_id` | `str` |  | Unique identifier for the question |
| `question` | `str` |  | The question made by the survey |
| `answer` | `Optional[str]` | `''` | Answer provided for the question |
| `activity_item_id` | `Optional[int]` | `None` | Identifier for the activity item associated with the question |

## Class `VisitDataResponse`

Simplified model containing only the visit data.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `visit_data` | `List[VisitData]` |  | List of question-answer pairs from the visit |

## Class `VisitsToolkit`

Toolkit for managing employee-related operations in Sassie Survey Project.

This toolkit provides tools to:
- visits_survey: Get visit survey data for an specified Client.
- get_visit_questions: Get visit questions and answers for a specific client.
- get_product_information: Get basic product information.
- get_retailer: Get retailer evaluation data.

### Method `VisitsToolkit.visits_survey`

Fetch visit survey data for a specified client.

`visits_survey(program: str, client: str, question: str, **kwargs) -> List[EvaluationRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `program` | `str` |  |  |
| `client` | `str` |  |  |
| `question` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `List[EvaluationRecord]`

### Method `VisitsToolkit.get_visit_questions`

Get visit information for a specific store, focusing on questions and answers.

`get_visit_questions(program: str, client: str, question: str) -> Dict[str, List[Dict[str, Any]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `program` | `str` |  |  |
| `client` | `str` |  |  |
| `question` | `str` |  |  |

Returns: `Dict[str, List[Dict[str, Any]]]`

### Method `VisitsToolkit.get_product_information`

Retrieve product information for a given Epson product Model.

`get_product_information(model: str, product_name: Optional[str] = None, output_format: str = 'structured', structured_obj: Optional[ProductInfo] = ProductInfo) -> ProductInfo`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  |  |
| `product_name` | `Optional[str]` | `None` |  |
| `output_format` | `str` | `'structured'` |  |
| `structured_obj` | `Optional[ProductInfo]` | `ProductInfo` |  |

Returns: `ProductInfo`

### Method `VisitsToolkit.get_retailer`

Retrieve retailer evaluation data for a given retailer name.

`get_retailer(program: str, retailer: str, output_format: str = 'structured', structured_obj: Optional[RetailerEvaluation] = RetailerEvaluation) -> RetailerEvaluation`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `program` | `str` |  |  |
| `retailer` | `str` |  |  |
| `output_format` | `str` | `'structured'` |  |
| `structured_obj` | `Optional[RetailerEvaluation]` | `RetailerEvaluation` |  |

Returns: `RetailerEvaluation`

## Alias `tool_schema`

Re-exported from [`parrot_tools.decorators.tool_schema`](ref:parrot_tools.decorators).
