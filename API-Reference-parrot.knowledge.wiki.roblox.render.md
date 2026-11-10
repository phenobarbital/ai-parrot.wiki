# parrot.knowledge.wiki.roblox.render

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/roblox/render.py)

Pure, deterministic Roblox API class/enum page rendering (FEAT-532 TASK-2901).

No HTTP, no publication, no registry mutation, no wall-clock data in
stable content — this module is a pure function of its inputs (the
acquired dump + creator-docs YAML). Given the same inputs it always
produces byte-identical page bodies and identically-ordered edges/catalog
entries (spec: "Generated page content and edges are deterministic for
identical inputs; acquisition timestamps are manifest metadata, not
content changes").

Two-stage pipeline:

1. :func:`build_normalized_dump` — merges exact dump class/member
   identities (existence, superclass, parameters, return types,
   security, thread safety, enum items — all dump-authoritative) with
   optional creator-docs prose (description/doc link only), into the
   :class:`~parrot.knowledge.wiki.roblox.models.NormalizedApiDump`
   TASK-2897 defined.
2. :func:`render_generation` — renders one sorted
   :class:`~parrot.knowledge.wiki.store.WikiPageRecord` per class/enum,
   ``extends``/``references`` edges restricted to entities present in
   *this* generation, and the :class:`~parrot.knowledge.wiki.roblox.models.RobloxApiCatalog`.

## Alias `NormalizedApiDump`

Re-exported from [`parrot.knowledge.wiki.roblox.models.NormalizedApiDump`](API-Reference-parrot.knowledge.wiki.roblox.models).

## Class `RenderedGeneration`

Output of :func:`render_generation`: everything TASK-2902 needs to
publish one API generation, plus the counts/diagnostics that feed its
manifest.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pages` | `list[WikiPageRecord]` |  |  |
| `edges` | `list[tuple[str, str, str]]` |  |  |
| `catalog` | `RobloxApiCatalog` |  |  |
| `class_count` | `int` |  |  |
| `enum_count` | `int` |  |  |
| `structural_only_count` | `int` |  |  |
| `missing_doc_classes` | `list[str]` | `list()` |  |
| `skipped` | `list[str]` | `list()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `pages` | `list[WikiPageRecord]` |  | Sorted (by ``concept_id``) class/enum pages. |
| `edges` | `list[tuple[str, str, str]]` |  | Sorted ``(source_concept_id, target_concept_id, rel)`` tuples — the store's actual ``(src, dst, rel)`` convention (verified against ``store.py``'s ``add_edges``/ ``replace_source_slice``, e.g. ``SELECT src, dst, rel FROM edges``); ``rel`` is ``"extends"`` or ``"references"``. |
| `catalog` | `RobloxApiCatalog` |  | The generation's :class:`RobloxApiCatalog`. |
| `class_count` | `int` |  | Number of class pages rendered. |
| `enum_count` | `int` |  | Number of enum pages rendered. |
| `structural_only_count` | `int` |  | Classes with no creator-docs description. |
| `missing_doc_classes` | `list[str]` | `field(default_factory=list)` | Sorted names of structural-only classes. |
| `skipped` | `list[str]` | `field(default_factory=list)` | Diagnostics for dump entities that could not be rendered (e.g. unresolvable member data). |

## Alias `RobloxApiCatalog`

Re-exported from [`parrot.knowledge.wiki.roblox.models.RobloxApiCatalog`](API-Reference-parrot.knowledge.wiki.roblox.models).

## Alias `RobloxApiClass`

Re-exported from [`parrot.knowledge.wiki.roblox.models.RobloxApiClass`](API-Reference-parrot.knowledge.wiki.roblox.models).

## Alias `RobloxApiEnum`

Re-exported from [`parrot.knowledge.wiki.roblox.models.RobloxApiEnum`](API-Reference-parrot.knowledge.wiki.roblox.models).

## Alias `RobloxApiEnumItem`

Re-exported from [`parrot.knowledge.wiki.roblox.models.RobloxApiEnumItem`](API-Reference-parrot.knowledge.wiki.roblox.models).

## Alias `RobloxApiMember`

Re-exported from [`parrot.knowledge.wiki.roblox.models.RobloxApiMember`](API-Reference-parrot.knowledge.wiki.roblox.models).

## Alias `RobloxApiParameter`

Re-exported from [`parrot.knowledge.wiki.roblox.models.RobloxApiParameter`](API-Reference-parrot.knowledge.wiki.roblox.models).

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Function `build_normalized_dump`

Merge exact dump identities with optional creator-docs prose.

The dump is authoritative for existence, inheritance, member kinds,
parameters, return types, security, thread safety, and enum items;
``class_docs`` (from TASK-2900's acquisition) supplies only
:attr:`~parrot.knowledge.wiki.roblox.models.RobloxApiClass.description`/
:attr:`~....doc_url`. A class absent from ``class_docs`` is a
complete, valid structural-only page — never an error.

`build_normalized_dump(api_dump: dict[str, Any], class_docs: dict[str, Any]) -> NormalizedApiDump`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `api_dump` | `dict[str, Any]` |  | The parsed API dump (already validated by TASK-2900 to contain a ``"Classes"`` list). |
| `class_docs` | `dict[str, Any]` |  | Class name -> parsed creator-docs YAML content. |

Returns: `NormalizedApiDump` — The merged, not-yet-sorted :class:`NormalizedApiDump`. (Sorting for deterministic output order is :func:`render_generation`'s job.)

## Alias `class_page_id`

Re-exported from [`parrot.knowledge.wiki.roblox.models.class_page_id`](API-Reference-parrot.knowledge.wiki.roblox.models).

## Alias `enum_page_id`

Re-exported from [`parrot.knowledge.wiki.roblox.models.enum_page_id`](API-Reference-parrot.knowledge.wiki.roblox.models).

## Function `render_generation`

Render one full, deterministic API generation from a merged dump.

`render_generation(dump: NormalizedApiDump, *, generation_id: str, schema_version: int) -> RenderedGeneration`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dump` | `NormalizedApiDump` |  | The merged :class:`NormalizedApiDump` from :func:`build_normalized_dump`. |
| `generation_id` | `str` |  | Stable identity of this generation (recorded in every page body as provenance, never wall-clock data). |
| `schema_version` | `int` |  | Renderer schema version — a bump here forces downstream enrichment invalidation independent of upstream source changes (spec §"API plane acquisition"). |

Returns: `RenderedGeneration` — class:`RenderedGeneration`. Deterministic: reordering ``dump.classes``/``dump.enums`` before calling this produces byte-identical output (everything is (re-)sorted internally).

## Alias `wiki_store`

Re-exported from [`parrot.knowledge.wiki.store`](API-Reference-parrot.knowledge.wiki).
