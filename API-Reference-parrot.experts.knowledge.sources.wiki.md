# parrot.experts.knowledge.sources.wiki

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/experts/knowledge/sources/wiki.py)

Mandatory wiki source for an expert: namespace handle, probe and LLM-free seeding (FEAT-778 M5, G9).

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `ExpertBundle`

Re-exported from [`parrot.experts.models.ExpertBundle`](API-Reference-parrot.experts.models).

## Alias `ExpertKnowledgeError`

Re-exported from [`parrot.experts.models.ExpertKnowledgeError`](API-Reference-parrot.experts.models).

## Alias `KnowledgeLayer`

Re-exported from [`parrot.experts.models.KnowledgeLayer`](API-Reference-parrot.experts.models).

## Alias `KnowledgeMode`

Re-exported from [`parrot.experts.models.KnowledgeMode`](API-Reference-parrot.experts.models).

## Alias `KnowledgeSourceKind`

Re-exported from [`parrot.experts.models.KnowledgeSourceKind`](API-Reference-parrot.experts.models).

## Alias `KnowledgeSourceSpec`

Re-exported from [`parrot.experts.models.KnowledgeSourceSpec`](API-Reference-parrot.experts.models).

## Attribute `PROBE_LIMIT`

Type: `Final[int]`

## Alias `TokenCounter`

Re-exported from [`parrot.memory.compaction.tokens.TokenCounter`](API-Reference-parrot.memory.compaction.tokens).

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Class `WikiSource`

Bind an expert to ``expert-<slug>`` using namespace-prefixed page identifiers.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `toolkit` | `'LLMWikiToolkit \| Any'` |  | Wiki toolkit that owns the backing store. |
| `namespace` | `str` |  | Expert-specific wiki namespace. |
| `counter` | `TokenCounter \| None` | `None` | Optional deterministic token counter. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `store` | `BaseWikiStore` | Return the store serving this expert's namespace. |

### Method `WikiSource.store_for`

Resolve a federated namespace or the toolkit's local store.

`store_for(wiki_name: str) -> BaseWikiStore`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wiki_name` | `str` |  | Namespace to resolve. |

Returns: `BaseWikiStore` — The resolved wiki store.

Raises:

- `ExpertKnowledgeError` — When the namespace cannot be resolved.

### Method `WikiSource.probe`

Count namespace-prefixed pages, scanning at most ``PROBE_LIMIT`` rows without an LLM call.

`probe() -> int`

Returns: `int`

### Method `WikiSource.seed`

Seed one page per file without invoking the LLM ingester.

`seed(files: Sequence[Path], *, asserted_by: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `files` | `Sequence[Path]` |  | Markdown knowledge files to seed. |
| `asserted_by` | `str` |  | Identity recorded as the page author. |

Returns: `int` — Number of pages upserted.

Raises:

- `ExpertKnowledgeError` — When the namespace store is not writable.

### Method `WikiSource.layers`

Build one retrieval layer, failing when the namespace is empty.

`layers(spec: KnowledgeSourceSpec, bundle: ExpertBundle, *, workspace: Path | None, counter: TokenCounter) -> list[KnowledgeLayer]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `KnowledgeSourceSpec` |  | Wiki source declaration from the expert manifest. |
| `bundle` | `ExpertBundle` |  | Expert bundle being resolved. |
| `workspace` | `Path \| None` |  | Optional workspace root; unused for wiki retrieval. |
| `counter` | `TokenCounter` |  | Resolver token counter; unused for retrieval handles. |

Returns: `list[KnowledgeLayer]` — A single revisioned retrieval layer.

Raises:

- `ExpertKnowledgeError` — When the namespace contains no pages.

## Alias `get_default_counter`

Re-exported from [`parrot.memory.compaction.tokens.get_default_counter`](API-Reference-parrot.memory.compaction.tokens).

## Alias `sha256_revision`

Re-exported from [`parrot.experts.knowledge.budget.sha256_revision`](API-Reference-parrot.experts.knowledge.budget).
