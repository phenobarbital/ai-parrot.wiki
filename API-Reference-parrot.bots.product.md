# parrot.bots.product

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/bots/product.py)

## Alias `AbstractTool`

Re-exported from [`parrot.tools.AbstractTool`](ref:parrot.tools).

## Alias `AgentResponse`

Re-exported from [`parrot.models.responses.AgentResponse`](ref:parrot.models.responses).

## Alias `BasicAgent`

Re-exported from [`parrot.bots.agent.BasicAgent`](ref:parrot.bots.agent).

## Attribute `PRODUCT_PROMPT`

## Alias `ProductInfoTool`

Re-exported from [`parrot.tools.products.ProductInfoTool`](ref:parrot.tools.products).

## Alias `ProductListTool`

Re-exported from [`parrot.tools.products.ProductListTool`](ref:parrot.tools.products).

## Class `ProductReport`

ProductReport is an agent designed to generate detailed product reports using LLMs and various tools.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'ProductReport'` |  |
| `agent_id` | `str` | `'product_report'` |  |
| `use_llm` | `str` | `'openai'` |  |
| `llm` | `str` | `None` |  |
| `tools` | `List[AbstractTool]` | `None` |  |
| `system_prompt` | `str` | `None` |  |
| `human_prompt` | `str` | `None` |  |
| `prompt_template` | `str` | `None` |  |
| `static_dir` | `Optional[Any]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `max_tokens` | `int` |  |
| `temperature` | `float` |  |
| `speech_context` | `str` |  |
| `speech_system_prompt` | `str` |  |
| `speech_length` | `int` |  |
| `num_speakers` | `int` |  |
| `speakers` | `Dict[str, str]` |  |

### Method `ProductReport.create_product_report`

Create product reports for products in a given program/tenant.

`create_product_report(program_slug: str, models: Optional[List[str]] = None) -> List[ProductResponse]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `program_slug` | `str` |  | The program/tenant identifier (e.g., 'hisense') |
| `models` | `Optional[List[str]]` | `None` | Optional list of specific models to process. If None, processes all models. |

Returns: `List[ProductResponse]` — List of ProductResponse objects with generated reports

## Alias `ProductResponse`

Re-exported from [`parrot.tools.products.ProductResponse`](ref:parrot.tools.products).

## Alias `STATIC_DIR`

Re-exported from [`parrot.conf.STATIC_DIR`](ref:parrot.conf).

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](ref:parrot._imports).
