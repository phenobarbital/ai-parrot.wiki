# parrot.knowledge.manuals.export

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/manuals/export.py)

Offline export bundle for one manual revision (FEAT-601 M14, Q9).

## Attribute `BUNDLE_SCHEMA_VERSION`

## Class `BundleManifest`

Manifest of a manual export bundle (AC22).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_version` | `str` | `BUNDLE_SCHEMA_VERSION` |  |
| `manual_id` | `str` |  |  |
| `revision` | `str` |  |  |
| `version_n` | `int` |  |  |
| `generated_at` | `datetime` |  |  |
| `source_sha256` | `str` |  |  |
| `files` | `dict[str, str]` |  |  |

## Class `ExportReport`

Report of a bundle export operation (AC22).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `bundle_dir` | `Path` |  |  |
| `zip_path` | `Path \| None` | `None` |  |
| `procedures` | `int` | `0` |  |
| `steps` | `int` | `0` |  |
| `figures` | `int` | `0` |  |
| `figures_missing` | `list[str]` |  |  |
| `tips` | `int` | `0` |  |
| `bytes` | `int` | `0` |  |
| `files` | `dict[str, str]` |  |  |

## Alias `ManualCard`

Re-exported from [`parrot.knowledge.manuals.models.ManualCard`](API-Reference-parrot.knowledge.manuals.models).

## Alias `Tip`

Re-exported from [`parrot.knowledge.manuals.models.Tip`](API-Reference-parrot.knowledge.manuals.models).

## Function `export_bundle`

Write <manual_id>-<revision>.bundle/{manifest,procedures,captions,videos}.json + figures/<media_id>.png.

`export_bundle(card: ManualCard, *, file_manager: Any, out_dir: Path, include_tips: bool = True, zip_bundle: bool = True, tips: Sequence[Tip] = (), now: Callable[[], datetime] = lambda: datetime.now(timezone.utc)) -> ExportReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ManualCard` |  | The manual card to export. |
| `file_manager` | `Any` |  | FileManagerInterface instance for downloading figures. |
| `out_dir` | `Path` |  | Output directory for the bundle. |
| `include_tips` | `bool` | `True` | Whether to include tips in the export. |
| `zip_bundle` | `bool` | `True` | Whether to create a .zip bundle. |
| `tips` | `Sequence[Tip]` | `()` | All tips to consider (used if include_tips=True). |
| `now` | `Callable[[], datetime]` | `lambda: datetime.now(timezone.utc)` | Clock function for generated_at (default: UTC now). |

Returns: `ExportReport` — ExportReport with bundle path, zip path, and counters.

## Attribute `logger`

## Function `render_procedures`

Pure, sorted rendering of procedures/steps/applicability/hazards/prerequisites/media roles/active tips; no URLs.

`render_procedures(card: ManualCard, tips: Sequence[Tip]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ManualCard` |  | The manual card to render. |
| `tips` | `Sequence[Tip]` |  | All tips to consider (active, non-orphaned tips attached to steps are included). |

Returns: `dict[str, Any]` — A dict with manual_id, revision, and procedures list (sorted by slug).
