# parrot.knowledge.wiki.decisions.parser

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/parser.py)

Bounded ADR Markdown subset parser (FEAT-578 Module 3).

Accepts UTF-8 Markdown with ATX headings and an optional flat frontmatter
block carrying only ``id``, ``title``, ``status`` and ``supersedes``. Nested
YAML is unsupported by design — the parser reads scalars with a regex and
never evaluates the document (spec §2).

Every returned record is ``origin='documented'``. Inferred candidates are
produced elsewhere (``decisions/generation.py``).

## Alias `ADR_PARSE_FAILED`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_PARSE_FAILED`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Attribute `ADR_REFERENCE_RE`

## Alias `ADR_STATUS_CONFLICT`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_STATUS_CONFLICT`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionDiagnostic`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionDiagnostic`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionLink`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionLink`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRecord`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRecord`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `EvidenceRef`

Re-exported from [`parrot.knowledge.wiki.decisions.models.EvidenceRef`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Attribute `FILENAME_ID_RE`

## Attribute `FRONTMATTER_KEYS`

## Attribute `KNOWN_STATUSES`

## Attribute `SECTION_NAMES`

## Alias `documented_decision_id`

Re-exported from [`parrot.knowledge.wiki.decisions.codec.documented_decision_id`](API-Reference-parrot.knowledge.wiki.decisions.codec).

## Function `normalize_adr_alias`

Return the first canonical alias, honoring only configured prefixes.

`normalize_adr_alias(text: str, known_prefixes: frozenset[str] | None = None) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `known_prefixes` | `frozenset[str] \| None` | `None` |  |

Returns: `str | None`

## Alias `normalize_rel_path`

Re-exported from [`parrot.knowledge.wiki.decisions.codec.normalize_rel_path`](API-Reference-parrot.knowledge.wiki.decisions.codec).

## Function `parse_adr`

Parse one ADR document.

`parse_adr(rel_path: str, text: str, known_prefixes: frozenset[str] | None = None) -> tuple[DecisionRecord | None, list[DecisionDiagnostic]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_path` | `str` |  | Repository-relative POSIX path, used for identity. |
| `text` | `str` |  | The COMPLETE file text. Callers must not pass a truncated page body — AC1 requires a ``Decision`` past the ordinary 16000-character body head to be extracted with correct spans. |
| `known_prefixes` | `frozenset[str] \| None` | `None` |  |

Returns: `tuple[DecisionRecord | None, list[DecisionDiagnostic]]` — ``(record, diagnostics)``. ``record`` is ``None`` when the document has no ``Decision`` section: that is an ordinary document plus a diagnostic, never a fabricated ADR (spec §2).

## Function `parse_frontmatter`

Read the flat ``---`` block at the top of the file.

`parse_frontmatter(lines: list[str]) -> tuple[dict[str, str], int, list[DecisionDiagnostic]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `lines` | `list[str]` |  |  |

Returns: `tuple[dict[str, str], int, list[DecisionDiagnostic]]` — ``(fields, body_start_index, diagnostics)``. Only data:`FRONTMATTER_KEYS` are kept. A block that never closes, or a line that is not a flat ``key: value`` scalar, yields an ``ADR_PARSE_FAILED`` diagnostic and is skipped — it is never fatal, because an ADR with a bad header is still an ADR.

## Function `resolve_status`

Resolve the declared lifecycle status.

`resolve_status(frontmatter_status: str, section_status: str) -> tuple[str, str, list[DecisionDiagnostic]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `frontmatter_status` | `str` |  |  |
| `section_status` | `str` |  |  |

Returns: `tuple[str, str, list[DecisionDiagnostic]]` — ``(status, status_raw, diagnostics)``. Frontmatter is consulted first, then the ``Status`` section. When both are present and disagree, the result is ``('unknown', <raw>, [ADR_STATUS_CONFLICT])`` — a conflict is never silently resolved by precedence (spec §2). Unrecognised text yields ``'unknown'`` with the original preserved.

## Function `split_decision_alias`

Split a canonical alias into its optional prefix and numeric identifier.

`split_decision_alias(alias: str) -> tuple[str | None, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `alias` | `str` |  |  |

Returns: `tuple[str | None, int]`

## Function `split_sections`

Map lowercase section name -> ``(start_line, end_line)``, 1-based inclusive.

Headings inside fenced code blocks are ignored (spec §2), so a fenced
example ADR cannot fabricate sections in the document that quotes it.

`split_sections(lines: list[str]) -> dict[str, tuple[int, int]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `lines` | `list[str]` |  |  |

Returns: `dict[str, tuple[int, int]]`
