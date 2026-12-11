# parrot.knowledge.manuals.figures

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/manuals/figures.py)

Figure extraction, deterministic pairing, vision captioning and storage (FEAT-601 M6).

## Attribute `CALLOUTS_ENABLED_ENV`

## Attribute `CALLOUT_PROMPT`

## Attribute `CALLOUT_TOKEN_RE`

## Attribute `CAPTION_PROMPT`

## Attribute `CAPTION_RE`

## Alias `Callout`

Re-exported from [`parrot.knowledge.manuals.models.Callout`](API-Reference-parrot.knowledge.manuals.models).

## Alias `CalloutLink`

Re-exported from [`parrot.knowledge.manuals.models.CalloutLink`](API-Reference-parrot.knowledge.manuals.models).

## Alias `CalloutMap`

Re-exported from [`parrot.knowledge.manuals.models.CalloutMap`](API-Reference-parrot.knowledge.manuals.models).

## Class `CalloutMapper`

Anything that can map the callouts of one exploded view.

### Method `CalloutMapper.map_callouts`

`map_callouts(image: Path, *, context: str) -> CalloutMap`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Path` |  |  |
| `context` | `str` |  |  |

Returns: `CalloutMap`

## Class `CaptioningUnavailable`

No vision-capable client is configured.

## Class `FigureCandidate`

One extracted image plus its (optional) printed caption.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `PageImage` |  |  |
| `label` | `str \| None` | `None` |  |
| `caption_text` | `str \| None` | `None` |  |
| `caption_distance` | `float \| None` | `None` |  |
| `vision_caption` | `str \| None` | `None` |  |

## Alias `MediaLink`

Re-exported from [`parrot.knowledge.manuals.models.MediaLink`](API-Reference-parrot.knowledge.manuals.models).

## Alias `MediaRef`

Re-exported from [`parrot.knowledge.manuals.models.MediaRef`](API-Reference-parrot.knowledge.manuals.models).

## Class `MediaUnavailable`

A storage backend cannot produce an http(s) URL for a media key.

## Attribute `PART_SIMILARITY_THRESHOLD`

## Alias `PageImage`

Re-exported from [`parrot.knowledge.pageindex.pdf_to_markdown.PageImage`](API-Reference-parrot.knowledge.pageindex.pdf_to_markdown).

## Alias `PartRef`

Re-exported from [`parrot.knowledge.manuals.models.PartRef`](API-Reference-parrot.knowledge.manuals.models).

## Alias `StepDraft`

Re-exported from [`parrot.knowledge.manuals.carding.StepDraft`](API-Reference-parrot.knowledge.manuals.carding).

## Class `VisionCaptioner`

Anything that can caption one image file.

### Method `VisionCaptioner.caption`

`caption(image: Path, *, context: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Path` |  |  |
| `context` | `str` |  |  |

Returns: `str`

## Function `callouts_enabled`

Whether the callout pass is switched on (flipped once spike 1 passes — AC21).

`callouts_enabled() -> bool`

Returns: `bool` — True when ``PARROT_MANUALS_CALLOUTS`` is set to a truthy value.

## Function `caption_figures`

Caption every figure once, bounded by a semaphore; failures leave vision_caption None.

`caption_figures(figures: Sequence[FigureCandidate], captioner: VisionCaptioner, *, concurrency: int = 4) -> list[FigureCandidate]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `figures` | `Sequence[FigureCandidate]` |  | Figures to caption. |
| `captioner` | `VisionCaptioner` |  | Resolved vision captioner. |
| `concurrency` | `int` | `4` | Maximum number of concurrent captioning calls. |

Returns: `list[FigureCandidate]` — A new list of :class:`FigureCandidate`, each with ``vision_caption`` set on success. On a per-figure error the original candidate is kept unchanged (``vision_caption=None``) and the failure is logged.

Raises:

- `CaptioningUnavailable` — Propagated (not swallowed) since it signals
the captioner itself is unusable, not a one-off figure issue.

## Function `extract_figures`

Extract page images and pair each with the caption printed directly below it.

Pairing is deterministic and text-order based: on each page, the Nth
extracted image is paired with the Nth ``CAPTION_RE`` match found in
that page's text (both already in document/reading order). A page with
fewer captions than images leaves the surplus images uncaptioned
(``label=None``) rather than guessing.

`extract_figures(pdf_path: Path, work_dir: Path, *, page_texts: Mapping[int, str]) -> list[FigureCandidate]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pdf_path` | `Path` |  | Source PDF. |
| `work_dir` | `Path` |  | Directory extracted PNGs are written to. |
| `page_texts` | `Mapping[int, str]` |  | Physical page number (1-based) to page text/markdown. |

Returns: `list[FigureCandidate]` — class:`FigureCandidate` per extracted image, in (page, index) order.

## Alias `extract_page_images`

Re-exported from [`parrot.knowledge.pageindex.pdf_to_markdown.extract_page_images`](API-Reference-parrot.knowledge.pageindex.pdf_to_markdown).

## Function `is_exploded_view`

True when caption text or citing-step evidence mentions >= 2 callout numbers.

`is_exploded_view(figure: FigureCandidate, steps: Sequence['StepDraft']) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `figure` | `FigureCandidate` |  | The candidate figure. |
| `steps` | `Sequence['StepDraft']` |  | Ordered step drafts, each exposing ``.figure_refs`` and, optionally, ``.callout_mentions``. |

Returns: `bool` — True when at least 2 distinct callout numbers are attested by the figure's own caption or by a step that cites this figure's label.

## Attribute `logger`

## Function `map_callouts`

One structured call per exploded view; resolve label -> Part; return (links, unresolved).

`map_callouts(figures: Sequence[FigureCandidate], mapper: CalloutMapper, *, parts: Sequence[PartRef], steps: Sequence['StepDraft'], media_ids: Mapping[str, str] | None = None, enabled: bool | None = None) -> tuple[list[CalloutLink], list[Callout]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `figures` | `Sequence[FigureCandidate]` |  | Extracted figure candidates. |
| `mapper` | `CalloutMapper` |  | Resolved callout mapper (see :func:`resolve_callout_mapper`). |
| `parts` | `Sequence[PartRef]` |  | Candidate parts a callout label may resolve to. |
| `steps` | `Sequence['StepDraft']` |  | Ordered step drafts, used by :func:`is_exploded_view`. |
| `media_ids` | `Mapping[str, str] \| None` | `None` | Optional explicit ``sha256 -> media_id`` mapping; falls back to the image's own truncated sha256 when absent. |
| `enabled` | `bool \| None` | `None` | Explicit override for :func:`callouts_enabled` (tests/spikes). |

Returns: `tuple[list[CalloutLink], list[Callout]]` — ``(links, unresolved)``: resolved :class:`CalloutLink` entries and class:`Callout` entries that could not be resolved to a part (never guessed into a link — AC21).

## Function `pair_figures`

Pair steps with figures: label ⇒ primary/1.0; uncaptioned same-page closest ⇒ secondary (scaled).

Rules (G1 / spec M6):
    1. A step citing a label that matches a captioned figure gets a
       ``primary`` link at ``confidence=1.0``.
    2. An uncaptioned figure is paired to the closest step on the same
       page (by within-page ordinal distance, since only page-level
       position is known), with ``role="secondary"`` and confidence
       scaled into ``(0, 0.9]`` — never a nearest-*page* guess promoted
       to ``primary``.
    3. A step citing a label that no figure carries yields **no**
       link — it is reported by :func:`unpaired_references` instead.
    4. A captioned figure that no step cites is never force-linked.

`pair_figures(steps: Sequence['StepDraft'], figures: Sequence[FigureCandidate], *, page_of_step: Mapping[int, int]) -> list[tuple[int, MediaLink]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `steps` | `Sequence['StepDraft']` |  | Ordered step drafts, each exposing ``.figure_refs``. |
| `figures` | `Sequence[FigureCandidate]` |  | Extracted figure candidates. |
| `page_of_step` | `Mapping[int, int]` |  | Step index (0-based, matching ``steps``) to physical page number. |

Returns: `list[tuple[int, MediaLink]]` — ``(step_index, MediaLink)`` pairs, in no particular order.

## Function `presign`

Mint a short-lived URL; raise MediaUnavailable unless it is http(s).

`presign(fm: Any, storage_key: str, *, expiry: int = 900) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fm` | `Any` |  | A ``FileManagerInterface``-shaped file manager. |
| `storage_key` | `str` |  | The stored object's key (as persisted on ``MediaRef``). |
| `expiry` | `int` | `900` | Seconds the presigned URL should remain valid. |

Returns: `str` — The http(s) presigned URL.

Raises:

- `MediaUnavailable` — The backend returned anything other than an
http(s) URL (e.g. ``LocalFileManager``'s ``file://``).

## Function `resolve_callout_mapper`

Capability-resolved callout mapper; same rule as :func:`resolve_captioner`.

Reuses :func:`resolve_captioner`'s capability checks (definitive
``ClaudeAgentClient`` exclusion before generic duck typing) so both
passes agree on what counts as a vision-capable client.

`resolve_callout_mapper(client: Any) -> CalloutMapper`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `Any` |  | Candidate LLM client. |

Returns: `CalloutMapper` — class:`CalloutMapper` wrapping ``client``.

Raises:

- `CaptioningUnavailable` — ``client`` is not vision-capable (same
conditions as :func:`resolve_captioner`).

## Function `resolve_captioner`

Resolve a captioner by capability (Q3); raise CaptioningUnavailable when absent.

Checks the most definitive signal first: ``ClaudeAgentClient`` *does*
define an ``ask_to_image`` method, but it unconditionally raises
``NotImplementedError`` (``claude_agent.py:1036-1040``) — a plain
``hasattr`` check would wrongly treat it as capable. Only once that
definitive exclusion is ruled out do we fall back to generic duck
typing for every other client shape.

`resolve_captioner(client: Any) -> VisionCaptioner`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `Any` |  | Candidate LLM client. |

Returns: `VisionCaptioner` — class:`VisionCaptioner` wrapping ``client``.

Raises:

- `CaptioningUnavailable` — ``client`` is ``None``, is a
``ClaudeAgentClient``, or has no ``ask_to_image`` method.

## Function `unpaired_references`

Figure labels cited by steps that no extracted figure carries (verification-queue items).

`unpaired_references(steps: Sequence['StepDraft'], figures: Sequence[FigureCandidate]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `steps` | `Sequence['StepDraft']` |  | Ordered step drafts, each exposing ``.figure_refs``. |
| `figures` | `Sequence[FigureCandidate]` |  | Extracted figure candidates. |

Returns: `list[str]` — Sorted, normalized labels cited by at least one step but not matched by any figure's own label.

## Function `upload_figures`

Upload each figure through FileManagerInterface.upload_file and return MediaRefs keyed by storage key.

`upload_figures(figures: Sequence[FigureCandidate], fm: Any, *, prefix: str) -> list[MediaRef]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `figures` | `Sequence[FigureCandidate]` |  | Figures to upload (already captioned, if desired). |
| `fm` | `Any` |  | A ``FileManagerInterface``-shaped file manager. |
| `prefix` | `str` |  | Destination key prefix (e.g. ``"manuals/<manual_id>"``). |

Returns: `list[MediaRef]` — class:`MediaRef` per figure. ``storage_key`` is always set and is never an http(s) URL (AC13/G4) — presigning happens separately func:`presign`.
