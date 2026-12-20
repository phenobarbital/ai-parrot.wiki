# parrot.knowledge.retrieval.wiki_cache

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/retrieval/wiki_cache.py)

`WikiSection`/`WikiPage` — the L1 synthesis cache (spec §6).

Splitting is a **retrieval-time selection over addressable sections**, not
a generation-time page-splitting heuristic (OQ-5): a `WikiPage` is a
structured document, sections are the addressable unit. Because each
section declares its own sources, editing one method invalidates only the
`CONTRACTS` section of its class page — `RATIONALE`/`GOTCHAS` stay
`FRESH`. Mixed freshness within one page is acceptable and must be
surfaced, never prevented (RQ-2) — requiring all-fresh-or-none would
re-impose the whole-page invalidation this design removes.

Note: `WikiPage`/`WikiSection` are NOT `parrot.knowledge.wiki`'s
`WikiPageCategory`/`SourceManifestEntry` (FEAT-260) — a different,
orthogonal taxonomy and a different store. The two coexist (spec §14.3);
this module does not import from `parrot.knowledge.wiki`.

## Alias `DigestScope`

Re-exported from [`parrot.knowledge.retrieval.digest.DigestScope`](API-Reference-parrot.knowledge.retrieval.digest).

## Class `GeneratorInfo`

Attribution for what produced a `WikiSection`'s body.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  | Model identifier (e.g. ``"anthropic:claude-3-5-sonnet"``). Generation itself is out of scope here (T10/T11) — this is the seam those tasks fill in. |
| `generated_by` | `str` | `'llm'` | Free-form producer tag, default ``"llm"``. |

## Alias `NodeRef`

Re-exported from [`parrot.knowledge.retrieval.models.NodeRef`](API-Reference-parrot.knowledge.retrieval.models).

## Alias `SectionKind`

Re-exported from [`parrot.knowledge.retrieval.sections.SectionKind`](API-Reference-parrot.knowledge.retrieval.sections).

## Class `ServingDecision`

Which of §6.3's four serving behaviours applies to one request.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `SERVE_STALE` |  | Serve the stale body; record in `stale_sources`; the caller must surface the marker. |
| `REGENERATE_THEN_STALE_FALLBACK` |  | Single-flight regenerate; on deadline miss, serve stale + marker. |
| `SKIP_TO_L0` |  | Skip L1 entirely; fall back to L0 source excerpts. |
| `BLOCK_REGENERATE_THEN_L0_FALLBACK` |  | Block on regeneration up to the deadline; then fall back to L0. |

## Class `SourceDigest`

One `(node_id, digest)` pair a `WikiSection` declares as a source.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | The L0 node this digest is over. |
| `digest` | `str` |  | The derived digest (TASK-2273) at generation time. |
| `digest_scope` | `DigestScope` |  | The granularity that digest was computed at. |

## Class `WikiPage`

A structured L1 document anchored to one L0 subtree (spec §6.1).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `page_id` | `str` |  | Stable identifier — hash of ``(repo, scope_uri)``. |
| `scope` | `NodeRef` |  | The `NodeRef` this page summarizes. |
| `sections` | `Mapping[SectionKind, WikiSection]` |  | This page's sections, keyed by `SectionKind`. Not every `SectionKind` need be present. |

## Class `WikiSection`

One addressable section of a `WikiPage` (spec §6.1).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `SectionKind` |  | Which `SectionKind` this is. |
| `body` | `str` |  | Markdown prose. |
| `sources` | `tuple[SourceDigest, ...]` |  | `SourceDigest`s this section's body was generated from — scoped to THIS section, not the whole page. |
| `token_estimate` | `int` |  | Estimated token count of `body`. |
| `generated_at` | `datetime` |  | When this section was last (re)generated. |
| `generator` | `GeneratorInfo` |  | Attribution for the generation. |
| `state` | `Literal['FRESH', 'STALE', 'REGENERATING']` |  | ``"FRESH"``, ``"STALE"``, or ``"REGENERATING"``. |
| `coherence_group` | `str` |  | `compute_coherence_group(sources)` — stamped at construction so staleness comparisons don't recompute it. |

## Function `compute_coherence_group`

Digest a section's `(node_id, digest)` multiset (RQ-2).

Two sections sharing a `coherence_group` describe the same point-in-
time state of the code; `ContextBundle.mixed_freshness` is set when
selected sections do NOT share one (spec §9.1 RQ-2).

`compute_coherence_group(sources: tuple[SourceDigest, ...]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sources` | `tuple[SourceDigest, ...]` |  | The section's declared `SourceDigest`s. |

Returns: `str` — A stable sha256 hex digest of the sorted ``node_id:digest`` pairs.

## Function `compute_mixed_freshness`

``True`` iff `selected_sections` do not all share one `coherence_group`.

RQ-2: mixed freshness within a bundle is acceptable and must be
surfaced (`ContextBundle.mixed_freshness`), not prevented.

`compute_mixed_freshness(selected_sections: Iterable[WikiSection]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `selected_sections` | `Iterable[WikiSection]` |  | The `WikiSection`s a request actually selected. |

Returns: `bool` — ``True`` if two or more distinct `coherence_group`s are present.

## Function `compute_page_id`

Compute a stable `WikiPage.page_id` from `(repo, scope_uri)`.

`compute_page_id(repo: str, scope_uri: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo` | `str` |  | Repository name. |
| `scope_uri` | `str` |  | The scope node's `NodeRef.uri`. |

Returns: `str` — A stable sha256 hex digest.

## Function `invalidate_ancestors`

Invalidate `changed_node_id`'s own page, then walk ancestors upward.

Vertical scoping (spec §6.2): a change to one method invalidates the
corresponding section of its class page AND every ancestor page — but
NEVER siblings, since this only ever walks `parent_id` upward. Capped
at `max_ancestor_depth` (ancestor invalidation is the expensive
direction) and cycle-safe (a visited set breaks a pathological
`parent_id` cycle rather than hanging re-index).

`invalidate_ancestors(*, changed_node_id: str, pages_by_scope_node_id: Mapping[str, WikiPage], parent_of: Mapping[str, str | None], current_digests: Mapping[str, str], max_ancestor_depth: int = 5) -> dict[str, WikiPage]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `changed_node_id` | `str` |  | The L0 node whose content changed. |
| `pages_by_scope_node_id` | `Mapping[str, WikiPage]` |  | Every known `WikiPage`, keyed by its `scope`'s node_id (not `page_id` — this needs the raw L0 id to walk `parent_of`). |
| `parent_of` | `Mapping[str, str \| None]` |  | ``node_id -> parent node_id`` (or ``None`` at the root), for the ancestor walk. |
| `current_digests` | `Mapping[str, str]` |  | ``node_id -> current digest``. |
| `max_ancestor_depth` | `int` | `5` | Maximum number of ancestor hops to invalidate. |

Returns: `dict[str, WikiPage]` — ``node_id -> updated WikiPage`` for every page actually visited (only pages that exist in `pages_by_scope_node_id`).

## Function `invalidate_page`

Apply `invalidate_section` to every section of `page` (horizontal scoping).

Only sections whose declared sources actually moved transition to
STALE — most edits touch `CONTRACTS`/`USAGE` while `RATIONALE` and
`GOTCHAS` stay untouched (spec §6.2).

`invalidate_page(page: WikiPage, current_digests: Mapping[str, str]) -> WikiPage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `WikiPage` |  | The page to check. |
| `current_digests` | `Mapping[str, str]` |  | ``node_id -> current digest``. |

Returns: `WikiPage` — A copy of `page` with any affected sections marked STALE.

## Function `invalidate_section`

Transition `section` FRESH -> STALE if any of its sources moved.

Never eager-regenerates — this only flips the `state` field. A section
is regenerated later, only when a request actually selects it and
``budget.max_llm_calls > 0`` (spec §6.2).

`invalidate_section(section: WikiSection, current_digests: Mapping[str, str]) -> WikiSection`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `section` | `WikiSection` |  | The section to check. |
| `current_digests` | `Mapping[str, str]` |  | ``node_id -> current digest``, freshly derived (TASK-2273) at invalidation time. |

Returns: `WikiSection` — `section` unchanged if it is already non-FRESH or all its sources still match; otherwise a copy with ``state="STALE"``.

## Attribute `logger`

## Function `resolve_serving_decision`

Resolve which serving behaviour applies (spec §6.3's serving matrix).

| allow_stale | max_llm_calls | Behaviour |
|---|---|---|
| True | 0 | `SERVE_STALE` |
| True | >0 | `REGENERATE_THEN_STALE_FALLBACK` |
| False | 0 | `SKIP_TO_L0` |
| False | >0 | `BLOCK_REGENERATE_THEN_L0_FALLBACK` |

`resolve_serving_decision(*, allow_stale: bool, max_llm_calls: int) -> ServingDecision`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `allow_stale` | `bool` |  | `RetrievalBudget.allow_stale`. |
| `max_llm_calls` | `int` |  | `RetrievalBudget.max_llm_calls`. |

Returns: `ServingDecision` — The applicable `ServingDecision`.
