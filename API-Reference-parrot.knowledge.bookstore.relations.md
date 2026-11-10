# parrot.knowledge.bookstore.relations

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/bookstore/relations.py)

Deterministic (LLM-free) relation computation for the book graph.

Stage 1 of the FEAT-533 conceptual-relations pipeline (spec §2 Overview
step 3, goals G2/G7): six relation kinds computed purely from fields
already on :class:`~parrot.knowledge.bookstore.models.BookCard` — no
LLM, no I/O. Every function here is pure and testable in isolation;
:class:`~parrot.knowledge.bookstore.library.Bookstore` owns persistence
and cross-scope routing (see ``Bookstore._write_deterministic``).

## Alias `BookCard`

Re-exported from [`parrot.knowledge.bookstore.models.BookCard`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `BookCommunity`

Re-exported from [`parrot.knowledge.bookstore.models.BookCommunity`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `BookRelation`

Re-exported from [`parrot.knowledge.bookstore.models.BookRelation`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `CommunitiesResult`

Re-exported from [`parrot.knowledge.graphindex.communities.CommunitiesResult`](API-Reference-parrot.knowledge.graphindex.communities).

## Alias `Community`

Re-exported from [`parrot.knowledge.graphindex.communities.Community`](API-Reference-parrot.knowledge.graphindex.communities).

## Alias `CommunityLabelDraft`

Re-exported from [`parrot.knowledge.bookstore.models.CommunityLabelDraft`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `EdgeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.EdgeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `GraphAssembler`

Re-exported from [`parrot.knowledge.graphindex.assemble.GraphAssembler`](API-Reference-parrot.knowledge.graphindex.assemble).

## Alias `InterCommunityGraph`

Re-exported from [`parrot.knowledge.graphindex.inter_community.InterCommunityGraph`](API-Reference-parrot.knowledge.graphindex.inter_community).

## Alias `NodeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.NodeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `Provenance`

Re-exported from [`parrot.knowledge.graphindex.schema.Provenance`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `REL_WEIGHTS`

Re-exported from [`parrot.knowledge.bookstore.models.REL_WEIGHTS`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `RelationDraft`

Re-exported from [`parrot.knowledge.bookstore.models.RelationDraft`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Function `build_book_graph`

Adapt the book catalog + graph into graphindex's node/edge schema.

One :class:`UniversalNode` per card (``node_id=book_id``,
``kind=DOCUMENT``); one :class:`UniversalEdge` per relation except
``same_community`` (which is *derived from* clustering, not an
input to it). LLM edges get ``provenance=INFERRED`` + their
confidence; every other origin gets ``EXTRACTED`` with no
confidence (``UniversalEdge``'s validator requires exactly that).
Every edge carries ``domain_tags["weight"]`` so FEAT-533 Module 0's
payload-weight contract shapes the partition.

`build_book_graph(cards: list[BookCard], relations: list[BookRelation]) -> tuple[GraphAssembler, list[UniversalNode]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cards` | `list[BookCard]` |  | The book universe to build nodes for (typically the full merged, visible card list). |
| `relations` | `list[BookRelation]` |  | Edges to adapt (typically ``merged_relations(...)`` minus ``same_community``). |

Returns: `tuple[GraphAssembler, list[UniversalNode]]` — The populated :class:`GraphAssembler` plus its node list (the node list is what :func:`~parrot.knowledge.graphindex.communities.detect_communities` needs alongside the assembler's ``.graph``).

## Function `candidate_pairs`

Pre-filter Stage 2 candidates for one source book.

Union of Stage 1 (deterministic) neighbours and FTS search hits,
minus ``card`` itself and anything already in ``judged`` — stable
order (deterministic neighbours first, by edge weight descending,
then FTS hits in their given order), capped at ``cap``.

`candidate_pairs(card: BookCard, cards: list[BookCard], det_relations: list[BookRelation], fts_hits: list[BookCard], judged: set[str], cap: int = 8) -> list[BookCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `BookCard` |  | The source book Stage 2 will judge candidates for. |
| `cards` | `list[BookCard]` |  | The full visible card universe (to resolve neighbour ids from ``det_relations`` back into ``BookCard``s). |
| `det_relations` | `list[BookRelation]` |  | Stage 1 edges (typically the full ``deterministic_relations()`` output) — only those touching ``card`` contribute neighbours. |
| `fts_hits` | `list[BookCard]` |  | ``Bookstore.catalog_search(...)`` results for ``card``'s summary/topics. |
| `judged` | `set[str]` |  | Book ids already judged as a candidate for ``card`` (``CatalogStore.judged_pairs(card.book_id)``); skipped unless the caller passes an empty set (``--force``). |
| `cap` | `int` | `8` | Maximum candidates returned. |

Returns: `list[BookCard]` — Up to ``cap`` candidate cards, never including ``card`` itself.

## Function `communities_from_result`

Turn a partition + inter-community graph into persistable rows.

`communities_from_result(result: CommunitiesResult, inter: InterCommunityGraph, labels: dict[str, tuple[str, str, str]], cards_by_id: dict[str, BookCard], *, now: str) -> list[BookCommunity]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `CommunitiesResult` |  | The detected partition. |
| `inter` | `InterCommunityGraph` |  | The inter-community meta-graph (for ``inter_relations``). |
| `labels` | `dict[str, tuple[str, str, str]]` |  | ``community_id -> (label, description, label_origin)``, typically built from :func:`label_community`/ :func:`fallback_label` results. |
| `cards_by_id` | `dict[str, BookCard]` |  | Unused directly here (kept for a stable, symmetric signature with the other Stage 3 functions and to let future callers derive labels lazily); present per the Codebase Contract. |
| `now` | `str` |  | ISO-8601 timestamp stamped on every produced row. |

Returns: `list[BookCommunity]` — class:`BookCommunity` per community in ``result``.

## Alias `compute_inter_community_graph`

Re-exported from [`parrot.knowledge.graphindex.inter_community.compute_inter_community_graph`](API-Reference-parrot.knowledge.graphindex.inter_community).

## Alias `derive_community_label`

Re-exported from [`parrot.knowledge.graphindex.communities.derive_community_label`](API-Reference-parrot.knowledge.graphindex.communities).

## Function `detect_book_communities`

Build the book graph and detect communities over it.

`detect_book_communities(cards: list[BookCard], relations: list[BookRelation], *, resolution: float = 1.0, seed: int = 42, algorithm: str = 'leiden') -> tuple[CommunitiesResult, InterCommunityGraph, GraphAssembler]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cards` | `list[BookCard]` |  | See :func:`build_book_graph`. |
| `relations` | `list[BookRelation]` |  | See :func:`build_book_graph`. |
| `resolution` | `float` | `1.0` | Forwarded to :func:`~parrot.knowledge.graphindex.communities.detect_communities`. |
| `seed` | `int` | `42` | Forwarded, for deterministic partitions across runs. |
| `algorithm` | `str` | `'leiden'` | ``"leiden"`` (default, Louvain fallback when ``leidenalg``/``python-igraph`` aren't importable) or ``"louvain"``. |

Returns: `tuple[CommunitiesResult, InterCommunityGraph, GraphAssembler]` — ``(result, inter_community_graph, assembler)`` — the assembler is returned too since callers (labelling) need the raw graph alongside the partition.

## Alias `detect_communities`

Re-exported from [`parrot.knowledge.graphindex.communities.detect_communities`](API-Reference-parrot.knowledge.graphindex.communities).

## Function `deterministic_relations`

Compute every Stage 1 edge over ``cards`` (O(n^2), no I/O).

Six relation kinds, each independent (a pair may gain several):

- ``same_author``: any trustworthy author slug in common
  (:func:`_author_key`).
- ``shares_topic``: Jaccard over slugified topics >=
  ``topic_jaccard_min``; edge weight *is* the Jaccard score
  (overrides :data:`~parrot.knowledge.bookstore.models.REL_WEIGHTS`).
- ``same_tradition``: any slugified tradition in common.
- ``same_genre``: equal, non-default (``!= "other"``) genre — the
  default is a "not yet classified" catch-all, matching on it would
  flood an LLM-less library with meaningless edges.
- ``same_era``: see :func:`_same_era`.
- ``same_language``: both set and equal.

`deterministic_relations(cards: list[BookCard], *, now: str, topic_jaccard_min: float = 0.2, era_window_years: int = 50) -> list[BookRelation]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cards` | `list[BookCard]` |  | The book universe to compute pairs over (typically ``Bookstore.list_books()``, already scope-merged). |
| `now` | `str` |  | ISO-8601 timestamp stamped on every produced edge. |
| `topic_jaccard_min` | `float` | `0.2` | Minimum Jaccard to emit a ``shares_topic`` edge. |
| `era_window_years` | `int` | `50` | Year window for ``same_era`` (see :func:`_same_era`). |

Returns: `list[BookRelation]` — Deterministic edges, canonically ordered (``src < dst``). Callers wanting an idempotent re-run should replace the prior deterministic edges for every touched book first — see ``Bookstore._write_deterministic``.

## Function `fallback_label`

Deterministic label when no LLM is available or labelling failed.

`fallback_label(community: Community, cards_by_id: dict[str, BookCard]) -> tuple[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `community` | `Community` |  | The community to label. |
| `cards_by_id` | `dict[str, BookCard]` |  | Every visible card, keyed by ``book_id``. |

Returns: `tuple[str, str]` — ``(label, label_origin)`` — ``derive_community_label(top_titles)`` when it finds something salient (``"derived"``); otherwise (no salient keyword, or a singleton community) the centroid member's title (``"title"``).

## Function `judge_relations`

One structured LLM call judging every candidate for ``card``.

Exactly one ``ask_structured`` call per source book — never one
call per candidate pair (bounded LLM cost, goal G3).

`judge_relations(adapter: Any, card: BookCard, candidates: list[BookCard], *, model_name: str = '') -> RelationDraft`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `adapter` | `Any` |  | Any object exposing ``async ask_structured(prompt, schema) -> RelationDraft \| dict`` (e.g. :class:`~parrot.knowledge.pageindex.llm_adapter.PageIndexLLMAdapter`). |
| `card` | `BookCard` |  | The source book. |
| `candidates` | `list[BookCard]` |  | Pre-filtered candidates (:func:`candidate_pairs`). |
| `model_name` | `str` | `''` | Model identifier, logged only (the caller records it against ``relation_judgements`` separately). |

Returns: `RelationDraft` — class:`RelationDraft` containing only judgements whose ``dst_book_id`` matches a candidate — any hallucinated id the model returns is silently dropped.

## Function `label_community`

One structured LLM call producing a label for one community.

`label_community(adapter: Any, community: Community, cards_by_id: dict[str, BookCard]) -> CommunityLabelDraft`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `adapter` | `Any` |  | Any object exposing ``async ask_structured(prompt, schema) -> CommunityLabelDraft \| dict``. |
| `community` | `Community` |  | The community to label. |
| `cards_by_id` | `dict[str, BookCard]` |  | Every visible card, keyed by ``book_id``. |

Returns: `CommunityLabelDraft` — The LLM-filled :class:`CommunityLabelDraft`.

## Function `llm_relations_from_draft`

Turn a judged :class:`RelationDraft` into persistable edges.

Every judgement is expected to already be logged via
``CatalogStore.record_judgements`` by the caller, regardless of
outcome — this function only decides which judgements *also*
become a ``book_relations`` row: ``rel != "none"`` and
``confidence >= floor``.

`llm_relations_from_draft(card: BookCard, draft: RelationDraft, *, now: str, floor: float = 0.5) -> list[BookRelation]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `BookCard` |  | The source book the judgements were requested for. |
| `draft` | `RelationDraft` |  | Judgements to convert (already filtered to known candidate ids by :func:`judge_relations`). |
| `now` | `str` |  | ISO-8601 timestamp stamped on every produced edge. |
| `floor` | `float` | `0.5` | Minimum confidence to produce an edge. |

Returns: `list[BookRelation]` — ``origin="llm"`` edges directed from ``card`` to each judged candidate (symmetric relations are canonicalised on write by ``CatalogStore.upsert_relations``, not here).

## Attribute `logger`

## Alias `slugify`

Re-exported from [`parrot.knowledge.bookstore.carding.slugify`](API-Reference-parrot.knowledge.bookstore.carding).
