# parrot.knowledge.pageindex.ingest

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/pageindex/ingest.py)

Two-Step Chain-of-Thought ingestion: raw content -> clean markdown.

Step 1 (lightweight model): an open-ended Chain-of-Thought analysis of
the content, returned as prose.
Step 2 (heavy model): structured markdown generation grounded on the
Step-1 analysis and the original content.

The resulting :class:`IngestedMarkdown` can then be fed to
:func:`parrot.knowledge.pageindex.md_builder.md_to_tree` to produce a subtree
ready for :func:`parrot.knowledge.pageindex.tree_ops.splice_subtree`.

## Alias `INGEST_STEP1_SYSTEM`

Re-exported from [`parrot.knowledge.pageindex.prompts.INGEST_STEP1_SYSTEM`](API-Reference-parrot.knowledge.pageindex.prompts).

## Alias `INGEST_STEP1_USER`

Re-exported from [`parrot.knowledge.pageindex.prompts.INGEST_STEP1_USER`](API-Reference-parrot.knowledge.pageindex.prompts).

## Alias `INGEST_STEP2_SYSTEM`

Re-exported from [`parrot.knowledge.pageindex.prompts.INGEST_STEP2_SYSTEM`](API-Reference-parrot.knowledge.pageindex.prompts).

## Alias `INGEST_STEP2_USER`

Re-exported from [`parrot.knowledge.pageindex.prompts.INGEST_STEP2_USER`](API-Reference-parrot.knowledge.pageindex.prompts).

## Class `IngestedMarkdown`

Structured output of the Step-2 markdown generator.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  | H1 title of the generated document |
| `summary` | `str` |  | One or two sentence summary |
| `markdown` | `str` |  | Well-formed markdown body |

## Alias `PageIndexLLMAdapter`

Re-exported from [`parrot.knowledge.pageindex.llm_adapter.PageIndexLLMAdapter`](API-Reference-parrot.knowledge.pageindex.llm_adapter).

## Class `TwoStepIngester`

Drive the two-step ingest pipeline against an LLM adapter.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `adapter` | `PageIndexLLMAdapter` |  | The "heavy" adapter used for Step 2 (markdown generation). |
| `lightweight_adapter` | `Optional[PageIndexLLMAdapter]` | `None` | Optional dedicated adapter for Step 1. When provided, Step 1 runs against this adapter (typically wrapping the same client but pinned to a smaller model). When omitted, ``adapter`` is used for both steps. |

### Method `TwoStepIngester.ingest`

Run both steps and return the structured markdown.

`ingest(content: str, hint: Optional[str] = None) -> IngestedMarkdown`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  |  |
| `hint` | `Optional[str]` | `None` |  |

Returns: `IngestedMarkdown`

## Attribute `logger`
