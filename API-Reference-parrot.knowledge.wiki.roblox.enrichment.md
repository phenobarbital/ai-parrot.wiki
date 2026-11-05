# parrot.knowledge.wiki.roblox.enrichment

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/roblox/enrichment.py)

Source-owned Roblox body enrichment and dependency digest (FEAT-532 TASK-2907).

Post-processes an already-built :class:`~parrot.knowledge.wiki.repo_scan.RepoScan`
(never re-scans, never touches the network, never invokes an external
language tool): attaches a rendered DataModel body section and resolved
API reference edges to each Luau :class:`~parrot.knowledge.wiki.repo_scan.FileSlice`,
using TASK-2898's :class:`~parrot.knowledge.wiki.roblox.models.RobloxInstanceIndex`
and TASK-2901's :class:`~parrot.knowledge.wiki.roblox.models.RobloxApiCatalog`.

Returns a **new** ``RepoScan`` (the input is never mutated) plus one
:class:`~parrot.knowledge.wiki.roblox.models.RobloxFileEnrichment` per
enriched Luau file, carrying the full diagnostic/candidate detail and a
:attr:`~RobloxFileEnrichment.dependency_digest` that changes whenever the
mapping, the API catalog generation, the renderer schema, or the
configured namespace changes — even when the Luau source bytes
themselves are unchanged (spec §"Code-to-API linking": "installing or
refreshing the API or changing a mapping must update edges/body
enrichment even when Luau source bytes are unchanged"). Persisting these
records and deciding *when* to re-enrich an unchanged file is TASK-2909's
responsibility, not this module's.

## Attribute `DEFAULT_ROBLOX_NAMESPACE`

## Alias `FileSlice`

Re-exported from [`parrot.knowledge.wiki.repo_scan.FileSlice`](API-Reference-parrot.knowledge.wiki.repo_scan).

## Alias `RepoScan`

Re-exported from [`parrot.knowledge.wiki.repo_scan.RepoScan`](API-Reference-parrot.knowledge.wiki.repo_scan).

## Alias `RobloxApiCatalog`

Re-exported from [`parrot.knowledge.wiki.roblox.models.RobloxApiCatalog`](API-Reference-parrot.knowledge.wiki.roblox.models).

## Alias `RobloxFileEnrichment`

Re-exported from [`parrot.knowledge.wiki.roblox.models.RobloxFileEnrichment`](API-Reference-parrot.knowledge.wiki.roblox.models).

## Alias `RobloxInstanceIndex`

Re-exported from [`parrot.knowledge.wiki.roblox.models.RobloxInstanceIndex`](API-Reference-parrot.knowledge.wiki.roblox.models).

## Alias `class_page_id`

Re-exported from [`parrot.knowledge.wiki.roblox.models.class_page_id`](API-Reference-parrot.knowledge.wiki.roblox.models).

## Function `enrich_repo_scan`

Attach DataModel sections and API reference edges to Luau file slices.

`enrich_repo_scan(scan: RepoScan, *, instance_index: RobloxInstanceIndex | None, catalog: RobloxApiCatalog | None, namespace: str = DEFAULT_ROBLOX_NAMESPACE, renderer_schema_version: int = 1) -> tuple[RepoScan, dict[str, RobloxFileEnrichment]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scan` | `RepoScan` |  | An already-built :class:`RepoScan` (from :func:`~parrot.knowledge.wiki.repo_scan.scan_repository`). Never mutated — a new instance is returned. |
| `instance_index` | `RobloxInstanceIndex \| None` |  | TASK-2898's mapping index, or ``None``/ ``source_kind="none"`` when no valid mapping exists — every file then gets no DataModel section, with a diagnostic, and local requires/pages remain fully built (never a build failure). |
| `catalog` | `RobloxApiCatalog \| None` |  | TASK-2901's API catalog for the currently published generation, or ``None``/empty when no API plane has been ingested — every file then gets no external edges, with an explicit "skipped-linking" diagnostic, and zero network access is ever attempted here. |
| `namespace` | `str` | `DEFAULT_ROBLOX_NAMESPACE` | The namespace the Roblox API plane is federated under — participates in the dependency digest, so reconfiguring it invalidates enrichment. |
| `renderer_schema_version` | `int` | `1` | The active render schema version — participates in the dependency digest. |

Returns: `tuple[RepoScan, dict[str, RobloxFileEnrichment]]` — ``(enriched_scan, enrichment_by_rel_path)``. Only Luau files (``FileSlice.language == "luau"``) are touched; every other file's slice is returned byte-for-byte identical (polyglot scans and non-Luau languages are entirely unaffected). A file with neither a DataModel mapping nor any resolved API reference still gets a full, valid :class:`RobloxFileEnrichment` record (diagnostics-only) — it is never silently dropped from the returned mapping.

## Alias `enum_page_id`

Re-exported from [`parrot.knowledge.wiki.roblox.models.enum_page_id`](API-Reference-parrot.knowledge.wiki.roblox.models).

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Alias `extract_api_reference_candidates`

Re-exported from [`parrot.knowledge.wiki.roblox.references.extract_api_reference_candidates`](API-Reference-parrot.knowledge.wiki.roblox.references).

## Alias `file_concept_id`

Re-exported from [`parrot.knowledge.wiki.repo_scan.file_concept_id`](API-Reference-parrot.knowledge.wiki.repo_scan).

## Attribute `logger`

## Alias `qualify_id`

Re-exported from [`parrot.knowledge.wiki.context.qualify_id`](API-Reference-parrot.knowledge.wiki.context).
