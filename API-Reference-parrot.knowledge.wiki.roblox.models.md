# parrot.knowledge.wiki.roblox.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/roblox/models.py)

Typed data contracts shared by the Roblox mapping and API tracks (FEAT-532).

These are **proposed** new types (spec §2 "Data Models and New Public
Interfaces") — none of them existed before this task. They exist so
TASK-2898 (project/sourcemap resolution), TASK-2900/2901/2902 (API
acquisition/render/publication), and TASK-2906/2907 (enrichment) can be
implemented independently, in parallel, against an agreed shape instead of
sharing file edits.

Deliberately inert on import: no network client, no filesystem access, no
tree-sitter/grammar loading. Every model is a plain
:class:`pydantic.BaseModel` following the same conventions as
``languages/base.py`` (:class:`~parrot.knowledge.wiki.languages.base.LanguageOutline`)
and ``project.py`` (:class:`~parrot.knowledge.wiki.project.WikiNamespaceConfig`).

## Class `NormalizedApiDump`

The full normalized dump + creator-docs join, read-only input to
``roblox/render.py``.

Sorted by :attr:`RobloxApiClass.name` / :attr:`RobloxApiEnum.name` is
the renderer's responsibility (spec: "Sort entities/edges ... for
... identical replay"), not enforced here — this type only carries
the joined data.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `classes` | `list[RobloxApiClass]` |  |  |
| `enums` | `list[RobloxApiEnum]` |  |  |

## Class `RobloxApiCatalog`

Class/enum names -> unqualified local page ids, for one generation.

Local ids are unqualified (``class/Players``, ``enum/Material``);
federation is responsible for qualifying them (``roblox::class/Players``)
at the read boundary, never at generation time.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `generation_id` | `str` |  |  |
| `classes` | `dict[str, str]` |  |  |
| `enums` | `dict[str, str]` |  |  |

### Method `RobloxApiCatalog.page_id_for_class`

Return the unqualified page id for a known class, else ``None``.

`page_id_for_class(name: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `str | None`

### Method `RobloxApiCatalog.page_id_for_enum`

Return the unqualified page id for a known enum, else ``None``.

`page_id_for_enum(name: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `str | None`

## Class `RobloxApiClass`

One normalized API dump class entity, joined with creator-docs prose.

The dump is authoritative for :attr:`name`, :attr:`superclass`,
:attr:`members` and :attr:`tags` (spec §"API plane acquisition"); only
:attr:`description` and :attr:`doc_url` come from creator-docs and may
legitimately be ``None`` — a missing YAML file for a class is a
supported *structural-only* page, not an error.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `superclass` | `str \| None` | `None` |  |
| `members` | `list[RobloxApiMember]` |  |  |
| `tags` | `list[str]` |  |  |
| `description` | `str \| None` | `None` |  |
| `doc_url` | `str \| None` | `None` |  |

## Class `RobloxApiEnum`

One normalized API dump enum entity.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `items` | `list[RobloxApiEnumItem]` |  |  |
| `description` | `str \| None` | `None` |  |

## Class `RobloxApiEnumItem`

One named value of an API dump enum.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `value` | `int` |  |  |

## Class `RobloxApiIngestResult`

Outcome of one ``ingest_roblox_api()`` call.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `generation_dir` | `str` |  | Path to the isolated, immutable generation directory this call resolved to (freshly published, or the existing validated one on a cache hit). |
| `manifest` | `RobloxApiManifest` |  | The resolved generation's manifest. |
| `reused` | `bool` |  | ``True`` when this call made zero HTTP requests and reused an existing validated generation (the default ingestion behavior absent ``--refresh``). |
| `published` | `bool` |  | ``True`` when this call performed a new atomic namespace-registry pointer update. Mutually informative with :attr:`reused` (a cache hit is never also a publish). |
| `diagnostics` | `list[str]` |  | Human-readable notes (e.g. "nothing changed, generation reused", partial failure detail preserved from a failed refresh that retained the last good generation). |

## Class `RobloxApiManifest`

One API generation's provenance and content identity.

:attr:`downloaded_at` is deliberately kept separate from every other
field: acquisition timestamps are manifest *metadata*, not content —
two generations acquired at different times from the same
``studio_version``/``creator_docs_commit``/``renderer_schema_version``
must be content-identical (spec: "Generated page content and edges
are deterministic for identical inputs; acquisition timestamps are
manifest metadata, not content changes").

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `studio_version` | `str` |  | Resolved Studio version string (from ``versionQTStudio``), pins the API dump. |
| `creator_docs_commit` | `str` |  | SHA-pinned commit of the ``Roblox/creator-docs`` repository the tarball was fetched at. |
| `renderer_schema_version` | `int` |  | Version of the page/edge rendering schema that produced this generation; a bump forces enrichment invalidation even when neither upstream source changed. |
| `source_hashes` | `dict[str, str]` |  | Content hash per acquired payload (e.g. ``{"api_dump": "<sha256>", "creator_docs_tarball": "<sha256>"}``), used by ``--refresh`` to detect "nothing changed, reuse". |
| `downloaded_at` | `str` |  | ISO-8601 acquisition timestamp. Metadata only. |
| `class_count` | `int` |  | Number of class pages generated. Not a fixed acceptance count (spec: "observed counts are historical measurements, not fixed acceptance counts") — just a recorded fact about this generation. |
| `enum_count` | `int` |  | Number of enum pages generated. |
| `structural_only_count` | `int` |  | Classes with no creator-docs prose (missing YAML), rendered as structural-only pages. |
| `missing_doc_classes` | `list[str]` |  | Names of classes rendered structural-only. |
| `skipped` | `list[str]` |  | Diagnostics for dump entities that could not be rendered (e.g. unresolvable ``extends``/``references``). |

## Class `RobloxApiMember`

One member (property/function/event/callback) of a dump class.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `member_type` | `str` |  | One of ``"Property" \| "Function" \| "Event" \| "Callback"`` — matches the official API dump's ``MemberType``. |
| `value_type` | `str \| None` | `None` | Property value type, or return-adjacent type for simple members; ``None`` when not applicable. |
| `parameters` | `list[RobloxApiParameter]` |  | Ordered parameter list (functions/callbacks/events). |
| `return_type` | `str \| None` | `None` | Function/callback return type, when applicable. |
| `security` | `str \| None` | `None` | Security context string from the dump (e.g. ``"None"``, ``"LocalUserSecurity"``), preserved verbatim. |
| `thread_safety` | `str \| None` | `None` | Thread-safety string from the dump, preserved verbatim (e.g. ``"Safe"``, ``"Unsafe"``, ``"ReadSafe"``). |
| `tags` | `list[str]` |  | Raw dump tags (e.g. ``["Deprecated"]``), preserved verbatim. |

## Class `RobloxApiParameter`

One parameter of an API dump function/event/callback member.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `type` | `str` |  |  |

## Class `RobloxApiReferenceCandidate`

One candidate code-to-API reference, pending catalog resolution.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source_span` | `tuple[int, int]` |  | ``(start_byte, end_byte)`` offsets in the source file this candidate was extracted from — diagnostic only, never used as a wiki identity. |
| `recognized_root` | `str` |  | The known root the candidate resolved against (e.g. ``"workspace"``, ``"game"``, an explicit ``GetService`` argument) — never a shadowed/local-aliased name (spec §8: local shadowing excludes a candidate). |
| `extraction_kind` | `RobloxReferenceExtractionKind` |  | How the candidate was recognized. |
| `target_name` | `str` |  | The candidate class/enum name as written in source. |

## Class `RobloxFileEnrichment`

One source file's Roblox enrichment: DataModel section + API candidates.

Kept as a dedicated, source-owned carrier — never folded into
:class:`~parrot.knowledge.wiki.languages.base.LanguageOutline`, whose
``refs`` field is reserved for structural symbol references (spec
§"Code-to-API linking": "Do not ... reuse ``LanguageOutline.refs`` as
an external-edge transport").

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_path` | `str` |  | Repository-relative path of the enriched source file. |
| `datamodel_section` | `str` | `''` | Rendered DataModel instance-path/``className`` body section text for this file's page, or ``""`` when no mapping was available for this file. |
| `reference_candidates` | `list[RobloxApiReferenceCandidate]` |  | Candidate API references extracted from this file, pending resolution against a :class:`RobloxApiCatalog`. |
| `dependency_digest` | `str` | `''` | Combined invalidation key — hashes the mapping digest, API catalog generation id, renderer version and source bytes together, so a mapping/catalog/renderer change invalidates enrichment even when Luau source bytes are unchanged (spec §"Code-to-API linking"). |
| `diagnostics` | `list[str]` |  | Human-readable degrade/skip reasons (e.g. "no API catalog available, skipped API linking"). |

## Class `RobloxInstanceIndex`

File<->DataModel-instance association index for one repository scan.

Built once per scan from ``sourcemap.json`` (preferred) or
``default.project.json`` (fallback), never both blended. Associations
are intentionally one-to-many in both directions: a Rojo mapping can
legitimately point more than one instance path at the same file (e.g.
a shared module linked into several services), and — for
``init.luau``/``init.lua`` folder conventions — more than one instance
can be represented by files that resolve to the same folder. Neither
direction is collapsed or arbitrarily de-duplicated; callers render
every valid association in **stable sorted order**.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `file_to_instances` | `dict[str, list[str]]` |  | Repository-relative source path -> sorted list of DataModel instance paths (e.g. ``"src/Main.luau" -> ["game.ServerScriptService.Main"]"``). |
| `instance_to_files` | `dict[str, list[str]]` |  | DataModel instance path -> sorted list of repository-relative source paths that map to it. |
| `class_names` | `dict[str, str]` |  | DataModel instance path -> its Rojo ``className`` (e.g. ``"ModuleScript"``, ``"Script"``, ``"LocalScript"``). |
| `source_kind` | `str` | `'none'` | Which mapping source produced this index. ``"none"`` means no valid mapping was found — the index carries only :attr:`diagnostics` and callers proceed with local requires only (spec §"Code-to-API linking": build code pages and local requires, report skipped linking, perform no network access). |
| `mapping_digest` | `str` | `''` | Content hash of the mapping input(s) actually used, so downstream enrichment invalidation (TASK-2907) can detect "the mapping changed" independent of source bytes. |
| `diagnostics` | `list[str]` |  | Human-readable degrade reasons (missing file, malformed JSON, stale entry, over-depth, escaping path, ambiguous instance name, etc.) — never raised as exceptions. |

## Class `RobloxReferenceExtractionKind`

How one candidate API reference was recognized in Luau source.

``CHAINED_ACCESS`` covers the owner's "everything, including chained
accesses" decision (spec §8: ``workspace.Terrain``-style access on a
known root) — accepted despite its false-positive cost.

## Function `class_page_id`

Render the stable unqualified page id for an API class.

`class_page_id(name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `str`

## Function `enum_page_id`

Render the stable unqualified page id for an API enum.

`enum_page_id(name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `str`
