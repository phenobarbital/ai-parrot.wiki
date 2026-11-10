# parrot.outputs.a2ui.graph.mermaid_source

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/graph/mermaid_source.py)

Pure Mermaid-source utilities for the ``MermaidDiagram`` component (FEAT-753, Module 1).

Detects the diagram type, strips ``%%{ … }%%`` directives (builder lane), checks a source for the
wire (every origin, called from ``catalog.validate_envelope``) and bridges the flowchart / state /
sequence subset to a typed ``GraphSpec``. Never draws, never does I/O. MUST NOT import the
``parrot.outputs.a2ui.catalog`` package (it imports this module) — only ``catalog.base``.

## Attribute `MERMAID_DIAGRAM_ROUTE_KEY`

Type: `Final[str]`

## Attribute `MERMAID_DIAGRAM_ROUTE_UTTERANCES`

Type: `Final[tuple[str, ...]]`

## Attribute `MERMAID_DIAGRAM_TYPES`

Type: `Final[tuple[str, ...]]`

## Attribute `MERMAID_SOURCE_MAX_BYTES`

Type: `Final[int]`

## Attribute `MERMAID_THEMES`

Type: `Final[tuple[str, ...]]`

## Attribute `MermaidDiagramType`

## Class `MermaidSourceIssue`

One validation finding: ``code`` (a ``catalog.base`` constant), ``message``, ``line_no`` (1-based or None).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `code` | `str` |  |
| `message` | `str` |  |
| `line_no` | `int \| None` |  |

## Function `check_mermaid_source`

Validate ``source`` for the wire; return EVERY issue found (empty list == valid). Pure; never raises.

Order: size/empty -> surviving directive or front-matter key other than ``title:`` -> interaction statement /
``javascript:`` / ``<script`` -> declared type mismatch.

`check_mermaid_source(source: str, *, declared_type: str | None = None) -> list[MermaidSourceIssue]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  |  |
| `declared_type` | `str \| None` | `None` |  |

Returns: `list[MermaidSourceIssue]`

## Function `detect_diagram_type`

Return the diagram type from the first token of the first statement (exact, case-sensitive); else ``"unknown"``.

`detect_diagram_type(source: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  |  |

Returns: `str`

## Function `graph_spec_from_mermaid_source`

Opt-in bridge: normalize ``source`` and delegate to :func:`from_mermaid`.

`graph_spec_from_mermaid_source(source: str) -> GraphSpec`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  |  |

Returns: `GraphSpec`

Raises:

- `MermaidCodecError` — outside the codec's flowchart / stateDiagram-v2 / sequenceDiagram subset.

## Function `iter_statements`

Yield ``(line_no, stripped_statement)`` for every logical statement.

Split on newlines and on semicolons outside quoted text and label delimiters; keep the 1-based
line where each statement starts. Skip blank statements, ``%%`` comments, ``%%{ … }%%``
directives and a leading YAML front-matter block. Never raises.

`iter_statements(source: str) -> Iterator[tuple[int, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  |  |

Returns: `Iterator[tuple[int, str]]`

## Function `normalize_mermaid_source`

Strip every ``%%{ … }%%`` directive (single- or multi-line) and every front-matter key except ``title:``; lift ``theme``.

Returns ``(normalized_source, theme)`` — ``theme`` only when it is one of ``MERMAID_THEMES``.
Line endings become ``\n`` and exactly one trailing newline is guaranteed. Never raises.

`normalize_mermaid_source(source: str) -> tuple[str, str | None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  |  |

Returns: `tuple[str, str | None]`
