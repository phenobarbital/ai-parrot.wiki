# parrot.advisors.generator

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-advisors/src/parrot/advisors/generator.py)

LLM-Powered Question Generator for Product Selection.

Analyzes a product catalog and generates optimal discriminant questions.

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Alias `AbstractStore`

Re-exported from [`parrot.stores.abstract.AbstractStore`](API-Reference-parrot.stores.abstract).

## Alias `AnswerOption`

Re-exported from [`parrot.advisors.questions.AnswerOption`](API-Reference-parrot.advisors.questions).

## Alias `AnswerType`

Re-exported from [`parrot.advisors.questions.AnswerType`](API-Reference-parrot.advisors.questions).

## Alias `CatalogAnalysis`

Re-exported from [`parrot.advisors.questions.CatalogAnalysis`](API-Reference-parrot.advisors.questions).

## Alias `DiscriminantQuestion`

Re-exported from [`parrot.advisors.questions.DiscriminantQuestion`](API-Reference-parrot.advisors.questions).

## Alias `FeatureAnalyzer`

Re-exported from [`parrot.advisors.questions.FeatureAnalyzer`](API-Reference-parrot.advisors.questions).

## Alias `GeneratedQuestion`

Re-exported from [`parrot.advisors.questions.GeneratedQuestion`](API-Reference-parrot.advisors.questions).

## Alias `ProductSpec`

Re-exported from [`parrot.advisors.models.ProductSpec`](API-Reference-parrot.advisors.models).

## Attribute `QUESTION_GENERATION_PROMPT`

## Alias `QuestionCategory`

Re-exported from [`parrot.advisors.questions.QuestionCategory`](API-Reference-parrot.advisors.questions).

## Alias `QuestionGenerationResponse`

Re-exported from [`parrot.advisors.questions.QuestionGenerationResponse`](API-Reference-parrot.advisors.questions).

## Class `QuestionGenerator`

Generates discriminant questions for a product catalog using LLM analysis.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `llm` | `AbstractClient` |  | LLM client for generating questions |
| `cache_store` | `Optional[AbstractStore]` | `None` | Optional store for caching generated questions |
| `target_question_count` | `int` | `8` | Target number of questions to generate |
| `min_discrimination_power` | `float` | `0.2` | Minimum discrimination power to include |

### Method `QuestionGenerator.generate`

Generate discriminant questions for a product catalog.

`generate(products: List[ProductSpec], catalog_id: str, force_regenerate: bool = False, additional_context: str = '') -> QuestionSet`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `products` | `List[ProductSpec]` |  | List of products to analyze |
| `catalog_id` | `str` |  | Identifier for caching |
| `force_regenerate` | `bool` | `False` | If True, regenerate even if cached |
| `additional_context` | `str` | `''` | Extra context to provide to LLM |

Returns: `QuestionSet` — QuestionSet with generated questions

## Alias `QuestionSet`

Re-exported from [`parrot.advisors.questions.QuestionSet`](API-Reference-parrot.advisors.questions).

## Attribute `SPACE_QUESTION_TEMPLATE`

## Alias `ValueMapping`

Re-exported from [`parrot.advisors.questions.ValueMapping`](API-Reference-parrot.advisors.questions).

## Function `generate_discriminant_questions`

Convenience function to generate questions for a catalog.

`generate_discriminant_questions(products: List[ProductSpec], llm: AbstractClient, catalog_id: str = 'default', **kwargs) -> QuestionSet`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `products` | `List[ProductSpec]` |  |  |
| `llm` | `AbstractClient` |  |  |
| `catalog_id` | `str` | `'default'` |  |
| `**kwargs` |  | `{}` |  |

Returns: `QuestionSet`
