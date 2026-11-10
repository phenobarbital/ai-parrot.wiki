# parrot.knowledge.retrieval.sections

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/retrieval/sections.py)

`SectionSelector` — derives which wiki sections a query needs (OQ-5).

Spec §6.1. Splitting is a **retrieval-time selection over addressable
sections**, not a generation-time page-splitting heuristic: a `WikiPage`
(TASK-2283) is a structured document, sections are the addressable unit.
This is where §4's `QueryClass` taxonomy pays off a second time — the
classifier supplies a selector, so a hot module never produces an unusable
8k-token page, because nobody ever asks for the whole page.

Note: `SectionKind` is NOT `parrot.knowledge.wiki.models.WikiPageCategory`
(FEAT-260's page-*type* taxonomy — SUMMARY/ENTITY/CONCEPT/COMPARISON/
OVERVIEW/SYNTHESIS/ANSWER/ARCHIVE). The two are different, orthogonal
taxonomies that coexist (spec §14.3) — do not conflate or "unify" them.

## Attribute `GOTCHA_TAGS`

Type: `frozenset[str]`

## Alias `QueryClass`

Re-exported from [`parrot.knowledge.retrieval.classifier.QueryClass`](API-Reference-parrot.knowledge.retrieval.classifier).

## Attribute `RATIONALE_TAGS`

Type: `frozenset[str]`

## Class `SectionKind`

Addressable sections of a `WikiPage` (spec §6.1).

## Class `SectionSelector`

Which `WikiSection`s a query needs, and how to fill them under budget.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `include` | `tuple[SectionKind, ...]` |  | Section kinds to fetch, in priority order. |
| `max_tokens_per_section` | `int` | `1200` | Per-section token cap. |
| `fill_order` | `tuple[SectionKind, ...]` |  | Order to greedily fill sections in when the overall token budget is tight. Defaults to `include`'s order unless a `QueryClass` needs otherwise. |

## Attribute `logger`

## Function `selector_for`

Return the `SectionSelector` for `query_class`.

Plain dict lookup — every `QueryClass` member has an entry, so this
never raises `KeyError` for a valid `QueryClass`.

`selector_for(query_class: QueryClass) -> SectionSelector`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query_class` | `QueryClass` |  | The classified `QueryClass`. |

Returns: `SectionSelector` — The `SectionSelector` to drive `AncestrySummaryPolicy`/ `RationalePolicy` retrieval args.
