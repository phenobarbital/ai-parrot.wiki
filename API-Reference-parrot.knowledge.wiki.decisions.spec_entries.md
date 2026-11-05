# parrot.knowledge.wiki.decisions.spec_entries

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/spec_entries.py)

Spec ``## Decisions`` block parser (FEAT-784 Module 2).

Multi-entry, never-raising parser for the structured decision block a spec (or a seed ADR's
``## Decision Metadata``) declares. Identity is ``adr:spec:<document_id>#<entry_id>``.

## Class `ConflictWaiver`

An approved waiver bound to one finding and its exact participants.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `finding_fingerprint` | `str` |  |
| `participants` | `list[DecisionRef]` |  |
| `actor` | `str` |  |
| `reason` | `str` |  |
| `approval_ref` | `str` |  |

## Attribute `DECISIONS_HEADING`

## Alias `DecisionDiagnostic`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionDiagnostic`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRecord`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRecord`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRef`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRef`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionTarget`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionTarget`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Attribute `SEED_HEADING`

## Alias `SPEC_BLOCK_INVALID_YAML`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SPEC_BLOCK_INVALID_YAML`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `SPEC_BLOCK_MISSING`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SPEC_BLOCK_MISSING`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `SPEC_DANGLING_REF`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SPEC_DANGLING_REF`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `SPEC_DUPLICATE_ENTRY_ID`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SPEC_DUPLICATE_ENTRY_ID`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `SPEC_EMPTY_ABOUT`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SPEC_EMPTY_ABOUT`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `SPEC_EMPTY_TARGETS`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SPEC_EMPTY_TARGETS`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `SPEC_INVALID_ID`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SPEC_INVALID_ID`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `SPEC_UNKNOWN_FIELD`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SPEC_UNKNOWN_FIELD`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Class `SpecDecisionEntry`

One authored decision entry.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `str` |  |
| `statement` | `str` |  |
| `relation` | `Literal['constrains', 'forbids', 'requires']` |  |
| `about` | `list[str]` |  |
| `targets` | `list[str]` |  |
| `revision` | `int` |  |
| `previous_revision` | `int \| None` |  |
| `contradicts` | `list[DecisionRef]` |  |
| `supersedes` | `list[DecisionRef]` |  |
| `rationale` | `str` |  |
| `rejected_alternatives` | `list[str]` |  |

## Class `SpecDecisionsBlock`

The versioned block.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `schema_version` | `Literal[1]` |  |
| `document_id` | `str` |  |
| `entries` | `list[SpecDecisionEntry]` |  |

## Attribute `WAIVERS_HEADING`

## Function `canonical_block_bytes`

Return deterministic JSON used by approvals and digests.

`canonical_block_bytes(block: SpecDecisionsBlock) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `block` | `SpecDecisionsBlock` |  |  |

Returns: `bytes`

## Function `entries_to_records`

Map entries to accepted, active schema-2 decision records.

`entries_to_records(block: SpecDecisionsBlock, *, source_path: str, batch_id: str | None) -> list[DecisionRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `block` | `SpecDecisionsBlock` |  |  |
| `source_path` | `str` |  |  |
| `batch_id` | `str \| None` |  |  |

Returns: `list[DecisionRecord]`

## Function `extract_block`

Return ``(yaml_source, start_line, end_line)`` of a fenced YAML block under ``heading``.

Lines are 1-based and refer to the YAML body (fences excluded); ``(None, 0, 0)`` is returned when
the heading or its fenced block is absent. The search stops at the next ``## `` heading.

`extract_block(text: str, heading: str) -> tuple[str | None, int, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `heading` | `str` |  |  |

Returns: `tuple[str | None, int, int]`

## Function `parse_spec_decisions`

Parse and validate a decisions block and optional waivers without raising.

``heading`` is ``DECISIONS_HEADING`` for specs and ``SEED_HEADING`` for seed ADRs. A missing block
yields ``(None, [], [SPEC_BLOCK_MISSING])``; callers determine whether it is required.

`parse_spec_decisions(text: str, *, source_path: str, heading: str = DECISIONS_HEADING) -> tuple[SpecDecisionsBlock | None, list[ConflictWaiver], list[DecisionDiagnostic]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `source_path` | `str` |  |  |
| `heading` | `str` | `DECISIONS_HEADING` |  |

Returns: `tuple[SpecDecisionsBlock | None, list[ConflictWaiver], list[DecisionDiagnostic]]`

## Alias `spec_decision_id`

Re-exported from [`parrot.knowledge.wiki.decisions.codec.spec_decision_id`](API-Reference-parrot.knowledge.wiki.decisions.codec).
