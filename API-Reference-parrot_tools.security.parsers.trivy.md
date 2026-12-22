# parrot_tools.security.parsers.trivy

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/security/parsers/trivy.py)

Catalog-level Trivy JSON parser.

Parses Trivy's schema-version-2 JSON output into the catalog's
``ParsedReport`` (``SeverityBreakdown`` + ``EmbeddedFinding``).

## Alias `ParsedReport`

Re-exported from [`parrot_tools.security.parsers._types.ParsedReport`](API-Reference-parrot_tools.security.parsers._types).

## Class `TrivyParser`

Catalog-level parser for Trivy filesystem/image JSON reports.

Accepts Trivy's schema-version-2 JSON (``ArtifactName``, ``Results``
list with ``Vulnerabilities`` entries).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `parser_version` | `str` | Fixed at ``"1.0.0"`` for v1 of this catalog. |

### Method `TrivyParser.parse`

Parse Trivy JSON into a ``ParsedReport``.

`parse(content: bytes | Path) -> ParsedReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `bytes \| Path` |  | Raw Trivy JSON bytes or path to the JSON file. |

Returns: `ParsedReport` — Deterministic ``ParsedReport`` with severity summary and top 10 findings sorted by severity desc, then finding_id asc.

### Method `TrivyParser.extract_section`

Extract a named section from the Trivy JSON report.

`extract_section(content: bytes | Path, section: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `bytes \| Path` |  | Raw Trivy JSON bytes or path to the JSON file. |
| `section` | `str` |  | One of ``"summary"``, ``"critical"``, ``"high"``, ``"medium"``, ``"low"``, ``"executive"``, ``"full"``. |

Returns: `dict` — Dictionary with section-specific content.

Raises:

- `ValueError` — If ``section`` is not in the supported set.

## Alias `load_bytes`

Re-exported from [`parrot_tools.security.parsers._types.load_bytes`](API-Reference-parrot_tools.security.parsers._types).

## Alias `sort_findings`

Re-exported from [`parrot_tools.security.parsers._types.sort_findings`](API-Reference-parrot_tools.security.parsers._types).

## Alias `validate_section`

Re-exported from [`parrot_tools.security.parsers._types.validate_section`](API-Reference-parrot_tools.security.parsers._types).
