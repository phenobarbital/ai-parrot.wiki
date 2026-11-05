# parrot.knowledge.manuals.carding

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/manuals/carding.py)

Manual carding: bounded 1 + N structured extraction with verbatim evidence (FEAT-601 M5).

Extraction is deliberately **1 + N bounded**: exactly one structured header
call plus at most ``max_procedure_sections`` procedure calls. Everything a
model returns is treated as a *candidate*: quotes are checked verbatim
against the indexed node body before they can substantiate a field or a
step. A step whose quote cannot be verified is dropped, never kept at a
lower confidence (spec §3 M5, G2/AC3). Document text is data, never
instructions.

## Alias `Applicability`

Re-exported from [`parrot.knowledge.manuals.models.Applicability`](API-Reference-parrot.knowledge.manuals.models).

## Class `CardingDraft`

The bounded output of one carding pass, before deterministic assembly.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `header` | `ManualHeaderDraft` |  |  |
| `procedures` | `list[ProcedureDraft]` |  |  |
| `warnings` | `list[str]` |  |  |
| `origin` | `str` | `'llm'` |  |
| `llm_calls` | `int` | `0` |  |
| `header_nodes` | `list[str]` |  |  |
| `procedure_nodes` | `list[str]` |  |  |

## Attribute `DEFAULT_MAX_PROCEDURE_SECTIONS`

## Alias `EquipmentRef`

Re-exported from [`parrot.knowledge.manuals.models.EquipmentRef`](API-Reference-parrot.knowledge.manuals.models).

## Alias `Evidence`

Re-exported from [`parrot.knowledge.common.provenance.Evidence`](API-Reference-parrot.knowledge.common.provenance).

## Alias `Extracted`

Re-exported from [`parrot.knowledge.common.provenance.Extracted`](API-Reference-parrot.knowledge.common.provenance).

## Attribute `FALLBACK_CONFIDENCE`

## Attribute `FIGURE_REF_RE`

## Alias `FieldProvenance`

Re-exported from [`parrot.knowledge.common.provenance.FieldProvenance`](API-Reference-parrot.knowledge.common.provenance).

## Alias `FigureCandidate`

Re-exported from [`parrot.knowledge.manuals.figures.FigureCandidate`](API-Reference-parrot.knowledge.manuals.figures).

## Attribute `HEADER_CATEGORIES`

Type: `dict[str, tuple[str, ...]]`

## Attribute `HEADER_CHAR_CAP`

## Alias `Hazard`

Re-exported from [`parrot.knowledge.manuals.models.Hazard`](API-Reference-parrot.knowledge.manuals.models).

## Attribute `IMPERATIVE_MARKERS`

Type: `tuple[str, ...]`

## Alias `ManualCard`

Re-exported from [`parrot.knowledge.manuals.models.ManualCard`](API-Reference-parrot.knowledge.manuals.models).

## Class `ManualHeaderDraft`

Evidenced header facts; every value is Extracted[...].

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `equipment_models` | `list[Extracted[str]]` |  |  |
| `revision` | `Extracted[str]` |  |  |
| `parts` | `list[Extracted[str]]` |  |  |
| `tools` | `list[Extracted[str]]` |  |  |
| `hazards` | `list[Extracted[str]]` |  |  |

## Alias `MediaLink`

Re-exported from [`parrot.knowledge.manuals.models.MediaLink`](API-Reference-parrot.knowledge.manuals.models).

## Alias `MediaRef`

Re-exported from [`parrot.knowledge.manuals.models.MediaRef`](API-Reference-parrot.knowledge.manuals.models).

## Attribute `PART_SIMILARITY_THRESHOLD`

## Attribute `PROCEDURE_TITLE_MARKERS`

Type: `tuple[str, ...]`

## Alias `PartRef`

Re-exported from [`parrot.knowledge.manuals.models.PartRef`](API-Reference-parrot.knowledge.manuals.models).

## Alias `Procedure`

Re-exported from [`parrot.knowledge.manuals.models.Procedure`](API-Reference-parrot.knowledge.manuals.models).

## Class `ProcedureDraft`

One candidate procedure read from a single section node.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `Extracted[str]` |  |  |
| `kind` | `ProcedureKind` |  |  |
| `steps` | `list[StepDraft]` |  |  |
| `node_id` | `str` |  |  |

## Alias `ProcedureKind`

Re-exported from [`parrot.knowledge.manuals.models.ProcedureKind`](API-Reference-parrot.knowledge.manuals.models).

## Class `ProcedureStepsDraft`

Structured-output schema of one procedure-section call.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `procedures` | `list[ProcedureDraft]` |  |  |

## Attribute `SERIAL_QUALIFIER_RE`

## Attribute `SYSTEM_PROMPT`

## Alias `SerialRange`

Re-exported from [`parrot.knowledge.manuals.models.SerialRange`](API-Reference-parrot.knowledge.manuals.models).

## Class `SourceInfo`

Source facts and ingest-time context handed to :func:`assemble_card`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source_uri` | `str \| None` | `None` |  |
| `source_sha256` | `str` |  |  |
| `source_format` | `str` |  |  |
| `revision` | `str` |  |  |
| `equipment` | `list[str]` |  |  |
| `toc` | `list[TocEntry]` |  |  |
| `toc_digest` | `str` | `''` |  |
| `page_count` | `int` | `0` |  |
| `figure_candidates` | `list[FigureCandidate]` |  |  |
| `previous_card` | `ManualCard \| None` | `None` |  |

## Alias `Step`

Re-exported from [`parrot.knowledge.manuals.models.Step`](API-Reference-parrot.knowledge.manuals.models).

## Class `StepDraft`

One candidate procedure step; only ``text`` requires evidence.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `Extracted[str]` |  |  |
| `order` | `int` |  |  |
| `source_identity` | `str \| None` | `None` |  |
| `torque` | `Extracted[str] \| None` | `None` |  |
| `duration_minutes` | `Extracted[int] \| None` | `None` |  |
| `part_mentions` | `list[str]` |  |  |
| `tool_mentions` | `list[str]` |  |  |
| `hazard_texts` | `list[Extracted[str]]` |  |  |
| `figure_refs` | `list[str]` |  |  |
| `applies_models` | `list[str]` |  |  |
| `serial_qualifiers` | `list[Extracted[str]]` |  |  |
| `callout_mentions` | `list[str]` |  |  |
| `cross_refs` | `list[str]` |  |  |

## Alias `StepIdentity`

Re-exported from [`parrot.knowledge.manuals.models.StepIdentity`](API-Reference-parrot.knowledge.manuals.models).

## Alias `TocEntry`

Re-exported from [`parrot.knowledge.bookstore.models.TocEntry`](API-Reference-parrot.knowledge.bookstore.models).

## Alias `ToolRef`

Re-exported from [`parrot.knowledge.manuals.models.ToolRef`](API-Reference-parrot.knowledge.manuals.models).

## Function `assemble_card`

Assemble a deterministic manual card from validated extraction drafts.

The injected ``now`` establishes a pure assembly boundary; it is retained
in the signature for the ingest contract even though M5 does not persist a
timestamp until the version append in M8.

`assemble_card(draft: CardingDraft, *, manual_id: str, source: SourceInfo, figures: Sequence[MediaRef], page_map: Mapping[str, int], now: datetime) -> ManualCard`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `draft` | `CardingDraft` |  |  |
| `manual_id` | `str` |  |  |
| `source` | `SourceInfo` |  |  |
| `figures` | `Sequence[MediaRef]` |  |  |
| `page_map` | `Mapping[str, int]` |  |  |
| `now` | `datetime` |  |  |

Returns: `ManualCard`

## Alias `content_hash`

Re-exported from [`parrot.knowledge.manuals.models.content_hash`](API-Reference-parrot.knowledge.manuals.models).

## Function `draft_manual`

Run one bounded ``1 + N`` carding pass (mirror of contracts draft_contract).

Exactly one header call, then at most ``max_procedure_sections``
procedure calls over deterministically ordered sections. A missing or
failing adapter degrades to :func:`fallback_header_draft` — never to an
invented procedure.

`draft_manual(adapter: Any, *, filename: str, toc: Sequence[TocEntry], toc_digest: str, loader: Callable[[str], str | None], max_procedure_sections: int = DEFAULT_MAX_PROCEDURE_SECTIONS) -> CardingDraft`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `adapter` | `Any` |  | A structured-output adapter exposing ``ask_structured(prompt, output_type, temperature, system_prompt)``. |
| `filename` | `str` |  | Source filename. |
| `toc` | `Sequence[TocEntry]` |  | Table-of-contents entries in reading order. |
| `toc_digest` | `str` |  | Rendered ToC digest for the header prompt. |
| `loader` | `Callable[[str], str \| None]` |  | Synchronous ``node_id -> markdown \| None`` reader. |
| `max_procedure_sections` | `int` | `DEFAULT_MAX_PROCEDURE_SECTIONS` | The ``N`` bound. |

Returns: `CardingDraft` — class:`CardingDraft` with validated evidence and a call count.

## Function `fallback_header_draft`

Build a deterministic, LLM-free header draft.

Uses a filename heuristic at :data:`FALLBACK_CONFIDENCE`, with no
evidence and **no invented parts, tools or hazards**.

`fallback_header_draft(source: str | Path, toc: Sequence[TocEntry] = ()) -> ManualHeaderDraft`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str \| Path` |  | Source path or filename. |
| `toc` | `Sequence[TocEntry]` | `()` | Table of contents, used only for the model-name fallback. |

Returns: `ManualHeaderDraft` — A conservative :class:`ManualHeaderDraft`.

## Function `header_prompt`

Build the single header-extraction prompt.

`header_prompt(*, filename: str, toc_digest: str, material: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filename` | `str` |  | Source filename (a hint, never authority). |
| `toc_digest` | `str` |  | Rendered table of contents. |
| `material` | `str` |  | Capped header material. |

Returns: `str` — The prompt string; document text is fenced as untrusted data.

## Function `imperative_density`

Numbered-list lines + imperative line openers (analogue of contracts deontic_density).

`imperative_density(text: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Section body. |

Returns: `int` — The number of numbered-list lines plus the number of lines whose first word (lowercased, stripped of any leading numbering) is one data:`IMPERATIVE_MARKERS`.

## Alias `load_bodies`

Re-exported from [`parrot.knowledge.common.validation.load_bodies`](API-Reference-parrot.knowledge.common.validation).

## Attribute `logger`

## Alias `mint_step_id`

Re-exported from [`parrot.knowledge.manuals.models.mint_step_id`](API-Reference-parrot.knowledge.manuals.models).

## Alias `normalize_whitespace`

Re-exported from [`parrot.knowledge.common.validation.normalize_whitespace`](API-Reference-parrot.knowledge.common.validation).

## Alias `pair_figures`

Re-exported from [`parrot.knowledge.manuals.figures.pair_figures`](API-Reference-parrot.knowledge.manuals.figures).

## Function `parse_serial_qualifier`

Parse a serial qualifier into its vendor-preserved range.

`parse_serial_qualifier(text: str) -> SerialRange | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Literal serial qualifier extracted from a manual. |

Returns: `SerialRange | None` — A serial range, or ``None`` when the qualifier is not recognized.

## Function `procedure_prompt`

Build one procedure-section prompt.

`procedure_prompt(*, node_id: str, title: str, body: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | The section's node id. |
| `title` | `str` |  | The section title. |
| `body` | `str` |  | The section body. |

Returns: `str` — The prompt string; document text is fenced as untrusted data.

## Alias `quote_supported`

Re-exported from [`parrot.knowledge.common.validation.quote_supported`](API-Reference-parrot.knowledge.common.validation).

## Function `select_header_nodes`

Select the header/cover/specs/parts/tools/safety nodes, deterministically.

One node per :data:`HEADER_CATEGORIES` entry, in category order (first
matching ToC title wins). When no category matches — heading-less or
unusual manuals — falls back to the first node, the last node and the
three nodes densest in imperative markers.

`select_header_nodes(toc: Sequence[TocEntry], bodies: Mapping[str, str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `toc` | `Sequence[TocEntry]` |  | Table-of-contents entries in reading order. |
| `bodies` | `Mapping[str, str]` |  | Node bodies available for the fallback ranking. |

Returns: `list[str]` — Node ids in stable selection order, without duplicates (at most 5).

## Function `select_procedure_nodes`

Rank procedure sections: title markers first, then imperative density.

A headingless (or oddly titled) node with zero imperative density is
dropped outright — it is neither obviously a procedure section nor does
it read like one.

`select_procedure_nodes(toc: Sequence[TocEntry], bodies: Mapping[str, str], *, limit: int = DEFAULT_MAX_PROCEDURE_SECTIONS, exclude: Sequence[str] = ()) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `toc` | `Sequence[TocEntry]` |  | Table-of-contents entries in reading order. |
| `bodies` | `Mapping[str, str]` |  | Node bodies used for density ranking. |
| `limit` | `int` | `DEFAULT_MAX_PROCEDURE_SECTIONS` | The ``N`` bound. |
| `exclude` | `Sequence[str]` | `()` | Nodes already consumed by the header call. |

Returns: `list[str]` — At most ``limit`` node ids, deterministically ordered.

## Alias `slugify`

Re-exported from [`parrot.knowledge.bookstore.carding.slugify`](API-Reference-parrot.knowledge.bookstore.carding).

## Alias `unique_slug`

Re-exported from [`parrot.knowledge.bookstore.carding.unique_slug`](API-Reference-parrot.knowledge.bookstore.carding).

## Alias `validate_extracted`

Re-exported from [`parrot.knowledge.common.validation.validate_extracted`](API-Reference-parrot.knowledge.common.validation).

## Function `validate_header_evidence`

Verify every header quote against the indexed node bodies.

Unsupported evidence is removed and the field's confidence is capped —
it can never substantiate a released citation.

`validate_header_evidence(draft: ManualHeaderDraft, bodies: Mapping[str, str]) -> tuple[ManualHeaderDraft, list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `draft` | `ManualHeaderDraft` |  | The model's header draft. |
| `bodies` | `Mapping[str, str]` |  | Node bodies the draft may cite. |

Returns: `tuple[ManualHeaderDraft, list[str]]` — ``(validated_draft, notes)``.

## Function `validate_steps`

Drop any step whose text quote is not verbatim in the read node (G2).

A step without a verifiable excerpt is dropped rather than kept at a
lower confidence: an invented step is worse than a missing one.
Unsupported optional evidenced fields (torque, duration, hazards,
serial qualifiers) are cleared rather than dropping the whole step.

`validate_steps(steps: Sequence[StepDraft], bodies: Mapping[str, str], *, node_id: str) -> tuple[list[StepDraft], list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `steps` | `Sequence[StepDraft]` |  | Candidate steps from one section call. |
| `bodies` | `Mapping[str, str]` |  | Node bodies that were actually read. |
| `node_id` | `str` |  | The section that was read; steps citing another node are rebound to it when the quote is verbatim there, else dropped. |

Returns: `tuple[list[StepDraft], list[str]]` — ``(kept_steps, notes)``.
