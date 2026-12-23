# parrot.bots.kb

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/kb.py)

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Alias `AbstractKnowledgeBase`

Re-exported from [`parrot.stores.kb.abstract.AbstractKnowledgeBase`](API-Reference-parrot.stores.kb.abstract).

## Class `KBOutput`

Structured output model for KB selection.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `selected_kbs` | `List[KBSelected]` |  | List of selected KBs with name, reason, and confidence |
| `reasoning` | `str` |  | Overall reasoning for selections |

## Class `KBSelected`

Model for a selected KB.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Name of the selected KB |
| `reason` | `str` |  | Reason for selection |
| `confidence` | `float` |  | Confidence score for selection |

## Class `KBSelector`

Add KB selection capabilities to a bot.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `llm_client` | `AbstractClient` |  |  |
| `min_confidence` | `float` | `0.6` |  |
| `kbs` | `List[AbstractKnowledgeBase]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `llm` | `AbstractClient` |  |
| `knowledge_bases` | `List[AbstractKnowledgeBase]` |  |

### Method `KBSelector.select_kbs`

Select relevant KBs using LLM reasoning.

`select_kbs(question: str, available_kbs: List[Dict[str, str]]) -> KBOutput`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | User's question |
| `available_kbs` | `List[Dict[str, str]]` |  | List of dicts with 'name' and 'description' |

Returns: `KBOutput` — List of tuples (kb_name, confidence)
