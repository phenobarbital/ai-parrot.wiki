# parrot.knowledge.manuals.library

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/manuals/library.py)

ManualLibrary: staged ingest of assembly manuals into cards (FEAT-601 M8).

## Alias `AlignmentReport`

Re-exported from [`parrot.knowledge.manuals.video.AlignmentReport`](API-Reference-parrot.knowledge.manuals.video).

## Alias `CaptioningUnavailable`

Re-exported from [`parrot.knowledge.manuals.figures.CaptioningUnavailable`](API-Reference-parrot.knowledge.manuals.figures).

## Alias `CatalogError`

Re-exported from [`parrot.knowledge.manuals.catalog.CatalogError`](API-Reference-parrot.knowledge.manuals.catalog).

## Alias `FieldProvenance`

Re-exported from [`parrot.knowledge.common.provenance.FieldProvenance`](API-Reference-parrot.knowledge.common.provenance).

## Alias `FigureCandidate`

Re-exported from [`parrot.knowledge.manuals.figures.FigureCandidate`](API-Reference-parrot.knowledge.manuals.figures).

## Class `ImageOnlyManual`

The PDF has no extractable text (scanned); OCR is out of scope in v1.

## Class `IngestResult`

Outcome of one ingest/refresh; counts feed the CLI summary and spikes.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `Optional[ManualCard]` | `None` |  |
| `status` | `Literal['created', 'updated', 'unchanged', 'refused']` |  |  |
| `procedures` | `int` | `0` |  |
| `steps` | `int` | `0` |  |
| `figures_paired` | `int` | `0` |  |
| `figures_unpaired` | `int` | `0` |  |
| `hazards` | `int` | `0` |  |
| `tips_relinked` | `int` | `0` |  |
| `tips_orphaned` | `int` | `0` |  |
| `queue_entries` | `list[str]` |  |  |
| `warnings` | `list[str]` |  |  |

## Alias `JudgementLog`

Re-exported from [`parrot.knowledge.manuals.video.JudgementLog`](API-Reference-parrot.knowledge.manuals.video).

## Alias `ManualCard`

Re-exported from [`parrot.knowledge.manuals.models.ManualCard`](API-Reference-parrot.knowledge.manuals.models).

## Alias `ManualCatalogStore`

Re-exported from [`parrot.knowledge.manuals.catalog.ManualCatalogStore`](API-Reference-parrot.knowledge.manuals.catalog).

## Alias `ManualGraphLoader`

Re-exported from [`parrot.knowledge.manuals.graph_loader.ManualGraphLoader`](API-Reference-parrot.knowledge.manuals.graph_loader).

## Class `ManualLibrary`

Ingest manuals into the tenant catalog, then publish to the graph.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `catalog` | `ManualCatalogStore` |  |  |
| `storage_root` | `str \| Path` |  |  |
| `evidence_root` | `str \| Path` |  |  |
| `adapter` | `Any` | `None` |  |
| `file_manager` | `Any` |  |  |
| `vision_client` | `Any \| None` | `None` |  |
| `indexer_factory` | `Optional[Callable[[Path, Any], TreeIndexer]]` | `None` |  |
| `graph_loader` | `Optional[ManualGraphLoader]` | `None` |  |
| `max_procedure_sections` | `int` | `20` |  |
| `now` | `Callable[[], datetime]` | `_utcnow` |  |

### Method `ManualLibrary.add_manual`

sha dedup → markdown → staged tree → carding → figures → assemble → upsert → publish.

`add_manual(source: str | Path, *, equipment: Sequence[str], revision: str, source_uri: Optional[str] = None, force: bool = False) -> IngestResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str \| Path` |  |  |
| `equipment` | `Sequence[str]` |  |  |
| `revision` | `str` |  |  |
| `source_uri` | `Optional[str]` | `None` |  |
| `force` | `bool` | `False` |  |

Returns: `IngestResult`

### Method `ManualLibrary.add_folder`

Ingest every supported file; equipment/revision come from a sidecar `<file>.manual.json`.

`add_folder(folder: str | Path, *, recursive: bool = False, force: bool = False) -> list[IngestResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `folder` | `str \| Path` |  |  |
| `recursive` | `bool` | `False` |  |
| `force` | `bool` | `False` |  |

Returns: `list[IngestResult]`

### Method `ManualLibrary.add_video`

align_video over the stored card; persist segments with expected_revision; judgement log under storage_root.

`add_video(manual_id: str, *, uri: str, transcript: Mapping[str, Any] | None = None, local_path: Optional[Path] = None, force: bool = False) -> AlignmentReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |
| `uri` | `str` |  |  |
| `transcript` | `Mapping[str, Any] \| None` | `None` |  |
| `local_path` | `Optional[Path]` | `None` |  |
| `force` | `bool` | `False` |  |

Returns: `AlignmentReport`

### Method `ManualLibrary.refresh`

New revision: append ManualVersion, carry forward step identities, publish, relink.

`refresh(manual_id: str, source: str | Path, *, revision: str) -> IngestResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |
| `source` | `str \| Path` |  |  |
| `revision` | `str` |  |  |

Returns: `IngestResult`

### Method `ManualLibrary.verify_procedure`

Flip verification → verified (verified_by/at) and freeze the current ManualVersion.

`verify_procedure(manual_id: str, procedure_id: str, *, user: str, expected_revision: Optional[int] = None) -> ManualCard`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |
| `procedure_id` | `str` |  |  |
| `user` | `str` |  |  |
| `expected_revision` | `Optional[int]` | `None` |  |

Returns: `ManualCard`

### Method `ManualLibrary.load_section`

Body of ``node_id`` in the archived snapshot of ``version_n`` (read by ProcedureVerifier).

`load_section(manual_id: str, node_id: str, *, version_n: int) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |
| `node_id` | `str` |  |  |
| `version_n` | `int` |  |  |

Returns: `Optional[str]`

## Alias `ManualVersion`

Re-exported from [`parrot.knowledge.manuals.models.ManualVersion`](API-Reference-parrot.knowledge.manuals.models).

## Alias `MediaRef`

Re-exported from [`parrot.knowledge.manuals.models.MediaRef`](API-Reference-parrot.knowledge.manuals.models).

## Alias `NodeContentStore`

Re-exported from [`parrot.knowledge.pageindex.content_store.NodeContentStore`](API-Reference-parrot.knowledge.pageindex.content_store).

## Alias `SourceFormat`

Re-exported from [`parrot.knowledge.manuals.models.SourceFormat`](API-Reference-parrot.knowledge.manuals.models).

## Alias `SourceInfo`

Re-exported from [`parrot.knowledge.manuals.carding.SourceInfo`](API-Reference-parrot.knowledge.manuals.carding).

## Class `TreeIndexer`

The PageIndex surface the library depends on (PageIndexToolkit or a test double).

### Method `TreeIndexer.create_tree`

`create_tree(tree_name: str, doc_name: Optional[str] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `doc_name` | `Optional[str]` | `None` |  |

Returns: `dict[str, Any]`

### Method `TreeIndexer.insert_markdown`

`insert_markdown(tree_name: str, markdown: str, parent_node_id: Optional[str] = None, doc_name: Optional[str] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `markdown` | `str` |  |  |
| `parent_node_id` | `Optional[str]` | `None` |  |
| `doc_name` | `Optional[str]` | `None` |  |

Returns: `dict[str, Any]`

### Method `TreeIndexer.get_tree`

`get_tree(tree_name: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |

Returns: `dict[str, Any]`

### Method `TreeIndexer.delete_tree`

`delete_tree(tree_name: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |

Returns: `dict[str, Any]`

## Alias `UnknownManualError`

Re-exported from [`parrot.knowledge.manuals.catalog.UnknownManualError`](API-Reference-parrot.knowledge.manuals.catalog).

## Alias `align_video`

Re-exported from [`parrot.knowledge.manuals.video.align_video`](API-Reference-parrot.knowledge.manuals.video).

## Alias `assemble_card`

Re-exported from [`parrot.knowledge.manuals.carding.assemble_card`](API-Reference-parrot.knowledge.manuals.carding).

## Alias `caption_figures`

Re-exported from [`parrot.knowledge.manuals.figures.caption_figures`](API-Reference-parrot.knowledge.manuals.figures).

## Alias `derive_toc`

Re-exported from [`parrot.knowledge.bookstore.carding.derive_toc`](API-Reference-parrot.knowledge.bookstore.carding).

## Alias `draft_manual`

Re-exported from [`parrot.knowledge.manuals.carding.draft_manual`](API-Reference-parrot.knowledge.manuals.carding).

## Alias `extract_figures`

Re-exported from [`parrot.knowledge.manuals.figures.extract_figures`](API-Reference-parrot.knowledge.manuals.figures).

## Alias `extract_markdown_per_page`

Re-exported from [`parrot.knowledge.pageindex.pdf_to_markdown.extract_markdown_per_page`](API-Reference-parrot.knowledge.pageindex.pdf_to_markdown).

## Alias `load_bodies`

Re-exported from [`parrot.knowledge.common.validation.load_bodies`](API-Reference-parrot.knowledge.common.validation).

## Attribute `logger`

## Alias `manual_snapshot_payload`

Re-exported from [`parrot.knowledge.manuals.models.manual_snapshot_payload`](API-Reference-parrot.knowledge.manuals.models).

## Alias `map_callouts`

Re-exported from [`parrot.knowledge.manuals.figures.map_callouts`](API-Reference-parrot.knowledge.manuals.figures).

## Alias `queue_entries_for`

Re-exported from [`parrot.knowledge.manuals.catalog.queue_entries_for`](API-Reference-parrot.knowledge.manuals.catalog).

## Alias `resolve_callout_mapper`

Re-exported from [`parrot.knowledge.manuals.figures.resolve_callout_mapper`](API-Reference-parrot.knowledge.manuals.figures).

## Alias `resolve_captioner`

Re-exported from [`parrot.knowledge.manuals.figures.resolve_captioner`](API-Reference-parrot.knowledge.manuals.figures).

## Alias `slugify`

Re-exported from [`parrot.knowledge.bookstore.carding.slugify`](API-Reference-parrot.knowledge.bookstore.carding).

## Alias `unique_slug`

Re-exported from [`parrot.knowledge.bookstore.carding.unique_slug`](API-Reference-parrot.knowledge.bookstore.carding).

## Alias `unpaired_references`

Re-exported from [`parrot.knowledge.manuals.figures.unpaired_references`](API-Reference-parrot.knowledge.manuals.figures).

## Alias `upload_figures`

Re-exported from [`parrot.knowledge.manuals.figures.upload_figures`](API-Reference-parrot.knowledge.manuals.figures).
