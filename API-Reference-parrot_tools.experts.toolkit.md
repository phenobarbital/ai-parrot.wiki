# parrot_tools.experts.toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/experts/toolkit.py)

Expert-facing tools: retrieval fan-out and ADR proposal (FEAT-778 M9).

## Class `ExpertKnowledgeToolkit`

Search an expert's knowledge handles and propose ADRs for human review.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `KnowledgeContext` |  |  |
| `manifest` | `ExpertManifest` |  |  |
| `wiki` | `Any` | `None` |  |
| `bookstore` | `Any` | `None` |  |
| `decisions` | `Any` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `ExpertKnowledgeToolkit.knowledge_search`

Search this expert's knowledge: its wiki namespace and the bookstore.

Returns hits tagged with the source and revision of the knowledge layer they came from;
a backend that fails is reported under `errors` instead of aborting the search.

`knowledge_search(question: str, top_k: int = 8) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | Natural-language question to search for. |
| `top_k` | `int` | `8` | Maximum number of hits to return. |

Returns: `dict[str, Any]`

### Method `ExpertKnowledgeToolkit.propose_adr`

Propose an architecture decision record for `target`.

The record is born inferred and unreviewed; only a human review accepts it.

`propose_adr(target: str, rationale: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  | What the decision is about. |
| `rationale` | `str` |  | Why the decision is proposed. |

Returns: `dict[str, Any]`
