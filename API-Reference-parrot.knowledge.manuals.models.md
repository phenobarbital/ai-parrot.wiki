# parrot.knowledge.manuals.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/manuals/models.py)

Typed manual/procedure models — the data plane of FEAT-601 (spec §2, §3 M2).

## Alias `AnswerProvenance`

Re-exported from [`parrot.knowledge.common.provenance.AnswerProvenance`](API-Reference-parrot.knowledge.common.provenance).

## Class `Applicability`

Model qualifiers plus evidence-backed serial ranges; empty applies globally.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `models` | `list[str]` |  |  |
| `serial_ranges` | `list[SerialRange]` |  |  |
| `evidence` | `Optional[Evidence]` | `None` |  |

## Attribute `Applies`

## Class `Callout`

One numbered callout read off an exploded view (vision structured output, Q8).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  |  |
| `description` | `str` | `''` |  |
| `part_number` | `Optional[str]` | `None` |  |
| `bbox` | `Optional[tuple[float, float, float, float]]` | `None` |  |

## Class `CalloutLink`

Link a media callout to a canonical part.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `media_id` | `str` |  |  |
| `part_id` | `str` |  |  |
| `callout` | `str` |  |  |
| `confidence` | `float` |  |  |
| `origin` | `Literal['vision']` | `'vision'` |  |

## Class `CalloutMap`

Vision structured-output callouts for one exploded view.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `callouts` | `list[Callout]` |  |  |

## Attribute `CardOrigin`

## Class `EquipmentRef`

Equipment described by a manual card.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `equipment_id` | `str` |  |  |
| `model` | `str` |  |  |
| `family` | `Optional[str]` | `None` |  |
| `revision` | `Optional[str]` | `None` |  |
| `aliases` | `list[str]` |  |  |

## Alias `Evidence`

Re-exported from [`parrot.knowledge.common.provenance.Evidence`](API-Reference-parrot.knowledge.common.provenance).

## Alias `Extracted`

Re-exported from [`parrot.knowledge.common.provenance.Extracted`](API-Reference-parrot.knowledge.common.provenance).

## Alias `FieldProvenance`

Re-exported from [`parrot.knowledge.common.provenance.FieldProvenance`](API-Reference-parrot.knowledge.common.provenance).

## Class `Hazard`

One safety hazard associated with a procedure step.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `hazard_id` | `str` |  |  |
| `severity` | `HazardSeverity` |  |  |
| `text` | `Extracted[str]` |  |  |
| `applies_to` | `list[str]` |  |  |

## Attribute `HazardSeverity`

## Class `HazardView`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `hazard_id` | `str` |  |  |
| `severity` | `HazardSeverity` |  |  |
| `text` | `str` |  |  |
| `step_ids` | `list[str]` |  |  |

## Alias `MAX_QUOTE_CHARS`

Re-exported from [`parrot.knowledge.common.provenance.MAX_QUOTE_CHARS`](API-Reference-parrot.knowledge.common.provenance).

## Class `ManualCard`

The durable card for exactly one PageIndex manual document.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |
| `equipment` | `list[EquipmentRef]` |  |  |
| `revision` | `str` |  |  |
| `source_uri` | `Optional[str]` | `None` |  |
| `source_sha256` | `str` | `''` |  |
| `source_format` | `SourceFormat` | `'pdf'` |  |
| `toc` | `list[TocEntry]` |  |  |
| `toc_digest` | `str` | `''` |  |
| `page_count` | `int` | `0` |  |
| `procedures` | `list[Procedure]` |  |  |
| `global_parts` | `list[PartRef]` |  |  |
| `global_tools` | `list[ToolRef]` |  |  |
| `global_hazards` | `list[Hazard]` |  |  |
| `figures` | `list[MediaRef]` |  |  |
| `field_provenance` | `dict[str, FieldProvenance]` |  |  |
| `verification` | `VerificationState` | `'extracted'` |  |
| `versions` | `list[ManualVersion]` |  |  |
| `card_origin` | `CardOrigin` | `'llm'` |  |

## Class `ManualVersion`

One bitemporal manual-card revision.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `n` | `int` |  |  |
| `revision` | `str` |  |  |
| `valid_from` | `Optional[date]` | `None` |  |
| `valid_to` | `Optional[date]` | `None` |  |
| `source_sha256` | `str` | `''` |  |
| `card_snapshot` | `dict[str, Any]` |  |  |
| `recorded_at` | `Optional[datetime]` | `None` |  |
| `evidence_ref` | `Optional[str]` | `None` |  |

### Method `ManualVersion.in_force`

Return whether the revision is in force at ``as_of``.

`in_force(as_of: date) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `as_of` | `date` |  |  |

Returns: `bool`

## Attribute `MediaKind`

## Class `MediaLink`

Attach media to a step with its presentation role.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `media_id` | `str` |  |  |
| `role` | `MediaRole` |  |  |
| `confidence` | `float` |  |  |
| `origin` | `Literal['manual', 'llm']` | `'manual'` |  |

## Class `MediaRef`

A figure, photo or video segment — a reference, never a stored URL (G4).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `media_id` | `str` |  |  |
| `kind` | `MediaKind` |  |  |
| `storage_key` | `Optional[str]` | `None` |  |
| `uri` | `Optional[str]` | `None` |  |
| `page` | `Optional[int]` | `None` |  |
| `bbox` | `Optional[tuple[float, float, float, float]]` | `None` |  |
| `sha256` | `Optional[str]` | `None` |  |
| `caption` | `Optional[str]` | `None` |  |
| `label` | `Optional[str]` | `None` |  |
| `t_start` | `Optional[float]` | `None` |  |
| `t_end` | `Optional[float]` | `None` |  |
| `origin` | `TipOrigin` | `'manual'` |  |
| `callouts` | `list[CalloutLink]` |  |  |
| `unresolved_callouts` | `list[Callout]` |  |  |

## Attribute `MediaRole`

## Class `MediaView`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `media_id` | `str` |  |  |
| `kind` | `MediaKind` |  |  |
| `role` | `MediaRole` |  |  |
| `step_id` | `Optional[str]` | `None` |  |
| `caption` | `Optional[str]` | `None` |  |
| `label` | `Optional[str]` | `None` |  |
| `page` | `Optional[int]` | `None` |  |
| `t_start` | `Optional[float]` | `None` |  |
| `t_end` | `Optional[float]` | `None` |  |

## Class `PartRef`

One part referenced by a procedure step.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `part_id` | `str` |  |  |
| `part_number` | `Optional[str]` | `None` |  |
| `name` | `Extracted[str]` |  |  |
| `quantity` | `Optional[int]` | `None` |  |
| `resolved` | `bool` | `False` |  |

## Class `Prerequisites`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `parts` | `list[PartRef]` |  |  |
| `tools` | `list[ToolRef]` |  |  |
| `hazards` | `list[HazardView]` |  |  |

## Class `Procedure`

One procedure embedded in a manual card.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `procedure_id` | `str` |  |  |
| `slug` | `str` |  |  |
| `kind` | `ProcedureKind` |  |  |
| `title` | `Extracted[str]` |  |  |
| `steps` | `list[Step]` |  |  |
| `estimated_minutes` | `Optional[int]` | `None` |  |
| `skill_level` | `Optional[str]` | `None` |  |
| `active` | `bool` | `True` |  |
| `verification` | `VerificationState` | `'extracted'` |  |
| `versions` | `list[ManualVersion]` |  |  |
| `supersedes` | `Optional[str]` | `None` |  |

## Class `ProcedureAnswer`

The single channel-agnostic answer shape (spec §2). ``answer`` is the only model-authored field.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `answer_kind` | `ProcedureAnswerKind` |  |  |
| `answer` | `str` | `''` |  |
| `procedure` | `Optional[ProcedureView]` | `None` |  |
| `steps` | `list[StepView]` |  |  |
| `prerequisites` | `Optional[Prerequisites]` | `None` |  |
| `hazards` | `list[HazardView]` |  |  |
| `media` | `list[MediaView]` |  |  |
| `tips` | `list[TipView]` |  |  |
| `citations` | `list[ProcedureCitation]` |  |  |
| `provenance` | `AnswerProvenance` | `'extracted'` |  |
| `pattern` | `Optional[str]` | `None` |  |
| `reason` | `Optional[str]` | `None` |  |
| `manual_revision` | `Optional[str]` | `None` |  |

## Attribute `ProcedureAnswerKind`

## Class `ProcedureCitation`

One released evidence pointer pinned to an immutable manual version (mirrors contracts Citation :701-737).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |
| `node_id` | `str` |  |  |
| `quote` | `str` |  |  |
| `page` | `Optional[int]` | `None` |  |
| `verification` | `VerificationState` | `'extracted'` |  |
| `version_n` | `int` | `1` |  |
| `source_sha256` | `str` | `''` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `key` | `tuple[str, str]` | The ``(manual_id, node_id)`` pair. |

## Attribute `ProcedureKind`

## Class `ProcedureRef`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `procedure_id` | `str` |  |  |
| `manual_id` | `str` |  |  |
| `slug` | `str` |  |  |
| `title` | `str` |  |  |
| `equipment_id` | `Optional[str]` | `None` |  |

## Class `ProcedureView`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `procedure_id` | `str` |  |  |
| `manual_id` | `str` |  |  |
| `title` | `str` |  |  |
| `kind` | `ProcedureKind` |  |  |
| `estimated_minutes` | `Optional[int]` | `None` |  |
| `skill_level` | `Optional[str]` | `None` |  |
| `verification` | `VerificationState` | `'extracted'` |  |

## Class `SerialRange`

One vendor-preserved serial interval.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `start` | `Optional[str]` | `None` |  |
| `end` | `Optional[str]` | `None` |  |
| `format` | `str` |  |  |

## Attribute `SourceFormat`

## Class `Step`

One evidenced, immutably identified procedure step.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `identity` | `StepIdentity` |  |  |
| `order` | `int` |  |  |
| `text` | `Extracted[str]` |  |  |
| `torque` | `Optional[Extracted[str]]` | `None` |  |
| `duration_minutes` | `Optional[Extracted[int]]` | `None` |  |
| `applicability` | `Applicability` |  |  |
| `figure_refs` | `list[str]` |  |  |
| `parts` | `list[PartRef]` |  |  |
| `tools` | `list[ToolRef]` |  |  |
| `hazards` | `list[Hazard]` |  |  |
| `media` | `list[MediaLink]` |  |  |
| `cross_refs` | `list[str]` |  |  |

## Class `StepIdentity`

Immutable identity of a step, independent of display order (R1).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `step_id` | `str` |  |  |
| `source_identity` | `Optional[str]` | `None` |  |
| `content_hash` | `str` |  |  |

## Class `StepView`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `step_id` | `str` |  |  |
| `order` | `int` |  |  |
| `text` | `str` |  |  |
| `torque` | `Optional[str]` | `None` |  |
| `duration_minutes` | `Optional[int]` | `None` |  |
| `applicability` | `Literal['yes', 'unknown']` | `'yes'` |  |
| `applicability_note` | `Optional[str]` | `None` |  |
| `part_ids` | `list[str]` |  |  |
| `tool_ids` | `list[str]` |  |  |
| `hazard_ids` | `list[str]` |  |  |
| `media_ids` | `list[str]` |  |  |

## Class `Tip`

A technician or manual tip tied to a source revision.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tip_id` | `str` |  |  |
| `text` | `str` |  |  |
| `origin` | `TipOrigin` | `'technician'` |  |
| `author_employee_id` | `Optional[str]` | `None` |  |
| `created_at` | `datetime` |  |  |
| `active` | `bool` | `True` |  |
| `orphaned` | `bool` | `False` |  |
| `source_revision` | `str` |  |  |
| `attached_step_id` | `Optional[str]` | `None` |  |
| `history` | `list[dict[str, Any]]` |  |  |

## Attribute `TipOrigin`

## Class `TipView`

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tip_id` | `str` |  |  |
| `step_id` | `str` |  |  |
| `text` | `str` |  |  |
| `author_employee_id` | `Optional[str]` | `None` |  |
| `created_at` | `Optional[datetime]` | `None` |  |

## Alias `TocEntry`

Re-exported from [`parrot.knowledge.bookstore.models.TocEntry`](API-Reference-parrot.knowledge.bookstore.models).

## Class `ToolRef`

One tool referenced by a procedure step.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_id` | `str` |  |  |
| `name` | `Extracted[str]` |  |  |
| `spec` | `Optional[str]` | `None` |  |

## Alias `VerificationState`

Re-exported from [`parrot.knowledge.common.provenance.VerificationState`](API-Reference-parrot.knowledge.common.provenance).

## Function `applies`

Return the deterministic applicability decision for an equipment context.

`applies(step: 'Step', *, model: Optional[str], serial: Optional[str]) -> Applies`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step` | `'Step'` |  |  |
| `model` | `Optional[str]` |  |  |
| `serial` | `Optional[str]` |  |  |

Returns: `Applies`

## Function `content_hash`

Return an equality-only hash for normalized step content and qualifiers.

`content_hash(text: str, *, torque: Optional[str] = None, duration_minutes: Optional[int] = None, applies_to: Sequence[str] = ()) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `torque` | `Optional[str]` | `None` |  |
| `duration_minutes` | `Optional[int]` | `None` |  |
| `applies_to` | `Sequence[str]` | `()` |  |

Returns: `str`

## Function `derive_provenance`

Same rule as contracts/models.py:800-818.

`derive_provenance(citations: Sequence[ProcedureCitation]) -> AnswerProvenance`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `citations` | `Sequence[ProcedureCitation]` |  |  |

Returns: `AnswerProvenance`

## Function `manual_snapshot_payload`

Return a JSON-mode card payload without its recursive versions list.

`manual_snapshot_payload(card: ManualCard) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ManualCard` |  |  |

Returns: `dict[str, Any]`

## Function `mint_step_id`

Return a minted, Arango-safe step id independent of display order.

`mint_step_id(manual_id: str, procedure_slug: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manual_id` | `str` |  |  |
| `procedure_slug` | `str` |  |  |

Returns: `str`

## Function `normalize_serial`

Return a comparison key after enforcing the vendor format's shape.

`normalize_serial(value: str, *, format: str) -> tuple[int, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `str` |  |  |
| `format` | `str` |  |  |

Returns: `tuple[int, ...]`
