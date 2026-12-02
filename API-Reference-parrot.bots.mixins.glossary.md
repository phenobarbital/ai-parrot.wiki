# parrot.bots.mixins.glossary

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/bots/mixins/glossary.py)

GlossaryMixin — inject definitions of internal terms found in the question (FEAT-917).

## Alias `CacheableSegment`

Re-exported from [`parrot.bots.prompts.segments.CacheableSegment`](API-Reference-parrot.bots.prompts.segments).

## Alias `DB_NAME`

Re-exported from [`parrot.knowledge.wiki.glossary.locations.DB_NAME`](API-Reference-parrot.knowledge.wiki.glossary.locations).

## Alias `GlossaryBudget`

Re-exported from [`parrot.knowledge.wiki.glossary.models.GlossaryBudget`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Class `GlossaryMixin`

Inject glossary definitions for terms found in the user's question.

Use it before the agent class: ``class MyAgent(GlossaryMixin, Agent)``. Terms are looked up in
the deployment glossary planes (agent-tenant > agent > shared-tenant > shared) and the matched
definitions are appended to the system prompt of that call only.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `glossary_enabled` | `bool` | Turn injection on or off. |
| `glossary_fuzzy` | `bool` | Allow typo-tolerant matching. |
| `glossary_tenant_based` | `bool` | Also read the planes of the request tenant. |
| `glossary_budget` | `GlossaryBudget` | Limits for the rendered block. |
| `glossary_record_gaps` | `bool` | Record unknown tokens for curation. Off by default: the filter that keeps secrets out of the queue is best-effort. |

### Method `GlossaryMixin.ask`

Run the base ``ask`` with the glossary block bound.

`ask(question: str, *args: Any, **kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | The user's question. |
| `*args` | `Any` | `()` | Positional arguments of the base method. |
| `**kwargs` | `Any` | `{}` | Keyword arguments of the base method. |

Returns: `Any` — The base method's response.

### Method `GlossaryMixin.ask_stream`

Stream the base ``ask_stream`` with the glossary block bound.

`ask_stream(question: str, *args: Any, **kwargs: Any) -> AsyncIterator[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | The user's question. |
| `*args` | `Any` | `()` | Positional arguments of the base method. |
| `**kwargs` | `Any` | `{}` | Keyword arguments of the base method. |

Returns: `AsyncIterator[Any]`

### Method `GlossaryMixin.invoke`

Run the base ``invoke`` with the glossary block bound.

`invoke(question: str, *args: Any, **kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | The user's question. |
| `*args` | `Any` | `()` | Positional arguments of the base method. |
| `**kwargs` | `Any` | `{}` | Keyword arguments of the base method. |

Returns: `Any` — The base method's response.

### Method `GlossaryMixin.create_system_prompt`

Append the bound glossary block to the rendered system prompt.

The block is appended after template rendering, so definitions stay literal text.

`create_system_prompt(*args: Any, **kwargs: Any) -> Union[str, List]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` | Positional arguments of the base method. |
| `**kwargs` | `Any` | `{}` | Keyword arguments of the base method. |

Returns: `Union[str, List]` — The base prompt, with a trailing non-cacheable segment (list prompts) or the block appended (string prompts).

## Alias `GlossaryService`

Re-exported from [`parrot.knowledge.wiki.glossary.service.GlossaryService`](API-Reference-parrot.knowledge.wiki.glossary.service).

## Alias `GlossaryToolkit`

Re-exported from [`parrot.knowledge.wiki.glossary.toolkit.GlossaryToolkit`](API-Reference-parrot.knowledge.wiki.glossary.toolkit).

## Alias `GlossaryView`

Re-exported from [`parrot.knowledge.wiki.glossary.view.GlossaryView`](API-Reference-parrot.knowledge.wiki.glossary.view).

## Alias `current_request_tenant`

Re-exported from [`parrot.utils.tenancy.current_request_tenant`](API-Reference-parrot.utils.tenancy).

## Alias `jargon_candidates`

Re-exported from [`parrot.knowledge.wiki.glossary.gaps.jargon_candidates`](API-Reference-parrot.knowledge.wiki.glossary.gaps).

## Alias `layer_dirs`

Re-exported from [`parrot.knowledge.wiki.glossary.locations.layer_dirs`](API-Reference-parrot.knowledge.wiki.glossary.locations).

## Alias `resolve_request_tenant`

Re-exported from [`parrot.utils.tenancy.resolve_request_tenant`](API-Reference-parrot.utils.tenancy).
