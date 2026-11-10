# parrot.knowledge.wiki.inbox.links

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/inbox/links.py)

Retrieve, select and reverify document relations.

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `Claim`

Re-exported from [`parrot.knowledge.wiki.review.Claim`](API-Reference-parrot.knowledge.wiki.review).

## Alias `LLMCaller`

Re-exported from [`parrot.knowledge.graphindex.protocols.LLMCaller`](API-Reference-parrot.knowledge.graphindex.protocols).

## Alias `LinkCandidate`

Re-exported from [`parrot.knowledge.wiki.inbox.models.LinkCandidate`](API-Reference-parrot.knowledge.wiki.inbox.models).

## Class `LinkProposer`

Select only existing pages from a bounded candidate set.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  |  |
| `search` | `WikiCombinedSearch` |  |  |
| `adapter` | `LLMCaller \| None` |  |  |
| `max_candidates` | `int` | `20` |  |
| `top_k` | `int` | `15` |  |

### Method `LinkProposer.candidates`

Retrieve and dedupe candidates, excluding own pages before the cap.

`candidates(text: str, classification: ResolvedClassification, claims: list[Claim], exclude_ids: set[str]) -> list[LinkCandidate]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `classification` | `ResolvedClassification` |  |  |
| `claims` | `list[Claim]` |  |  |
| `exclude_ids` | `set[str]` |  |  |

Returns: `list[LinkCandidate]`

### Method `LinkProposer.select`

Validate selected relations and re-read targets, degrading on model failure.

`select(text: str, classification: ResolvedClassification, candidates: list[LinkCandidate]) -> list[VerifiedLink]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `classification` | `ResolvedClassification` |  |  |
| `candidates` | `list[LinkCandidate]` |  |  |

Returns: `list[VerifiedLink]`

### Method `LinkProposer.deterministic_links`

Return references for verbatim candidates, with reason verbatim mention.

`deterministic_links(candidates: list[LinkCandidate]) -> list[VerifiedLink]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidates` | `list[LinkCandidate]` |  |  |

Returns: `list[VerifiedLink]`

## Alias `LinkSelection`

Re-exported from [`parrot.knowledge.wiki.inbox.models.LinkSelection`](API-Reference-parrot.knowledge.wiki.inbox.models).

## Alias `RELATIONS`

Re-exported from [`parrot.knowledge.wiki.inbox.models.RELATIONS`](API-Reference-parrot.knowledge.wiki.inbox.models).

## Alias `ResolvedClassification`

Re-exported from [`parrot.knowledge.wiki.inbox.models.ResolvedClassification`](API-Reference-parrot.knowledge.wiki.inbox.models).

## Alias `VerifiedLink`

Re-exported from [`parrot.knowledge.wiki.inbox.models.VerifiedLink`](API-Reference-parrot.knowledge.wiki.inbox.models).

## Alias `WikiCombinedSearch`

Re-exported from [`parrot.knowledge.wiki.search.WikiCombinedSearch`](API-Reference-parrot.knowledge.wiki.search).
